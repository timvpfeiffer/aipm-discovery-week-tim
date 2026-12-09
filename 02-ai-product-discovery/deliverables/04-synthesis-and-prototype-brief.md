# 04: Discovery Synthesis and Prototype Brief

## Synthesis
1. **The capability is proven; the operating envelope is not.** An LLM can drive RoboDK (E1, E2), but free code generation is unreliable and unbounded at runtime (E3, E5). The value lies in the constrained layer (I1).
2. **The pain is real but narrow.** It is strongest for SMEs that already own robots and re-task them often (P1, E6, E8). It does nothing for the larger group held back by capital cost (E7, E15), or for changeovers that need new tooling (P3).
3. **Local is a sovereignty and availability choice, not the safety mechanism.** Cloud adoption is rising (E10), but cell PCs are often isolated (P4).
4. **Competitors own "natural language".** The open space is local + cross-vendor + MCP + guarded (E11, E12, I2), and above all *evidence* that it works.

**Strongest contradictory evidence:** E7 and P3 suggest that software re-tasking may not be the binding constraint, and A1 (re-task frequency) is completely unvalidated.

**Decision:** *Prototype and research in parallel.* Build the evaluation prototype now, and run 3–5 operator and engineer interviews to test A1 and P3.

**Would change direction:** interviews show fewer than about 2 software-only changeovers per month (→ reframe toward O4 or stop); operators prefer the form (→ O2); local reliability is too low (→ hybrid with cloud fallback).

## Prototype Brief

| Field | Content |
|---|---|
| Target user | S1 operator or shift lead of an existing ABB/UR cell |
| Task | Re-task a pick/place/stack job (count, target, speed) without programming |
| **Primary learning question** | Can a non-programmer reliably re-task a cell through a bounded local agent, and how much reliability does local cost compared with cloud? |
| Core flow | Type instruction → agent maps it to a skill and parameters → plan shown and simulated in RoboDK → operator confirms → execute → result checked against the server log → logged |
| Necessary states | Understood · Needs clarification · Out of scope (refuse and route to the expert) · Blocked by guard (explain the limit) · Running · Done (verified from the log) · Failed (safe stop, return home) |
| Responsible-AI constraints | Only tested skills; deterministic guards outside the LLM; human confirmation before every motion; no network egress; every call logged; claim worded as D2; adversarial test suite |
| Non-goals | Real hardware; gripper, fixture or vision changes; safety functions or certification; free code generation at runtime; `draw_svg` and demo features; SMEs without robots |

## Quality Gate
- [x] Conclusions trace to ledger IDs
- [x] Contradictory evidence visible (E7, P3)
- [x] Compared with the simpler alternative (O2)
- [x] One primary learning question
- [x] Stop and change criteria stated
