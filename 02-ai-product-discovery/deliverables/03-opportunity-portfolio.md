# 03: Opportunity Portfolio

Opportunity question: *How might operators of an existing robot cell complete routine re-tasking without waiting for an expert, while staying inside tested, safe limits?*

| # | Opportunity | Mechanism (how value is created) | Evidence | Key assumption | Cheapest useful test |
|---|---|---|---|---|---|
| O1 | **Constrained local agent** (current concept): natural language → LLM selects 1 of ~7 tested skills → guards → plan preview → operator confirms | Removes the skill barrier; guards provide bounds; offline | E2, I1, P4 | A2 local reliability, A3 trust | 2×2 eval + timed non-programmer test in RoboDK |
| O2 | **Parameter form, no LLM** (simpler alternative): fixed form fields (count, target, speed) call the same MCP skills | Removes the skill barrier with no AI uncertainty | E2, E11 (UR wizards) | Operators' tasks fit a fixed form | Paper or HTML mock-up with 3 operators |
| O3 | Cloud model over the same MCP layer | Same bounds; higher reliability; data leaves site | E4, E10 | Cloud is allowed for the cell PC | Run the same eval with Claude via MCP |
| O4 | Engineer copilot: Claude Code at design time writes and tests new skills | Speeds up S2; doesn't empower operators | E1, E3 | Engineer time is the bottleneck | Time 3 new skills built with vs without it |
| O5 | Change log and audit only | Traceability for compliance | E14 | Documentation is a felt pain | Ask in interviews |

## Mechanism Comparison: O1 vs O2

The key question is whether the LLM adds value over a form. Both use the same skills and guards. The LLM only helps when instructions vary more than a form can capture, e.g. "stack 2 to 10 on the green box". If operator tasks are highly regular, O2 wins on reliability and cost.

## Recommendation
**Prototype O1, and keep O2 as the comparison baseline** in the same test. O3 runs as one cell of the 2×2 evaluation. O4 is the existing way the skills get built, so it is not a separate bet.

## Experiment Card

| Field | Content |
|---|---|
| Hypothesis | An operator with no programming skill completes 5 routine re-tasking jobs in RoboDK with O1 faster and with no more errors than with O2, and the local model reaches pass^5 ≥ 90% on single-intent commands |
| Tests | A2, A3 |
| Method | 2×2 eval ({free code, MCP} × {cloud, local}) on 40–60 instructions in tiers (simple, chained, ambiguous, out-of-scope, adversarial); 3–5 participants try O1 and O2 |
| Metrics | pass^5; silent-failure count (model claim vs server log); time per successful task; guard blocks on red-team prompts; preference |
| Stop / change rule | Local pass^5 < 70% on simple tasks → move to a hybrid design or to O2. Operators prefer O2 → drop the LLM at runtime |
| Cost | About 2 weeks, simulation only, no hardware risk |
