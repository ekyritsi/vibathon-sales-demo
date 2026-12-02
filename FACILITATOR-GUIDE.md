# Facilitator guide: Ingram Micro Bangalore, 3 December 2026

**Story:** Excel opportunities -> working app -> overdue feature -> plan in
canvas -> reusable skill -> MCP and close.

## Preparation

- Share the [attendee page](https://ekyritsi.github.io/vibathon-sales-demo/)
  and provide the Ingram Micro account link separately. Setup A-C covers
  credentials, app downloads and the Excel file. Attendees
  use separate plain chats, their own workbook copies and Fusion Standard.
  No Git installation, repository, ZIP, Node/Python setup or server is required.
- Have desktop Chrome or Edge available. Browser file-edit permissions are
  separate from attaching the workbook in Copilot. Keep the original workbook
  unchanged, work on copies and close them in Excel before saving.
- Rehearse the current build prompt, real browser file selection and native
  save permission on the presenter laptop. Refresh/reselect the same file and
  verify the new row. The presenter reported both comparison apps saving and
  retaining the deal after refresh during the guided rehearsal; generated
  apps still vary and must be checked, not assumed to work.
- Earlier automated write-back checks used a simulated browser file handle,
  not a complete native-picker save. Do not present those as manual verification.
- Rehearse personal skill creation and actual invocation in a fresh chat.
  Keep an existing skill safe: the prompt asks before overwriting it.
- Keep a rehearsed app and screenshots of the plan and skill invocation.
  The [backup dashboard](https://ekyritsi.github.io/vibathon-sales-demo/fallback/)
  is an in-memory example, not an Excel-saving fallback. Label the difference.
- Copilot needs internet. Generated apps may also load an Excel library online;
  don't promise offline operation. Don't troubleshoot dependencies live.
- Prepare the [recorded Fusion Standard comparison](MODEL-COMPARISON.md).
  It covers snapshot prototypes, not the current Excel-saving app. Do not
  launch another comparison during the workshop or call AI units billed credits.
- Show MCP through a safe connection description or screenshot. Hide
  credentials and business data; no real-data queries or authentication live.

All copyable prompts are on the attendee page and in the
[handout](ATTENDEE-HANDOUT.md). Use those rather than different prompts on stage.

## Start-3 min | Give them a business role

Show the company section and the workbook.

Say: "We work for Northstar, a fictional company. Our opportunities are in
Excel, but we want an app to browse them, monitor the pipeline and add deals.
You make the business decisions; Copilot writes the code."

Explain the fixed review date: **1 December 2026**. Everyone has the same eight
fictional records. Never paste actual customer or personal data.

## 3-12 min | Watch, then build

Start a new chat, select **Copilot Fusion > Fusion Standard**, attach the
workbook and send the build prompt from step D.

Say: "I'm describing the outcome, not a programming language. Notice that I
also say where it runs, how it saves, and that it must preserve our data."

Attendees repeat in their own chats. They do not need a project folder or repo.
Review permission requests instead of telling people to approve everything.

While it builds, point out that generated software must be checked. Attaching
Excel to Copilot does not give the generated browser app permission to edit it.

## 12-18 min | Browse, add and verify saving

Open the generated app in external desktop Chrome or Edge. Select a working
copy with its file picker. First check the original records:

| Metric | Original workbook |
|---|---:|
| Deals | 8 |
| Total value, including Closed Won | $695,000 |
| Open pipeline, excluding Closed Won | $485,000 |
| Proposal | 2 deals / $140,000 |

Use step E: add Demo Company, $50,000, Proposal, 20 January 2027,
"Send proposal". Give a new unique ID if requested.

Allow saving to the working copy. Refresh, reconnect the same copy if needed,
and verify the deal persists. If available, inspect the row in Excel as well.
Close Excel afterward before the app saves again.

Expected: **9 / $745,000 all deal value**, **3 / $190,000 Proposal**,
**$535,000 open pipeline**. An on-screen update alone is not a successful save.
If it fails, ask Copilot to fix the save or pair attendees; don't claim success.

## 18-23 min | Everyone adds overdue highlighting

Send step F in the same chat. It excludes Closed Won and uses a text label,
not colour alone. Reload and reconnect the workbook if needed.

Check **NS-006, Wide World Importers**, is overdue. **Adventure Works** must
not be flagged even though its close date precedes the review date: it is won.

Say: "You just changed an application by describing a business rule. Now
check that the old features still work, not only that the new colour appears."

## 23-28 min | Their new idea: plan only, in canvas

Show the feature options in step G. The default example is a Sales meeting
view with the five upcoming open opportunities nearest to closing.

Everyone asks for a short plan in `change-plan.md` and the editor canvas,
without implementing it or changing Excel.

Say: "A canvas is a work surface beside our conversation. We can review a plan,
document or app preview while we talk to Copilot. This is a plan, not the
finished feature. What would you change before we build?"

If canvas is unavailable, use the plan in chat and your prepared example.
Do not call an external browser a canvas. Implementation is optional after
the session, not another required build in these 40 minutes.

## 28-32 min | Quick shares and the recorded comparison

Let two attendees share their next idea. If showing another app's issues,
use them to explain how a team captures requests, not as a new setup exercise.

Show the Fusion Standard versus Haiku result: **10.59 versus 16.66 recorded
AI units**, around **36% fewer** for Standard in this one pair. Both core UI
checks passed, but Haiku invented a next action for a blank cell.

Say: "Measure usage and correctness together. This is one observation, not a
promise of savings. AI units are not the same as billed credits or money."

These are separate snapshot-prototype runs. Neither result proves Excel-saving
performance or the cost of the full hands-on exercise.

## 32-38 min | Presenter creates and uses a skill

Use the personal-skill prompt on the attendee page. Participants can watch;
following along is optional and saves a separate copy on each laptop.

While it creates the file, say: "We don't want to repeat company rules in every
prompt. We're saving a reusable playbook. It changes neither the app nor Excel."

Show the file in the editor canvas. Point to excluding Closed Won and never
inventing missing information. This is not model training.

Start a fresh chat on the same laptop, attach the original workbook and ask
to use `northstar-sales-review`. Show actual invocation evidence. A manual
file read or an assistant's claim is not sufficient.

Check **$485,000** open pipeline and flags for **NS-006** and **NS-007**.

Say: "The workbook supplies the facts. The skill supplies our rules. I'm adding
it to my Copilot, not everyone's computers. You can add your own copy."

## 38-40 min | MCP and close

Show the connections area or safe screenshot for one minute.

Say: "Today we used Excel. MCP is a standard way for Copilot to connect to tools
such as an approved CRM, subject to permissions. A skill supplies the playbook;
MCP provides access to tools and data. We're not connecting real company data."

MCP is not a permission grant and can expose write tools. Connections available
to Copilot do not automatically become integrations in the generated app.

Close: "You turned Excel opportunities into a working app, added a feature and
reviewed a new idea in a canvas, without writing code. What would you build
for your team?"

## Recovery

| Problem | Response |
|---|---|
| App blocked or asks for Git | Pair with a neighbour; don't install Git live |
| Copilot cannot read xlsx | Paste Deals rows to explain the layout; still request workbook-opening and saving, not a snapshot |
| Save fails | Chrome/Edge desktop, close Excel, allow editing, reconnect the same working copy; ask Copilot to show and fix the error |
| Deal disappears on reload | Saving has not been demonstrated; fix it or label the limitation |
| Skill not discovered | Check personal SKILL.md location and metadata; fresh chat on the same laptop |
| Canvas unavailable | Read the saved plan in chat and show the prepared screenshot |
| Generation too slow | Pair or show a labelled rehearsed result; backup dashboard does not save to Excel |
| Internet fails | Use local rehearsed app if its dependencies work offline, or screenshots; new Copilot requests need internet |
