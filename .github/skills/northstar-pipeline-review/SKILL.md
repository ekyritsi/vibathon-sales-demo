---
name: northstar-pipeline-review
description: Apply Northstar Revenue Systems' fictional pipeline playbook to its workshop dashboard or write a pipeline review. Use when asked for a Northstar pipeline review, weighted open forecast, or needs-attention analysis.
---

# Northstar pipeline review

Read `data/company.md` and `data/opportunities.json` relative to the repository
root. Treat these as fictional workshop data. Do not fetch external data,
install packages, connect to CRM, or deploy anything.

## Analysis

1. Use the snapshot date and definitions in `data/company.md`.
2. Keep All deal value, Open pipeline, and Weighted open forecast distinct.
   Never label a total including Closed Won as open pipeline.
3. Use only the documented stage probabilities. Explain that these are
   workshop assumptions, not predictions or measured win rates.
4. Flag only open deals whose trimmed next action is empty or whose close
   date precedes the snapshot. Show each reason in plain language.
5. Cite opportunity IDs for recommendations. Use the recorded risk notes;
   do not invent facts or silently fill in missing data. Report invalid
   records explicitly rather than quietly dropping them or treating them as zero.

## When asked to improve the dashboard

Preserve the existing filter and add-deal form. Apply Northstar's brand and
add Open pipeline, Weighted open forecast, and a Needs attention view.
Calculate from the current in-memory deals so newly added deals are included.
Label whether cards reflect the current stage filter; use that scope
consistently. Recompute the attention list from current deals.

Keep the app self-contained with no dependencies or runtime file fetching.
Don't make unrelated changes or run Git commands.

## When asked for a brief

Write `pipeline-brief.md` in the repository root with:

- Fictional company, snapshot date, and source files.
- All deal value, Open pipeline, and Weighted open forecast in USD.
- A short explanation of the weighted forecast assumption.
- A table of needs-attention deals: ID, company, value, reason, and a
  suggested next step clearly labeled as a recommendation.
- One decision for the sales leader, grounded in the supplied records.

If asked to show the brief in a canvas, use the supported editor canvas for
that file when available. Otherwise report that canvas opening is unavailable
and provide the file location. Do not call an external browser a canvas.
