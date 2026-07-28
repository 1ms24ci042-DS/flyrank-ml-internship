Refresh & Content Opportunity Scoring: Detecting Sustained Search Decline

[Sathwika Dhanekula — FlyRank ML Internship Capstone]

Abstract

Which pages in a content portfolio are genuinely declining in search performance, versus just having a noisy month? We built a classifier to flag sustained decline — impressions dropping across two consecutive 30-day windows, not a single dip — using ranking position, click-through rate, and query-mix signals from Google Search Console data. A model evaluated on held-out clients (never seen during training) achieved 66.1% accuracy against a 55.5% majority-class baseline, with 73.9% precision on flagged declines — meaning when the model raises a flag, it's right roughly three times out of four. The model is conservative: it catches only 37.1% of true sustained decliners, trading completeness for reliability. We use it to generate a ranked, reason-coded action list rather than a blanket alert system.

Introduction / Problem Statement

Content teams managing large portfolios can't manually review every page every month. The decision this work supports: given a large set of content items, which ones deserve a human's attention this cycle, and why? A tool that either floods reviewers with false alarms or misses real decline is worse than no tool at all — so precision and honest reason codes mattered more here than maximizing raw detection.

Data
Source: FlyRank ML Internship warehouse release (Hugging Face, FlyRank/internship-warehouse).
Tables used: dim_clients (104 clients), dim_content (519,606 items), fact_content_daily_performance (~78.8M rows), fact_content_query_90d (2.4M rows, 90-day query-level signal).
Date window: the most recent 90 days available in fact_content_daily_performance at time of analysis. [Fill in: exact date range — pull MAX(report_date) / MIN over your 90-day window from the notebook.]
Excluded: content items without at least 90 days of prior history (required for the sustained-decline label), and rows missing any of the seven model features after joins. This left 87,123 modelable rows out of an initial ~519K content items — a substantial exclusion, mostly driven by newer content lacking sufficient history.
Access note: history depth is an unbalanced panel — it varies per client depending on when they onboarded (gsc_data_start in dim_clients), which is why per-client history checks were necessary before designing any time window.
Public-safe: no client names, domains, URLs, or raw exports are included in this document or the accompanying repo.
Methodology

Assumptions. "Decline" is defined at the content-item level, relative to that item's own recent history — not compared across clients or against an external benchmark.

Label definition (final version). is_declining_sustained = 1 if impressions dropped >20% in the most recent 30-day window and the prior 30-day window also dropped >20% versus the window before that. This required a 90-day history minimum. We started with a looser single-window version of this label (any 20% drop, no persistence requirement) and revised it after finding it flagged 63% of all content as "declining" — too loose to be a useful signal (see Results for the comparison).

Features (7):

Feature	What it captures
pos_last30	Average search ranking position, last 30 days
ctr_last30	Click-through rate, last 30 days
imp_prev30	Impression volume in the prior window (scale/recency control)
visible_queries	Count of distinct queries surfacing this content
rare_share	Share of impressions from long-tail/rare queries
anon_share	Share of impressions from anonymized (low-volume, privacy-thresholded) queries
top_query_share	Concentration of impressions in the single top query

Baseline. Always predicting the majority class (55.5% on the held-out client split).

Validation design. Standard random train/test splits leak: a content item from a given client can appear in both train and test, letting the model memorize client-specific quirks rather than learning a generalizable pattern. All reported results use GroupShuffleSplit/GroupKFold grouped by client_hash_id, so every client appears in either training or testing, never both. Final scoring probabilities used 5-fold group cross-validation (cross_val_predict) so no row was ever scored by a model trained on that same row.

Model. Random Forest classifier (n_estimators=200), chosen for interpretability via feature importances and reasonable performance without heavy tuning, appropriate for a first capstone-grade model.

