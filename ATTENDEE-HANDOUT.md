# Build with Northstar: brief, canvas, playbook

**No coding, downloads, or sign-in required for the browser exercise.**

## Everyone: use the practice dashboard

You are the sales leadership team at **Northstar Revenue Systems**, a fictional
software company. Everyone has the same eight opportunities in
`data/opportunities.json` and the same company brief in `data/company.md`.

Open the [attendee page](https://ekyritsi.github.io/vibathon-sales-demo/#steps)
and launch the practice dashboard. Filter to **Proposal**: you should see
**2 deals, $140,000 total, and $70,000 average**. Pick a deal to discuss.
Then add a fictional **$50,000 Proposal** deal and check for **3 deals
and $190,000**. Select **All stages** to see **$745,000**. Reload to reset.

## Optional: follow the live build in the Copilot app

The presenter will show all three steps. To try them yourself, use the
[optional setup](https://ekyritsi.github.io/vibathon-sales-demo/#desktop):
sign in with the event account, download and extract the workshop ZIP, and
open the extracted folder as a local project. Review any trust request.
If the app is blocked or asks for Git, skip setup and use the browser exercise.
Don't install Git for the workshop.

## 1. Build from the shared data

Paste this into your session:

```text
Read data/company.md and data/opportunities.json. Build a simple Northstar
Sales Deal Dashboard from those exact eight records, not invented replacements.
Show company, value in USD, stage, close date, and next action. Let me filter
by stage or see all stages, and add a fictional deal using a form.
Show total value, count, and average for the deals currently on screen.
Label the total "All deal value" when all stages are selected.
Embed the data in a single self-contained index.html in this folder so I can
double-click it to open it. No external services, dependencies, server, Git
commands, or runtime fetch of local JSON files. Don't use
docs/fallback/index.html as a starting point. Leave the source data unchanged.
```

Review any requested file permissions. Open the new root-level `index.html`
by double-clicking it. Filter to **Proposal**: you should see **2 deals,
$140,000 total, and $70,000 average**. Which would you prioritize?

## 2. See a canvas: a brief beside the conversation

Paste:

```text
Using the original data/opportunities.json and data/company.md, write a
short pipeline-brief.md for our sales meeting: summarize the pipeline and
recommend one deal to discuss, citing its ID. Open that file in the editor
canvas beside this conversation if available. Don't change the dashboard.
```

Look at the brief beside Chat. Is the recommendation supported by the data?
This editor canvas does not require a web server. If canvas is unavailable
in your build, open `pipeline-brief.md` normally and watch the presenter demo.

## 3. Use a skill: apply the company playbook

The repo includes a real project skill at
`.github/skills/northstar-pipeline-review/SKILL.md`. It packages the team's
rules so you don't have to repeat them in each request.

Check that **northstar-pipeline-review** is available in your session's skills.
If you opened the workspace before the skill was added, start a new session
in this same folder. Then paste:

```text
Use the northstar-pipeline-review skill to improve index.html with our brand,
Open pipeline, Weighted open forecast, and a Needs attention view.
Refresh pipeline-brief.md using the same skill and show it in the editor canvas
if available. Keep the existing stage filter and add-deal form working.
```

Look for the skill's invocation in the app rather than assuming it ran.
If it isn't discovered, the presenter can demonstrate it. Reading the
`SKILL.md` file manually is a fallback, not proof of skill invocation.

Refresh `index.html`. With all stages selected, the original records should
show **$485,000 Open pipeline**, **$248,550 Weighted open forecast**, and
**2 deals needing attention**: NS-006 and NS-007.

## Try it, don't just watch it

After checking the original totals, add a fictional **$50,000 Proposal** deal.
Use a future close date and a non-empty next action. The Proposal total should
rise to **$190,000**; across all stages, Open pipeline should rise to
**$535,000** and Weighted open forecast to **$273,550**.

Compare with a neighbor: did the skill make the app more useful for a pipeline
meeting? Everything here is fictional. Refreshing may reset added deals;
persistence is not part of this exercise.
