# Facilitator guide: Northstar Vibathon, 11:00-11:40

The story is **shared context -> working app -> canvas -> reusable skill**.
Participants make business decisions, not a series of cosmetic prompt changes.
The Fusion comparison is prepared in advance and shown at the end.

## Preparation

- Confirm the Copilot app and sign-in on the presenter laptop before the day.
- Share the [attendee page](https://ekyritsi.github.io/vibathon-sales-demo/)
  ahead of time. Ask attendees to do setup steps A–C (event account, app,
  Excel file) before 11:00. The hands-on build D–G runs in a plain chat with
  the attached Excel file: no project, ZIP, repository or Git commands. The
  app ships its own Git, so don't ask attendees to install it. Rehearsed on
  2026-12-01: a standalone chat built the dashboard, planned and added company
  search with no Git, repo, install or server (8 deals / $695,000; Proposal
  2 / $140,000; search "ware" 2 / $115,000). Copilot read the xlsx with
  Python on Mac; if a Windows laptop can't read it, attendees paste the rows.
  Before the day, also try steps D–F once on a Windows laptop.
- Rehearse all three [handout](ATTENDEE-HANDOUT.md) steps in your actual app
  build. Confirm the editor canvas and project skill discovery. Start a fresh
  session in the repo if the skill was added after the original session started.
- Verify the skill is listed; when used, show actual invocation evidence.
  A file read or a claim in the answer is not proof of skill invocation.
- Open the practice dashboard from the attendee page in a signed-out browser.
  Keep `docs/fallback/index.html` available offline. It has the shared data
  and base dashboard, not the skill-enhanced forecast.
- Prepare screenshots of the editor canvas and skill invocation for build or
  feature availability issues. Hide private account information and other work.
- Prepare two separate, comparable build runs using [MODEL-COMPARISON.md](MODEL-COMPARISON.md).
  Save exact mode labels, outcome checks, and pre-inspection usage snapshots.
  Do not improvise prices from model names or usage scores.
- If showing agents or MCP, have a safe existing example ready. Don't install,
  authenticate, retrieve real customer data, or create cloud resources live.
- Keep a clean repo copy for the live build, without generated root-level
  `index.html` or `pipeline-brief.md`. Keep a second copy of the skill-enhanced
  result from rehearsal for slow generations. Don't overwrite attendees' work.

## 11:00-11:03 | Give them a business role

Show `data/company.md` and one record from `data/opportunities.json`.

Say: "You're Northstar's sales leadership team. This is invented data, but
the decision is familiar: where should we focus? Everyone starts with the
same eight deals. We won't paste customer data or connect a CRM."

Explain that the date is fixed at December 1, 2026 so results remain repeatable.

## 11:03-11:09 | Watch the live build

Paste step 1 from the handout on your screen. Ask the room what information
they'd need to make a deal decision. Attendees with a working Copilot app can
submit the same prompt in their own workshop folders; everyone else follows
your screen and opens the practice dashboard when it's time to try it.

Point out that the brief references files already in the workspace.
Review expected file permissions. Let the assistant build the root-level
`index.html`; no attendees need terminal commands or package installations.

If yours takes more than four minutes, show the practice dashboard while it
works. Don't troubleshoot installs live.

## 11:09-11:14 | Use and challenge the app

Open the generated file by double-clicking. Ask the room to open the practice
dashboard from the attendee page, or use their own generated copy. Filter to
Proposal: **2 deals, $140,000 total, $70,000 average**. Ask: "Which would you
discuss first?"

Use the risk notes to compare Fabrikam with Wide World Importers. A
recommendation needs a reason; the largest deal is not automatically best.
Leave source data unchanged. Save adding a deal until after the original
skill metrics have been checked.

## 11:14-11:19 | Canvas: put the meeting brief beside Chat

Use step 2 from the handout. Show `pipeline-brief.md` in an **editor canvas**.
Participants can do the same, or watch if theirs is unavailable.

Say: "Chat is the conversation; this is the shared work surface. We can read
the recommendation while discussing it." This is a document canvas, not an
HTML preview and not an external browser.

The editor uses a repository-backed Markdown file. No web server or Foundry
project is required. Ask the room whether the recommendation cites the deal
and is supported by the source data.

## 11:19-11:27 | Skill: apply the playbook

Open `.github/skills/northstar-pipeline-review/SKILL.md` briefly. Point out the
name, task description, and rules for open pipeline and attention flags.

Say: "A prompt is today's brief. A skill is our reusable playbook, available
when the task calls for it. It doesn't train a new model or connect our CRM."

Use step 3 from the handout and show actual skill invocation when available.
Refresh the dashboard and the brief after generation. Check all-stage totals:

| Metric | Original shared data |
|---|---:|
| All deal value, including Closed Won | $695,000 |
| Open pipeline, excluding Closed Won | $485,000 |
| Weighted open forecast | $248,550 |
| Needs attention | 2: NS-006 and NS-007 |

Ask: "What changed because of the playbook, not because we typed a longer
prompt?" Look for the brand, named metric definitions, and explainable flags.
Use your rehearsed enhanced result if generation is too slow; label it as such.

## 11:27-11:32 | Test a decision and briefly show the wider app

Have participants add a fictional **$50,000 Proposal** deal with a close date
after the snapshot and a non-empty next action. Proposal should now show
**3 deals and $190,000**. With all stages selected, the practice dashboard
shows **$745,000** in all deal value. In the skill-enhanced app, Open pipeline
becomes **$535,000** and Weighted open forecast **$273,550**.

While they try this, use the short [presenter tour](PRESENTER-TOUR.md) to
explain a custom agent and an MCP connection. These are presenter-only.
At 11:31 ask pairs: "Which deal would you prioritize, and did your totals move
as expected?"

## 11:32-11:35 | Two quick shares

Two volunteers get a minute each: share which deal they'd discuss, one number
they checked, or a useful change they noticed from the skill. If a number is
wrong, acknowledge it rather than calling the prototype production-ready.

## 11:35-11:38 | Fusion versus single model

Show the two recorded runs from [MODEL-COMPARISON.md](MODEL-COMPARISON.md).
Show exact picker labels, the same task boundary, results, and available
recorded usage. You may show the usage-inspection prompt, but use the saved
pre-inspection snapshots for numbers. Don't launch two fresh builds now.

Say: "These runs show what the same task consumed and whether the result
worked. Tokens, usage scores, billed credits, and currency aren't interchangeable.
If actual billing isn't available, we say so."

## 11:38-11:40 | Close

Say: "You used a dashboard to make a sales decision and saw how a reusable
playbook changes the result. A canvas made the brief easier to work with.
Model choice is a cost-quality decision we measure, not guess."

## If something blocks the flow

| Problem | Response |
|---|---|
| Desktop app is blocked, or the app asks for Git | Don't install Git; pair with a neighbour or use the practice dashboard |
| Copilot can't read the attached xlsx | Copy the Deals rows from Excel and paste them into the chat |
| Skill isn't discovered | Start a new session in that repo; if still absent, presenter demo. Don't call manual file reading skill invocation |
| Editor canvas unavailable | Open the Markdown file normally and show your prepared canvas screenshot |
| Slow or broken generation | Label and use your rehearsed example; no live dependency installs |
| Added deal disappears on refresh | Persistence isn't required; repeat the action without refreshing |
| Usage or billing inaccessible | Report unavailable; never substitute invented prices |
| Wi-Fi fails | Local fallback and screenshots work offline; new Copilot requests do not |
