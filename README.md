# Vibathon: build a sales tool with GitHub Copilot

**Ingram Micro Bangalore | Thursday, 3 December 2026 | 40 minutes**

Copilot app, event account, desktop Chrome or Edge. No coding, no Git.

You are the sales leadership team at **Northstar Revenue Systems**, an entirely
fictional software company. Its opportunities live in Excel. Build your own
app in a plain chat to browse, monitor and add opportunities saved to a workbook
copy. Add overdue highlighting, then plan your next idea in a canvas.
Watch the presenter create a personal skill and give a one-minute MCP tour.

## Start here

Open the [attendee page](https://ekyritsi.github.io/vibathon-sales-demo/) and
follow steps A-G: event account, app download, Excel file, then build ->
add and save -> overdue feature -> plan a new idea in canvas. Select
**Fusion Standard** in the model picker. No repository, ZIP, Git commands
or server is needed, including for the personal-skill demo.

| Resource | Purpose |
|---|---|
| [Attendee page](https://ekyritsi.github.io/vibathon-sales-demo/) | Setup A–C, hands-on build D–G, agenda, presenter prompts (source: `docs/index.html`) |
| [Attendee handout](ATTENDEE-HANDOUT.md) | The same hands-on steps in Markdown, plus presenter canvas and skill prompts |
| [Excel sample data](https://ekyritsi.github.io/vibathon-sales-demo/northstar-deals.xlsx) | Eight fictional deals plus the Northstar company brief; download without cloning |
| [Company brief](data/company.md) | Fictional business context, brand, and metric definitions |
| [Shared opportunities](data/opportunities.json) | Eight reusable fictional deals |
| [Create a personal skill](https://ekyritsi.github.io/vibathon-sales-demo/#skill) | Copyable creation and invocation prompts; local to each laptop |
| [Original project skill](.github/skills/northstar-pipeline-review/SKILL.md) | Optional repo-based playbook; not required for this run |
| [Facilitator guide](FACILITATOR-GUIDE.md) | Forty-minute run of show and preparation |
| [Presenter tour](PRESENTER-TOUR.md) | Talk track for the build, canvas, personal skill and MCP |
| [Model comparison](MODEL-COMPARISON.md) | Recorded Fusion Standard vs Haiku prototype comparison, not the Excel-saving build |
| [Practice dashboard](https://ekyritsi.github.io/vibathon-sales-demo/fallback/) | Backup in-memory app; does not save to Excel |

## Shared checks

Use the fixed **December 1, 2026** snapshot date for analysis, not today's date.
The eight deals total **$695,000** (including Closed Won), with **$485,000**
open. Proposal contains **$140,000** across two deals.

After adding a $50,000 Proposal deal: **9 deals / $745,000** total;
**3 / $190,000** Proposal; **$535,000** open pipeline. Verify it remains
after refresh and reselecting the same workbook copy.

Overdue highlighting flags **NS-006**, not Closed Won. The personal review
skill additionally flags **NS-007** (no next action) on the original workbook.
The older project skill also calculates a weighted forecast; that is not
part of the required hands-on run.

Use only fictional data and workbook copies. Close Excel before browser saves.
Internet is needed for Copilot and may be needed for the generated app's Excel
library. No live CRM, cloud deployment or package installation is required.
Canvas availability and skill discovery depend on the app build; rehearse first.