Results
Version	Split	Accuracy	Baseline	Notes
Query-mix features only, single-window label	Random split	0.648	0.633	Looked passable, but...
Same, evaluated on group split	Group split	0.613	0.677	...revealed as mostly leakage — worse than baseline once client identity couldn't be exploited
+ client-relative (rank) scaling	Group split	0.578	0.677	Made it worse — ruled out "scale mismatch" as the cause
+ position & CTR features	Group split	0.727	0.636	Real signal found — position and CTR carry the actual information
Sustained-decline label (final)	Group split	0.661	0.555	Headline result — see below

Final model detail (sustained-decline label, group split):

Class	Precision	Recall	F1
Not declining	0.639	0.895	0.746
Sustained decline	0.739	0.371	0.494

Feature importance (final model): fairly evenly distributed — pos_last30 (0.176), imp_prev30 (0.168), anon_share (0.167), rare_share (0.161), top_query_share (0.129), ctr_last30 (0.101), visible_queries (0.098). Notably more even than the single-window model, where position and CTR alone dominated — suggesting query-mix signals matter more for structural, sustained decline than for short-term dips.

![Feature Importance](feature_importance.png)
     ![Confusion Matrix](confusion_matrix.png)

Limitations & Honest Framing
This is decision-support, not ground truth. A 73.9% precision means roughly 1 in 4 flagged items is a false alarm — flagged items should prompt a human look, not an automatic action.
Recall is low by design of this iteration (37.1%). The model misses most true sustained decliners. It should currently be framed as "trust what it surfaces" rather than "trust it to catch everything." Improving recall (class weighting, threshold tuning, or additional features) is a clear next step, not yet done.
Decline rates vary substantially by client. The held-out group split's base rate (55.5%) differed sharply from the overall dataset's positive rate (32.4%), indicating real heterogeneity across clients rather than a single global "typical" decline rate. A model trained across all clients may under- or over-fit for any individual client's baseline behavior.
The label required a full methodological revision mid-project. The original single-window definition flagged 63% of content as declining — a directional finding that the naive definition was too sensitive to short-term noise, not a stable signal. This is reported as a finding, not hidden.
Sample selection bias. Only content with 90+ days of history was eligible, which systematically excludes newer content — the model says nothing about whether new content is under- or over-performing.
Ranked Recommendations

Rather than a single "at risk" list, findings support a tiered, reason-coded action playbook:

urgent_review (highest predicted probability): prioritize for manual review first. Cross-reference the reason code (position_worsened, ctr_dropped, rare_query_share_up, anon_query_share_up, top_query_share_down) to understand why before deciding an action — a position-driven decline calls for a different fix than a CTR-driven one (e.g., ranking recovery work vs. metadata/snippet review).
monitor_closely: revisit next cycle; don't act yet, but track trend.
routine_monitor / no_action: low priority this cycle.
Given the recall limitation above, this list should be treated as a starting point for review capacity, not an exhaustive list of every declining page — teams should still spot-check a sample of "no_action" items periodically.

Applying the final model across all 87,123 eligible content items produced the following action-tier distribution:

| Action tier | Count | Share |
|---|---|---|
| urgent_review | 2,727 | 3.1% |
| monitor_closely | 16,609 | 19.1% |
| routine_monitor | 34,197 | 39.3% |
| no_action | 33,590 | 38.6% |

The top of the urgent_review tier (predicted probabilities above 0.95) is dominated by a small number of clients, reflecting the client-level heterogeneity in decline rates noted in the Limitations section. Client and content identifiers shown are hashed and non-identifying.

Reproducibility
Notebooks: work/ in the accompanying repository contains every weekly assignment notebook plus the capstone notebook used to produce this paper.
Repo: https://github.com/1ms24ci042-DS/flyrank-ml-internship.git
Deployed paper URL: https://1ms24ci042-ds.github.io/flyrank-ml-internship/
Acknowledgments & Data Credit

Built on the FlyRank ML Internship dataset. Data provided by FlyRank.