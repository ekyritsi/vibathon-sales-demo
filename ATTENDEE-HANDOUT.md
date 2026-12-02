# Ingram Micro Vibathon: Excel to a working sales app

**Ingram Micro Bangalore | Thursday, 3 December 2026 | 40 minutes**

No coding, repository, Git commands or server.

Everyone works separately on their own laptop. Use the Copilot app, your event
account and desktop **Chrome or Edge**. Internet is needed for Copilot; the
generated app may also need it to load an Excel library.

The [attendee page](https://ekyritsi.github.io/vibathon-sales-demo/#steps)
has downloads and copyable prompts. Ask the event organizer for the Ingram
Micro account link.

## A-C. Get ready

1. Get your session credentials using the Ingram Micro event account link
   from the organizer. Keep them private.
2. [Download the Copilot app](https://github.com/github/app#install), sign in
   with the event account, and select **Copilot Fusion > Fusion Standard**
   in the model picker. No need to install Git.
3. [Download northstar-deals.xlsx](https://ekyritsi.github.io/vibathon-sales-demo/northstar-deals.xlsx).
   Keep the original unchanged. Make a working copy named
   `northstar-my-demo.xlsx` and close it in Excel before the browser app saves.
   Excel itself is not required.

## D. Build the app

Start a **new chat**, not a project. Attach the workbook and send:

```text
I work for Northstar, a fictional company that tracks sales opportunities in Excel.

Build me an interactive app that opens the attached workbook so I can browse
and filter opportunities, see pipeline totals, and add a new opportunity.
When I add one, save it to a workbook I choose, with my permission.
Preserve the existing sheets and data. Never invent missing information.
Distinguish total deal value from open pipeline, which excludes Closed Won.

Run the app in desktop Chrome or Edge without a server, Git or installing
anything. Tell me if it needs an internet connection or cannot safely save
to Excel. Give me a link to open it and simple steps to test it with a copy
of the workbook.
```

Open the generated app in Chrome or Edge. Use its open-file control to select
your working copy. Attaching Excel to Copilot does not give the browser
permission to edit it.

Check: **8 deals, $695,000 total**; Proposal **2 deals, $140,000**;
open pipeline **$485,000**.

## E. Add a deal and check saving

Add **Demo Company**, **$50,000**, stage **Proposal**, close date
**20 January 2027**, next action **Send proposal**. Use a new unique ID if asked.
Allow the browser to edit your working copy.

Refresh, select the same workbook copy again if needed, and confirm the deal
remains. If you have Excel, inspect the saved row there too, then close it.

Check: **9 deals, $745,000 total**; Proposal **3 deals, $190,000**;
open pipeline **$535,000**. If the deal disappears, ask Copilot to fix saving
before continuing. An on-screen update is not proof of a workbook save.

## F. Everyone adds overdue highlighting

In the same chat, send:

```text
Add overdue highlighting to the app. For this workshop, use 1 December
2026 as the review date. Highlight open opportunities whose close date
is before that date. Exclude Closed Won and show an "Overdue" text label,
not just a colour.

Keep browsing, filtering, adding opportunities and saving to Excel working.
Do not change any workbook data just to add this highlighting.
Give me the updated app link and a check to try.
```

Reload and reconnect your working copy if necessary. **Wide World Importers
(NS-006)** should be overdue. **Adventure Works** is not flagged: it is Closed Won.

## G. Your next idea: plan only, shown in canvas

Choose a feature:

- **Sales meeting view:** five upcoming open opportunities with the nearest close dates.
- **Company search:** case-insensitive, partial company-name matching.
- **Big deals:** opportunities over $75,000.
- **Pipeline chart:** open opportunity value by stage.
- **Upcoming closes:** open deals closing in the next 30 days from the workshop review date.
- **Needs attention:** overdue open deals and open deals without a next action.

Paste this example, or change its first sentence:

```text
I want a Sales meeting view that shows the five upcoming open opportunities
with the nearest close dates. Use 1 December 2026 as the review date.

Create a short plan in change-plan.md and show it in the editor canvas
beside this chat if available. Explain what will change and how we can test it.
Do not implement the feature or change the app or Excel workbook yet.
```

A **canvas** is a work surface beside the conversation. Discuss the plan and
ask for revisions before building. If canvas is unavailable, read the plan in
chat and watch the presenter's example.

After the session, when you approve the plan:

```text
Implement the agreed plan. Keep browsing, filtering, adding opportunities
and saving to Excel working. Give me the updated app link and explain how
to test the new feature. Do not change the workbook except when I use
the app to save an opportunity.
```

## Presenter demo: create a personal skill (optional to follow)

A skill is a reusable playbook, separate from the app and workbook.
This prompt creates it **locally on the laptop where you run it**, not on
everyone else's laptop. No project or repository is needed.

```text
Create a personal skill named northstar-sales-review in my personal
Copilot skills folder: ~/.copilot/skills/northstar-sales-review/SKILL.md
(resolve ~ to my user home on this operating system).
Use valid skill metadata with name and description. If the skill already
exists, show me the differences and ask before overwriting it.

Use it when I ask for a Northstar sales review. The playbook:
- Use only the opportunity data I supply; never invent missing information.
- Open pipeline excludes Closed Won.
- Flag open opportunities with an overdue close date or a blank next action.
- For this workshop, use 1 December 2026 as the review date.
- Recommend three actions, citing opportunity IDs and explaining why.
- Clearly distinguish facts from recommendations.
- Do not change the app or Excel workbook unless I explicitly ask.

Create only the skill file, not changes to my app or workbook.
Show me the skill file in the editor canvas if available.
```

Review the file-write permission request. Start a **fresh chat on the same
laptop**, attach the original workbook and send:

```text
Use the northstar-sales-review skill to review this workbook.
Give me a short sales meeting brief. Don't change the workbook.
```

Look for actual skill invocation in the app, not merely a claim. With the
original workbook, check **$485,000** open pipeline and attention flags for
**NS-006** (overdue) and **NS-007** (blank next action).

## MCP and close

MCP is a standard way for Copilot to access tools and data from connected
systems, subject to authentication, permissions and approvals. A skill supplies
the playbook; MCP provides access to tools and data. We do not connect to a real
CRM today, and an MCP connection in Copilot does not automatically connect the
generated app.

Use only fictional data. If blocked, pair with a neighbour or use the
[backup practice dashboard](https://ekyritsi.github.io/vibathon-sales-demo/fallback/).
The backup does **not** save to Excel.
