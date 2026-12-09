# 01: Product Context Record

Version 1, 2026-12-09. Evidence IDs refer to [00-evidence-ledger.md](00-evidence-ledger.md).

| Field | Content |
|---|---|
| **Product direction** | Let robot cells that SMEs already own be re-tasked for routine handling jobs in plain language, through a small set of tested skills, with every action checked and logged, running offline on site (E2, I1). |
| **Primary user** | An operator or shift lead at an SME manufacturer with an existing ABB or UR cell doing high-mix, low-volume handling (D1, P2). |
| **Current alternative** | Call the integrator or the one in-house robot expert and wait days (P1, E6). Meanwhile, do the job by hand or leave the robot on its old task (P2, E9). Alternatives such as vendor wizards (UR palletising), teach pendant and Augmentus also exist (E11). |
| **Current evidence** | A working simulation prototype (E1, E2); desk research on benchmarks, market and regulation (E3–E15); practitioner experience (P1–P4). **No user interviews yet.** |
| **Business context** | The buyer is the plant manager or owner; the production lead decides; IT/OT signs off. Value comes from fewer integrator call-outs, less idle robot time and 1–2-year payback expectations. Constraints: no IT department, the Machinery Regulation (applies from Jan 2027) and conformity re-assessment (E14). |
| **Responsible-AI boundaries** | The LLM never acts as a safety function (E13, D2). It may call only tested skills, and every call passes deterministic guards. A human confirms every plan before it runs, and a simulation preview comes first. Nothing leaves the site. Unacceptable uses: free code execution on the robot PC at runtime, and bypassing the safety controller. |
| **Unknowns (top 5)** | A1 how often SMEs re-task; A2 local model reliability; A3 operator trust and adoption; A4 regulatory re-assessment; P3 the share of changeovers that are software-only. |

## AI Calibration Prompt Used
> Use only the context and sources supplied. Separate evidence, inference and speculation. Ask when essential information is missing. Do not invent user quotes, market facts, competitors or research results. When you propose an idea, state which assumption it depends on and what evidence would test it.

## Assistant Output (Reviewed)
1. **Neutral summary:** The prototype shows that LLM control of RoboDK works in simulation. The open question is whether a bounded, offline agent lets operators re-task robots reliably.
2. **Contradictions:** see the Contradiction Log in the ledger (programming vs capital cost; cloud adoption vs OT isolation).
3. **Five highest-impact assumptions:** A1, A2, A3, A4, P3.
4. **Questions that need real evidence:** re-task frequency and cost (user); cloud policy for the cell PC (market/IT); pass^k reliability (technical); substantial modification (legal).

## Quality Gate
- [x] Specific user and context (D1)
- [x] Current alternative stated
- [x] Sources inspectable (ledger links)
- [x] Unsupported claims labelled as assumptions
- [x] No sensitive data given to the assistant (no customer or plant data used)
- [ ] Team agrees on the top unknowns: **confirm in class**
