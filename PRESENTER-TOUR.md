# Presenter cues: playbook, specialist, connection, work surface

Show skills and canvases during the live build. Attendees with a working
Copilot app can follow the same steps in the [handout](ATTENDEE-HANDOUT.md).
Keep the agent/MCP explanation to two minutes while everyone tries adding
a deal in their dashboard at 11:27.

## Skill: the reusable playbook (during step 3)

Show `.github/skills/northstar-pipeline-review/SKILL.md`, then its actual use.

Say: "We don't want to redefine open pipeline and attention flags every time.
The skill packages that playbook. It supplies guidance, not new model training."

Point to the $248,550 weighted open forecast and explain the probabilities
are fictional assumptions. The skill comes in the optional workshop ZIP;
no marketplace or package installation is needed. It may also be
selected automatically if the assistant judges it relevant. Don't claim a
strict no-skill baseline for step 1 unless you actually checked the invocation.

## Canvas: the shared work surface (during step 2)

Use the editor canvas to show the repository's generated `pipeline-brief.md`
beside Chat. Ask whether its recommendation follows from the records.

Say: "Chat is where we discuss; the canvas is where we work with the result."

The prompt asks for a real repository-backed editor canvas. It does not need
a local server. An external browser displaying `index.html` is not a canvas.
If the editor is unavailable, state that and use your prepared screenshot.

## Agent: the specialist (one minute at 11:27)

Show one available custom agent's role and instructions in your actual app.
If none is available, use a real, safely cropped screenshot from rehearsal
or just explain the concept without implying one is configured.

Say: "An agent can work toward a goal with tools it is allowed to use. A
custom agent specializes the assistant's role, instructions, and tool choices.
Think of a reviewer checking a proposal. A skill is the playbook; the agent
is the specialist that can use it."

Don't launch a separate agent task or add setup requirements for attendees.

## MCP: the connection (one minute at 11:28)

Show a safe, already configured connection's tool descriptions, not its
credentials or business data. A screenshot is enough.

Say: "Model Context Protocol is a standard way for AI apps to work with tools
and data offered by connected servers. Think of an approved business-system
integration. Today's JSON is local sample data, not MCP and not a live CRM."

MCP is not a permission grant or necessarily read-only. Authentication,
permissions, policy, and required approvals still apply. A connection available
to Copilot does not automatically become part of the HTML dashboard. Don't
connect an account, query real company data, or install anything live.

## Model choice: the measured tradeoff (11:35)

Use [MODEL-COMPARISON.md](MODEL-COMPARISON.md) to show recorded Fusion and
single-model runs. The assistant cannot reliably change the model by being
asked in a prompt; select it in the app first. Do not equate an internal
weighted cost score with credits or currency.
