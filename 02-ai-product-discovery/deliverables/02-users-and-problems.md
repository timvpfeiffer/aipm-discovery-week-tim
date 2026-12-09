# 02: Users and Problems

Evidence IDs refer to [00-evidence-ledger.md](00-evidence-ledger.md). Status: provisional. The segments below rest on practitioner experience and desk research, not interviews.

## Experience Map: "A routine changeover on an existing cell"

| Stage | What happens | Who | Pain or consequence | Evidence |
|---|---|---|---|---|
| 1. Trigger | A new order arrives with a different box count or stacking pattern | Shift lead | None yet | P1 |
| 2. Assess | Is this a software-only change, or does it need a new gripper or fixture? | Shift lead, maintenance | Often unclear; if tooling changes, software help is irrelevant | P3 |
| 3. Request change | Call the integrator or the in-house expert | Shift lead | Waits of days; call-out costs | P1, E6 |
| 4. Workaround | Handle parts by hand, or postpone the order | Operator | Robot idle, extra labour, delivery risk | P2, E9 |
| 5. Program | The expert edits RAPID or URScript, or uses a vendor wizard | Integrator | Vendor-specific language; mixed fleets are harder | E8 |
| 6. Validate | Dry run at reduced speed; safety check | Expert, safety officer | Possible risk re-assessment | E13, E14 |
| 7. Run and log | Production runs; changes are seldom documented | Operator | Weak traceability | Assumption |

The product could address stages 3–5 and 7. It cannot address stage 2 or the physical part of stage 6.

## Provisional Segments

| Segment | Goal | Behaviour | Constraint | Decision need | Evidence |
|---|---|---|---|---|---|
| **S1 Operator or shift lead (primary)** | Keep the cell producing through small changes | Knows the process; avoids touching the robot program | No programming skill; little time on shift | "Can I safely make this change myself, now?" | P2, D1 |
| S2 In-house automation engineer | Spend less time on trivial change requests | Writes and maintains programs; the bottleneck for everyone | Mixed-vendor fleet | "Can I hand routine changes to operators without risk?" | P1, E8 |
| S3 Plant manager / buyer | Utilisation and payback | Weighs integrator cost against idle time | No IT department; compliance | "Does this pay back, and does it create liability?" | E6, E14 |
| Minority: IT/OT-cautious firm | Keep OT isolated | Blocks cloud tools on the cell PC | Security policy | "Does anything leave the site?" | P4, E10 |

## Ranked Pain-Point Hierarchy

| Rank | Pain (consequence + context) | Underlying friction | Evidence | Confidence |
|---|---|---|---|---|
| 1 | Robot idle or used for only one job while small changes wait for the expert | Change authority and skill sit with one scarce person | P1, E6, E9 | Medium |
| 2 | Each vendor's language needs its own expert | No common interface across brands | E8 | High |
| 3 | Operators don't trust changing the program themselves (fear of crashes) | No safe, bounded way to make a change, and no preview | P2, A3 | Low–medium |
| 4 | Changes are poorly documented | No automatic log | Assumption | Low |
| (Contradiction) | For many changeovers, tooling, not software, is the bottleneck | Physical setup | P3, E7 | Medium |

## Open Questions (No Evidence Yet)
- How many changeovers per month are software-only? (A1, P3)
- What does one integrator call-out cost, and how long is the wait?
- Would operators be *allowed* to change the robot program, given company and union rules?

## Quality Review
- [x] Segments differ by goal, constraint and decision need
- [x] The map covers more than the interface (assessment, tooling, safety)
- [x] Pains state consequence and context
- [x] The contradicting view (P3) stays visible, and a minority segment is listed
- [x] Open questions written
