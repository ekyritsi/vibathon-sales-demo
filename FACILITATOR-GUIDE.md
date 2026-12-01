# Facilitator guide: Northstar Vibathon, 11:00-11:40

The story is **shared context -> working app -> canvas -> reusable skill**.
Participants make business decisions, not a series of cosmetic prompt changes.
The Fusion comparison is prepared in advance and shown at the end.

## Preparation

- Confirm Copilot app installation, account access, and sign-in before the day.
- Share the attendee page https://ekyritsi.github.io/vibathon-sales-demo/ ahead
  of time (event account, Git, app, ZIP). No Git installed?
  Download ZIP, extract, and open the extracted folder as a local workspace.
  Rehearse this exact path on an attendee-style machine without Git.
- Rehearse all three [handout](ATTENDEE-HANDOUT.md) steps in your actual app
  build. Confirm the editor canvas and project skill discovery. Start a fresh
  session in the repo if the skill was added after the original session started.
- Verify the skill is listed; when used, show actual invocation evidence.
  A file read or a claim in the answer is not proof of skill invocation.
- Download and open `fallback/index.html`. It is a base-build fallback with
  the shared data, not a prebuilt demonstration of the skill.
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

## 11:03-11:09 | Build together

Paste step 1 from the handout on your screen. Have participants submit the
same prompt in their own repo folders immediately, rather than waiting until
your build finishes.

Point out that the brief references files already in the workspace.
Review expected file permissions. Let the assistant build the root-level
`index.html`; no attendees need terminal commands or package installations.

If yours takes more than four minutes, show the base fallback while it works.
Pair attendees with setup problems instead of troubleshooting machines live.

## 11:09-11:14 | Use and challenge the app

Open the generated file by double-clicking. Filter to Proposal: **2 deals,
$140,000 total, $70,000 average**. Ask: "Which would you discuss first?"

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

Have participants add a fictional **$50,000 Proposal** deal with a future
close date and a non-empty next action. Proposal should now show **3 deals
and $190,000**. With all stages selected, Open pipeline becomes **$535,000**
and Weighted open forecast **$273,550**.

While they try this, use the short [presenter tour](PRESENTER-TOUR.md) to
explain a custom agent and an MCP connection. These are presenter-only.
At 11:31 ask pairs: "Which deal would you prioritize, and did your totals move
as expected?"

## 11:32-11:35 | Two quick shares

Two volunteers get a minute each: show a useful change from the skill and
one thing they checked. If a number is wrong, acknowledge it rather than
calling the prototype production-ready.

## 11:35-11:38 | Fusion versus single model

Show the two recorded runs from [MODEL-COMPARISON.md](MODEL-COMPARISON.md).
Show exact picker labels, the same task boundary, results, and available
recorded usage. You may show the usage-inspection prompt, but use the saved
pre-inspection snapshots for numbers. Don't launch two fresh builds now.

Say: "These runs show what the same task consumed and whether the result
worked. Tokens, usage scores, billed credits, and currency aren't interchangeable.
If actual billing isn't available, we say so."

## 11:38-11:40 | Close

Say: "You supplied context, used the result, and applied a repeatable playbook.
Copilot helped implement it. A canvas made the output easier to work with.
Model choice is a cost-quality decision we measure, not guess."

## If something blocks the flow

| Problem | Response |
|---|---|
| Download unavailable | Use the approved ZIP shared before the session or pair up |
| No Git | Extract the ZIP and open that local folder; don't install Git live |
| Plain local folder is unsupported in attendee's build | Pair with a working setup; don't promise unavailable support |
| Skill isn't discovered | Start a new session in that repo; if still absent, presenter demo. Don't call manual file reading skill invocation |
| Editor canvas unavailable | Open the Markdown file normally and show your prepared canvas screenshot |
| Slow or broken generation | Label and use your rehearsed example; no live dependency installs |
| Added deal disappears on refresh | Persistence isn't required; repeat the action without refreshing |
| Usage or billing inaccessible | Report unavailable; never substitute invented prices |
| Wi-Fi fails | Local fallback and screenshots work offline; new Copilot requests do not |
