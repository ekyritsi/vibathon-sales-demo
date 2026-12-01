# Presenter demo: Fusion Standard versus Haiku

**Question:** "What did this task consume, and was the result useful?"

Do not predict the single-model cost from the Fusion run. Run both. Do not
assume the cheaper run is the better result, or that Fusion must be better.

## Rehearse two comparable runs before the workshop

1. Make two fresh copies of the same repository revision, with no generated
   root-level `index.html` or `pipeline-brief.md`. Keep the shared data and skill
   identical. Do not give either run a previous run's output.
2. Create a fresh session in each copy. In the actual app picker, choose an
   available **Fusion** option for run A and a specific **single model** for
   run B. Record the exact labels and Fusion tier, not just "simple model".
   A chat prompt cannot be relied on to switch the session's model.
3. Keep task prompt, permissions, tools, skill availability, and working mode
   the same. Send an identical build prompt to both. The current handout builds
   an Excel-saving app; do not compare that with a snapshot-prototype run.
4. Define the measurement boundary as **submission of that build prompt to
   completion of the initial answer**, before any inspection or follow-up.
   Record start/end times and initial usage immediately. Include any
   automatically invoked subagents if their usage is exposed; state coverage
   gaps. Record interventions or retries rather than hiding them.
5. Check both outputs with the same checks: exactly eight source records,
   Proposal = 2 deals / $140,000 / $70,000 average, adding a $50,000 Proposal
   gives 3 / $190,000, and double-click opening works offline. Run these checks
   after the initial usage snapshot. Do not count later repairs as initial-build
   cost; report them separately if performed.
6. Save the two session IDs, outputs, and exact usage snapshots in your own
   demo notes. Don't commit private usage or billing exports to the workshop repo.

This compares the **base build only**, not the later feature, canvas or skill requests.
If comparing the complete exercise, repeat the same steps for both and measure
the same complete scope. Never compare a whole Fusion session with one
single-model request. One pair of runs is a demo observation, not a benchmark;
cache state, routing, tool choices, and service conditions can affect results.

## Prompt: inspect what this run consumed

Use this only after recording the build's usage snapshot:

```text
Show the recorded usage for the initial Northstar dashboard build in this
session, from its build prompt through the initial answer, excluding this
question and later turns. Use actual available session usage data only.
Report the exact selected mode/model and Fusion tier if exposed, elapsed
time, input/output/cache tokens, and billed credits or charge if explicitly
available. Include child-agent usage only when measured and say what is missing.
Cite the source and measurement scope for each number.
Do not treat a field called "cost", model multiplier, weighted usage score,
or token count as currency or billed credits unless its documented units say so.
If this turn-level scope or a metric is unavailable, say "unavailable"; do not
substitute whole-session totals, estimate pricing, or infer the alternative
model's cost. Do not switch models or start another build.
```

The assistant may not have access to billing or precise turn-level usage.
Use the app's recorded usage display or an approved billing source when available.
If only whole-session usage is visible, label it as such and do not present
it as the initial build's cost. A usage-inspection question can itself consume
usage: use the **pre-question snapshot**, not the final session total.

## Prompt: compare the two recorded snapshots

In a separate comparison conversation, provide the two non-sensitive snapshots
(or their session IDs if that conversation can actually access their records):

```text
Compare these two recorded Northstar build runs. A is Fusion and B is the
named single model. Use only the attached/pasted usage snapshots and check
results; don't estimate missing prices or treat weighted "cost" as currency.
Show scope, exact mode/model/tier, elapsed time, verified outcome, and the
actual usage metrics with units. Only calculate a difference or ratio when
scope and units match and both values are known; a ratio with zero denominator
is unavailable. Distinguish tokens from billed credits and actual charges.
Say whether child-agent usage is included. Flag missing data, retries,
different scopes, or inconsistent units. Finish with one sentence about the
observed cost-quality tradeoff, without generalizing from these two runs.

Run A: [paste recorded snapshot and check results]
Run B: [paste recorded snapshot and check results]
```

## Current comparison: Fusion Standard, recorded 1 December 2026

Two fresh standalone chats received the same existing Excel workbook and the
same prompt to create a self-contained snapshot dashboard with filtering,
metrics and an add-opportunity form. The prompt explicitly said this was a
prototype and not to claim Excel write-back. These runs **do not measure the
current handout's Excel-saving app**, subsequent features or skill creation.

