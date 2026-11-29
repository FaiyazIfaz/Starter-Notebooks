# Capstone Report — Refresh / Content Opportunity Scoring (Lane 2)

- **Author:** Faiyaz Ifaz
- **Lane:** Lane 2 — Refresh / Content Opportunity Scoring
- **Repo:** https://github.com/FaiyazIfaz/Starter-Notebooks
- **Date:** 2026-11-29

> Copy this file to `work/capstone_report.md` and fill it in as you build. The eight
> sections mirror the Pass / Needs-Work rubric axes, so nothing here is optional.

## 1. Problem framing

The decision this supports: which content pages should an editor or SEO lead look at first in a weekly or monthly review cycle, across several clients, when there isn't time to read every analytics row. The unit of analysis is one content page (one row = one `client_id` x `content_id` for the snapshot month). The output is a ranked queue with a risk score and a plain-English reason code per page. The action a human takes from it is one of: refresh the content, rewrite the title/meta for CTR, both, or no action.

The cost of a wrong call is asymmetric and bounded by design: a false positive costs an editor an hour of review time on a page that didn't need it; a false negative means a declining page waits another cycle to be looked at. Neither is catastrophic, which is why this is framed as decision-support for ordering a queue, not an automated action — nothing downstream of the score publishes or changes content on its own.

Data/ML helps here because FlyRank's own hand-written refresh rules (stale-page and CTR-gap flags) already encode the right intuitions but can only express a few fixed combinations of signals. A model can weigh the same signals more smoothly and can be checked, in a way a hand-written rule can't, for whether it's quietly learning something it shouldn't (see Section 2).

## 2. Data safety

**Data used:** the FlyRank ML Internship Warehouse's content-refresh release, read as the `month=2026-03` partition of `fact_content_daily_performance`, and its companion starter CSV `content_refresh_anonymized.csv` — 30,000 rows, 32 clients, one snapshot month.

