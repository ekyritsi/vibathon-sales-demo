# Presenter talk track: build, canvas, skill, MCP

Use the [attendee page](https://ekyritsi.github.io/vibathon-sales-demo/) for
the prompts and the [facilitator guide](FACILITATOR-GUIDE.md) for timings.
Everyone builds separately in a plain chat; no shared app or repository.

## While the app builds

"We work for a fictional company that keeps its opportunities in Excel.
I want an app to browse them, monitor the pipeline and add new deals.
I'm describing the business outcome, not writing code."

Point out Fusion Standard, the attached workbook, and permission requests.
The app must be checked: browse, filter, add and save. Use a workbook copy;
select it in desktop Chrome/Edge and verify the new deal after refresh.

## While overdue highlighting is added

"This is a business rule: show open deals past their close date.
We don't want to flag deals we've already won. We also don't want our new
feature to break adding opportunities or saving to Excel."

Check NS-006 is overdue; Adventure Works is not. Use 1 December 2026.

## Canvas: the work surface beside the conversation

"A canvas is a work surface beside our conversation with Copilot.
Instead of scrolling through chat, we can see and review something we're
working on: this plan, a document, or a preview of an app.
Here, we can discuss the plan and change our minds before building."

Have everyone plan their new idea, not implement it yet. The example is a
Sales meeting view of five upcoming open deals with the nearest close dates.
Show `change-plan.md` in an editor canvas. Ask what they would change.
An external browser is not a canvas. If unavailable, read the plan in chat.

## Skill: three moments, presenter demo

1. Send the create-skill prompt. Say: "We don't want to explain company rules
   every time. We're saving them as a reusable playbook called a skill.
   No app changes yet, just instructions."
2. Point to the rule excluding Closed Won, and to never inventing missing
   information. Say: "This isn't training a new model. It's instructions
   Copilot can load for this job."
3. In a fresh chat on the same laptop, attach the original workbook and ask
   to use `northstar-sales-review`. Say: "The workbook supplies the facts;
   the skill tells Copilot how to review them."

Show actual invocation, then check NS-006 overdue and NS-007 missing a next
action. The skill lives in the presenter's personal Copilot skills folder,
not in the HTML app. It is not automatically shared with the audience.
Attendees may optionally create their own local copies.

Close: "A prompt asks for something once. A skill packages a repeatable way
of doing it."

## MCP: one minute, no new build

Show the connections area or a safe screenshot, not credentials or business data.

"Today we used Excel. MCP is a standard way for Copilot to connect to tools
such as an approved CRM, subject to your permissions. A skill supplies the
playbook; MCP provides access to tools and data. We're not connecting real
company data today."

No live authentication, installations or real-data queries. MCP is not a
permission grant or necessarily read-only. An MCP connection in Copilot does
not automatically connect the generated app to a CRM.

## Recorded model comparison, if shown

Use [MODEL-COMPARISON.md](MODEL-COMPARISON.md): Fusion **Standard**, not the
earlier High run. Standard used 10.59 AI units versus Haiku's 16.66 in this
pair, around 36% fewer. Core UI checks passed for both, but Haiku invented a
next action. These runs built snapshot prototypes, not the Excel-saving app.
Don't call AI units credits or money or promise a universal saving.

## Close

"You turned Excel opportunities into a working app, added a feature and
reviewed a new idea in a canvas, without writing code. What would you build
for your team?"