The presenter selected Fusion Standard in the first chat's picker before the
prompt. Its routing event described a Copilot Fusion selection and a single
chosen model. The internal configuration used `auto` / `balance`; those are
implementation labels, not a claim that the presenter selected a separate
Auto product mode.

Usage below comes from local `assistant_usage_events` for each initial user
turn (`turn_index = 0`). It includes each run's own implementation and checks,
but excludes subsequent turns and independent presenter checks. No child
agents were used. A later empty Haiku follow-up consumed another 2.38 AI units;
that is excluded from both initial-build totals and must not be hidden if
showing whole-session usage.

| Evidence | Fusion Standard | Claude Haiku 4.5 |
|---|---|---|
| Model used | GPT-6.1 Terra | Claude Haiku 4.5 |
| Model calls | 11 | 6 |
| Input tokens (including cache reads) | 691,696 | 395,049 |
| Cache-read tokens | 624,050 | 319,204 |
| Output tokens | 7,115 | 7,971 |
| Recorded AI units (`total_nano_aiu` / 10^9) | **10.5928725** | **16.65729** |
| Billed credits / actual charge | Unavailable | Unavailable |
| Original totals, Proposal filter, +$50,000 Proposal | Passed | Passed |
| Blank next action for NS-007 | Preserved as missing | Invented "Legal review pending" |
| Saves to Excel | No; snapshot prototype | No; snapshot prototype |

Independent browser checks confirmed both showed 8 deals / $695,000, Proposal
2 / $140,000, and then Proposal 3 / $190,000 after adding $50,000.
The source workbook has a blank next action for NS-007.

Observed result: Fusion Standard recorded about **36.4% fewer AI units** in
this pair, and preserved the blank field. Neither app should be described as
equally correct in all respects. This is one observation, not a benchmark,
guaranteed saving or comparison of actual billed credits.

Say: "Same brief, same workbook. Fusion Standard used fewer recorded AI units
in this example, and we also checked data fidelity. We measure the result,
not assume it from the model name."

Fusion Standard selects one model per task and balances cost, quality and
latency. See [GitHub's Fusion documentation](https://docs.github.com/en/copilot/concepts/models/copilot-fusion).

## Historical comparison: Fusion High, not the current demo

The following earlier run used **High**, not Standard, and a different prompt
and data-input method. Keep it as historical evidence only. Do not mix its
numbers or screenshots into the current comparison.

Recorded on 2026-12-01 from two fresh copies of repository revision `fa7b480`,
running step 1's build prompt in autopilot. Usage comes from the app's local
per-call usage records (`assistant_usage_events`) for each session's first turn.

| Evidence | Run A: Fusion | Run B: named single model |
|---|---|---|
| Picker selection | Auto, Fusion tier **High** (`hydrafusion`) | **Claude Haiku 4.5** |
| Model calls recorded | 9, all `claude-opus-5.5` (medium reasoning) | 5, `claude-haiku-4.5` |
| Task scope | Step 1 build prompt to initial answer | Same |
| Elapsed time (first to last model call) | ~84 s | ~61 s |
| Output tokens | 7,634 | 6,840 |
| Input tokens (of which cache reads) | 818,337 (722,648) | 322,814 (249,372) |
| Recorded usage, AI units (`total_nano_aiu` ÷ 10⁹) | **54.29** | **15.09** |
| Billed credits / actual charge | Unavailable | Unavailable |
| Child-agent usage | None recorded | None recorded |
| Same outcome checks passed? | Yes: 8 records; Proposal 2 / $140,000 / $70,000; +$50,000 → 3 / $190,000; no external requests or console errors | Yes, same results |
| Retries or manual interventions | None | None |

Observed tradeoff: on this simple, well-specified task, Fusion recorded about
**3.6× the AI units** of Haiku, and both passed the same checks. Fusion's page
had an inline add form and a "prototype, not a forecast" note; Haiku's used stage
buttons and highlighted an overdue close date and missing next action.
One pair of runs is a demo observation, not a benchmark. AI units are the app's
recorded usage measure, not dollars.

Screenshots: [Run A](docs/model-comparison/run-a-fusion.png) ·
[Run B](docs/model-comparison/run-b-haiku.png)

Say: "Same brief, same data, same checks. The bigger setup used more than three
times the recorded usage here. For a simple, clear task, a lighter model can be
enough; save the heavier option for harder, ambiguous work."