**Deliberately excluded:**
- **The sealed final month** (the dataset's `_sample` table, June 2026) — never used to build or tune anything, reserved as a held-out test, since it's the natural outcome window for any past-to-future label.
- **`trend_direction`, `trend_pct`, and every `*_last_30d` / `*_prev_30d` column** — these are the label's own ingredients, not features. Excluded from every feature list in every notebook (w04–w07, capstone), enforced by an `assert` leakage guard in code, not just by convention.
- **Rows with zero prior-period impressions** — excluded only from the ratio-based signal check in Week 4 (division by zero), never from the model or the final ranked queue.

**Leakage risks considered, and what I found:** the `*_90d` performance columns used in my first feature set (Week 5) technically *contain* the two 30-day windows the label is computed from, so they fail a strict "knowable before the label closes" test — a genuine leakage risk I didn't catch until the Week-6 audit. I confirmed the audit itself works by adding a synthetic column built directly from the label's windows (AUC moved 0.658 → 0.716, then I removed it). I then rebuilt the features using only the one 30-day block that sits entirely before both label windows and re-ran the model: AUC came back at 0.660, essentially unchanged. That told me the overlap wasn't secretly propping up the result, but I still use the honest, pre-label feature set for the production ranking and recommendations (Sections 4–7), because it's the one I can defend without caveats.

**Pseudonymous IDs:** `client_id` and `content_id` are used only for grouping the validation split and for joining rows back to a client when reading the ranked queue — never as model features. I confirmed by `assert` that both columns are the warehouse's own hashed format (`client_...`, `content_...`), and a text scan across every notebook, the deployed page, and the repo's markdown found no client name, real URL, email, or credential anywhere in `work/`.

## 3. Baseline

**The rule (Week 4):** a page scores 2 points if it is visible (≥500 impressions/90d), ranks on page one, and has CTR ≤ 0.12%; it scores 1 point if it has gone 90+ days without an update. This is a direct encoding of FlyRank's own stale-page and CTR-gap intuitions — the two signals it leans on were each checked individually first (staleness: MIXED, moderate only in the 90+ day range; CTR-vs-position: CONFIRMED, a clean monotonic relationship) before being combined into a rule.

**Why it's a fair comparison:** the rule is scored on the exact same five client-grouped test folds as every model, using the exact same metrics (ROC AUC, precision@100, precision@500) — never on a different split or a friendlier subset.

**Its numbers:** ROC AUC 0.526, precision@100 0.810, precision@500 0.729, against a base rate of 0.542. The low overall AUC is because the rule scores about three-quarters of pages at zero (they tie), but its precision at the very top of the list is competitive with the model — the honest comparison has to look at the whole table, not one summary number.

## 4. Model / analysis

**Method:** logistic regression, chosen over decision tree, random forest, and gradient boosting, all compared on the same features and folds. Logistic regression fits the lane because the output needs to be a defensible, explainable score an editor can be shown, not just a leaderboard-topping number — and the stronger models' AUC edge (0.668–0.677 vs 0.658) was inside the fold-to-fold noise (std ≈0.03–0.04), while logistic regression's precision@100 (0.800) was the best of the model family.

**Feature list (18 numeric + 3 categorical, used for the baseline model-vs-comparison in Section 5):** `search_volume`, `competition`, `cpc`, `word_count`, `char_count`, `log_impressions_90d`, `log_clicks_90d`, `log_sessions_90d`, `log_ai_sessions_90d`, `days_with_impressions`, `days_with_sessions`, `content_age_days`, `days_since_last_update`, `ctr`, `avg_position`, `engagement_rate`, `scroll_rate`, `ai_traffic_pct`, plus `competition_level`, `content_type`, `main_intent`.

**Feature list actually used for the ranked queue and recommendations (Sections 6–7, the honest/pre-label set):** `search_volume`, `competition`, `cpc`, `word_count`, `char_count`, `content_age_days`, `days_since_last_update`, `log_impressions_old30`, `log_clicks_old30`, `log_sessions_old30`, `ctr_old30`, plus the same 3 categoricals. The `*_old30` columns are rebuilt as `90d − last_30d − prev_30d`, clipped at zero — the one 30-day block provably before the label window.

**Left out on purpose:** `avg_position`, `ctr`, `engagement_rate`, `scroll_rate`, and `ai_traffic_pct` are left out of the honest set, because the data dictionary gives no way to split their 90-day figure into a pre-label portion, so they can't be cleared of the overlap.

**Target/proxy, in one sentence:** `is_declining` = 1 when a page's impressions in the last 30 days of the snapshot are below 80% of its impressions in the prior 30 days, else 0 — a same-month proxy for "this page is slipping right now," not a forecast of a future outcome.

## 5. Evaluation

**Split:** 5-fold cross-validation, grouped by `client_id` — every client's pages sit entirely on one side of each fold, checked by `assert` on every fold, not assumed. I chose this over a time-aware split because the data is one snapshot month with no history to split across; grouping by client is the honest choice for the real use case, since an editor will usually apply this to a client the model has seen few or none of before.

**Metrics, model vs. baseline, same split, same data:**

| Method | ROC AUC | Precision@100 | Precision@500 | Base rate |
|---|---|---|---|---|
| Random | 0.500 | 0.542 | 0.542 | 0.542 |
| Hand-written rule (baseline) | 0.526 | 0.810 | 0.729 | 0.542 |
| **Logistic Regression (chosen)** | **0.658** | **0.800** | **0.747** | 0.542 |
| Decision Tree (depth 3) | 0.611 | 0.602 | 0.616 | 0.542 |
| Random Forest | 0.668 | 0.682 | 0.736 | 0.542 |
| Gradient Boosting | 0.677 | 0.776 | 0.738 | 0.542 |

A naive split (ignoring client) made every model look 0.05–0.10 AUC better — Random Forest and Gradient Boosting rose to 0.764 and 0.772 — which would have pointed to the wrong model entirely. The honest split closed most of that gap and confirmed logistic regression was the right call.

**What the errors look like:** the single biggest error source is the client, not any page-level feature. Observed declining rates range from 0% to 94% across the 32 clients — a spread no page-level signal can see. Per-client AUC has a median of about 0.62 but drops below 0.5 for 2 of the 22 larger clients. The three highest-scored false positives were all large (3,881–19,360 impressions/90d), page-one, near-zero-CTR pages that stayed stable instead of declining — on paper, indistinguishable from true positives, which is the honest limit of a page-only feature set.

## 6. Interpretation

By permutation importance, the model leans most on 90-day impressions and clicks (a page with many impressions and few clicks reads as a CTR gap — the same pattern the Week-4 signal check confirmed), then on content length and intent. Coefficient direction: more impressions pushes toward *declining*, more clicks pushes away from it; navigational intent and older pages push away from declining.

**Surprise / negative result worth reporting as-is:** rebuilding the features to remove the 90-day/label-window overlap barely changed the result (0.658 → 0.660). I expected the "fixed" model to score meaningfully lower, since the overlap looked like an obvious leakage risk. It didn't, because the CTR-gap pattern the model actually leans on is nearly as visible a month earlier as it is in the full 90-day window. This is a well-understood "no effect" from the audit, and I'm reporting it as a finding, not hiding it because it complicates the leakage story.

The reason-code breakdown (below) tracks the observed declining rate almost exactly, which is what makes the codes usable as an explanation an editor can act on, not just an opaque label:

| Reason code | Pages | Observed declining rate |
|---|---|---|
| ctr_gap_and_stale | 1,216 | 74.7% |
| ctr_gap_page1 | 1,787 | 71.1% |
| stale_only | 6,290 | 60.7% |
| other | 1,994 | 52.7% |
| fresh | 18,713 | 49.2% |

## 7. Recommendation

The model output becomes a ranked queue, and each row's reason code maps to one action: `ctr_gap_and_stale` → refresh content and rewrite title/meta; `ctr_gap_page1` → rewrite title/meta; `stale_only` → refresh content; `fresh`/`other` → no action, insufficient signal either way. An editor tomorrow would open the queue, work down it in blocks of fifty or a hundred (not row by row, since adjacent ranks are within noise of each other), and for each candidate: confirm the reason code against the live page, check topical relevance, and weigh search volume against the hour it costs to act.

**What should NOT be automated:** auto-publishing any rewritten title or content; auto-deprioritizing `fresh`/`other` pages (no evidence to act is not confirmed healthy); treating row order as a guarantee; running this unreviewed on a client it hasn't been checked against.

**Confidence and limits, stated explicitly:** this is decision-support, not a forecast — the label is a same-month proxy, never checked against the sealed final month. The result covers one month and 32 clients only. Most importantly, **one client supplies 78% of the top-100 ranked rows** (68% of the top 500) in the full dataset — expected given how the score is computed, but it means this exact queue is not yet safe to hand to a different client without re-running the reason-code table for that client alone. Monitoring triggers (weekly bucket-size and client-concentration checks; monthly re-scoring; retrain if top-100 precision falls below 70% for two months, a client's page mix shifts materially, the warehouse's time-window definitions change, or a full quarter passes untested) are specified in `w07_action_playbook.ipynb` and in the deployed paper's Section 6.

## 8. Reproducibility

**Fresh-clone commands:**

```bash
git clone https://github.com/FaiyazIfaz/Starter-Notebooks.git
cd Starter-Notebooks
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace work/notebooks/w04_baseline_score.ipynb
jupyter nbconvert --to notebook --execute --inplace work/notebooks/w05_model.ipynb
jupyter nbconvert --to notebook --execute --inplace work/notebooks/w06_validation_audit.ipynb
jupyter nbconvert --to notebook --execute --inplace work/notebooks/w07_action_playbook.ipynb
jupyter nbconvert --to notebook --execute --inplace work/notebooks/capstone.ipynb
```

Each notebook reads `data/raw/content_refresh_anonymized.csv` with a relative path, so it must be run from inside `work/notebooks/`. The large ranked-queue CSV (`work/outputs/w07_action_queue.csv`) is git-ignored by design and regenerates on every run; the five metrics JSONs (`work/outputs/*.json`) and the figures (`work/figures/*.png`) are committed and are what this report and the deployed paper cite.

**Random seed:** `SEED = 42` throughout every notebook (model fitting and random-forest/gradient-boosting internals). `GroupKFold` itself has no randomness, so the fold assignment is identical on every re-run.

**Environment** (from `requirements.txt`):

```
pandas>=2.2
numpy>=1.26
scikit-learn>=1.4
matplotlib>=3.8
reportlab>=4.0
duckdb>=1.0
huggingface_hub>=0.24
```

**Deployed paper:** https://faiyazifaz.github.io/Starter-Notebooks/

---

> **Claims checklist before submitting:** observed / measured / directional / decision-support
> **Metrics vs. base rate:** report your task's base rate (majority-class %) next to any
> precision@K or accuracy — a high score can just be a high base rate. AUC / lift over
> baseline are the honest discrimination numbers.
> language everywhere · no causal claims without an experiment or causal design · no
> "predicted Google's algorithm" · no client-identifying details · numbers in this report
> match a fresh re-run.

**Self-check against this checklist:**
- Every claim above uses observed/measured language ("the data shows," "AUC was," "observed declining rate") — I did not find a causal verb ("caused," "improved," "fixed") attached to any result.
- Base rate (0.542) is reported alongside every precision@K and AUC number in Sections 3 and 5, not quoted alone.
- No claim about Google's ranking algorithm appears anywhere in this report.
- No client name, domain, URL, or identifying detail appears anywhere in this report — checked by the same text scan used on the repo and deployed page.
- Every number above was copied from `work/outputs/w04_baseline_metrics.json`, `w05_model_metrics.json`, `w06_validation_metrics.json`, `w07_playbook_metrics.json`, and `capstone_metrics.json` — not retyped from memory — so a fresh re-run should reproduce them exactly, modulo floating-point noise in the fourth decimal.
