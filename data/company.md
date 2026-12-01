# Northstar Revenue Systems

Entirely fictional workshop company. All accounts and opportunities in this
repository are invented; they are not customer records.

Northstar sells workflow software to mid-sized businesses. You are its sales
leadership team preparing a pipeline review.

| Setting | Workshop value |
|---|---|
| Snapshot date | December 1, 2026 |
| Currency | USD; deal values are annual contract values |
| Audience | Sales leaders, not analysts or developers |
| Brand | Navy #14213D, teal #087F8C, light background #F5F7FA |
| Tone | Clear, calm, practical; explain labels without jargon |
| Source of truth | `data/opportunities.json` |

Use the snapshot date, not today's date, for any date-based analysis. The
dashboard is a prototype, not a CRM or an approved forecasting system.

## Team playbook

- **All deal value** includes every record, including Closed Won.
- **Open pipeline** excludes Closed Won.
- **Weighted open forecast** multiplies each open deal's value by its stage
  probability: Prospecting 10%, Qualified 30%, Proposal 50%, Negotiation 75%.
  These are fictional workshop assumptions, not empirically calibrated rates.
- An open deal **needs attention** when its next action is blank or its close
  date is earlier than the snapshot date. Closed Won is never flagged.
- A large deal is not automatically the best deal to pursue. Use the supplied
  next action and risk note; distinguish a recommendation from a fact.
- Don't invent account facts, competitors, contacts, or missing values.
