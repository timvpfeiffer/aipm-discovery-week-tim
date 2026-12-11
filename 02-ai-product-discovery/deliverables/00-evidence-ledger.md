# Evidence Ledger: Local Robot Agent for SME Robot Cells

Shared by all four Module 02 deliverables. Version 1, 2026-12-09.
Main inputs: the `robodk-smoke-test` repo (code, tests, `reports/Local robot agent for SMEs.md`, `research_notes/`) and the team's practitioner experience (industrial engineering in process automation and robot assembly).

**Types:** Evidence (E) = observed or cited · Practitioner (P) = team member's first-hand experience, one source · Inference (I) · Assumption (A) · Decision (D)

## Evidence Ledger

| ID | Claim or observation | Type | Source and date | Confidence | Limitation | Next action |
|---|---|---|---|---|---|---|
| E1 | Claude Code wrote Python on its first attempt that moved a RoboDK robot through an 80 mm triangle and back to start | Evidence | repo commit da988a2 | High (for simulation) | Simulation only; one task | None |
| E2 | A 7-tool MCP server (`mcp_server.py` / `robot_tools.py`) lets an LLM pick, place and stack boxes inside server-side limits on reach, speed and motion count | Evidence | repo `mcp_server.py`, `test_mcp_server.py` | High (in simulation) | Not yet tested with local models | Run the 2×2 evaluation |
| E3 | One-shot LLM code generation for robot controllers "remains unreliable" without a test-and-repair loop | Evidence | arXiv 2603.00455 | Medium | Academic setting | None |
| E4 | On BFCL v4 (multi-turn), Opus 4.5 scores 68%, Qwen3-8B 42% and xLAM-2-8B 70% | Evidence | benchmarklist.com mirror, 2026-05-27 | Medium | Secondary mirror; not robot tasks | Re-test on our task set |
| E5 | Small local models sometimes *describe* a tool call instead of making it (silent failure) | Evidence | AAIF blog (Goose test) | Medium | Single hands-on test | Detect by comparing the model's answer with the server log |
| E6 | Integrators are needed "even for small updates"; integration costs up to 4–5× the robot price | Evidence | NIST GCR 24-054; MIT Work of the Future | High | US data | None |
| E7 | Survey barriers: capital cost (71%) and lack of experience (61%) rank above programming | Evidence | McKinsey via NIST GCR 24-054 | High | Ranks firms *without* robots too | None |
| E8 | Changeover time and incompatible vendor languages are named barriers for small firms | Evidence | NIST GCR 24-054 | High | US data | None |
| E9 | Cobots are sometimes used as little as 20% of the time | Evidence (weak) | CDA Magazine, vendor anecdote | Low | Unverified vendor figure | Ask in interviews |
| E10 | 42% of German firms used cloud AI in 2026, up from 26% in 2025; 64% call cloud AI a security risk | Evidence | Bitkom Cloud Report 2026; heise | High | Not specific to manufacturing OT | None |
| E11 | ABB, KUKA (GPT-4o on Azure) and FANUC (Gemini) assistants are cloud-based, engineer-facing or still demos; Augmentus ships cross-vendor natural-language programming | Evidence | `research_notes/competitive_landscape.md` | High | Market moves fast | Recheck before the pitch |
| E12 | At least two community RoboDK MCP servers already exist | Evidence | LobeHub, Glama | High | Unknown quality | Note as prior art |
| E13 | Safety functions need safety-rated hardware or software (ISO 10218:2025, ISO 13849); Python guards are not safety functions | Evidence | ANSI; ISO TR 5469 | High | None | Restate the safety claim |
| E14 | Adding an AI command layer may count as a *substantial modification* under the EU Machinery Regulation | Evidence (legal reading) | EUR-Lex 2023/1230 | Medium | Interpretation, not legal advice | Legal check before any pilot |
| E15 | Only about 2% of US firms use robots | Evidence | NBER w30659 | High | US data | Size the segment for the EU |
| E16 | Germany: 449 robots per 10,000 manufacturing workers, highest in Europe, top 4 worldwide | Evidence | IFR World Robotics 2025; GTAI press release | High | IFR and GTAI disagree on rank (3rd vs 4th) | None |
| E17 | Germany's skilled-worker gap grows 47% to about 723,000 by 2029; mechatronics is among the shortage jobs | Evidence | IW Köln, Kurzbericht 61/2026 | Medium | Trend projection, not a forecast | None |
| E18 | VDMA expects German robotics and automation sales to fall 5% to €14.1bn in 2026 | Evidence | VDMA R+A forecast, Feb 2026 | High | Market contraction, not a lack of need | Frame as "get more from robots already owned" |
| E19 | KUKA reports up to 80% faster programming of simple tasks with iiQWorks.Copilot | Evidence (vendor claim) | Microsoft customer story; KUKA iiMagazine 2025 | Low | Marketing claim | Measure our own speed-up |
| D3 | Market focus: Germany first | Decision | Team, 2026-12-10 | n/a | None | None |
| D4 | Value framing: the agent speeds up experts and lets operators make routine changes; it does not replace experts | Decision | Team, 2026-12-10 | n/a | None | Time the expert speed-up in the capstone |
| P1 | In SME robot cells, small changes (new part count, stacking pattern, position offset) often wait days for the integrator or the one in-house expert | Practitioner | Team experience (Tim) | Medium | One person's view; **add a concrete example** | Confirm in 3–5 interviews |
| P2 | Operators know the process well but cannot edit RAPID or URScript; they work around the robot (manual handling) rather than change it | Practitioner | Team experience (Tim) | Medium | **Add the setting and frequency** | Observe one changeover |
| P3 | Many changeovers also need gripper, fixture or vision changes, so software is often not the bottleneck | Practitioner | Team experience (Tim) | Medium | Share of cases unknown | Ask for the share in interviews |
| P4 | Plant OT networks are often isolated from the internet by IT/OT policy | Practitioner | Team experience (Tim) | Medium | Varies by firm | Ask about policy in interviews |
| I1 | Most of the safety and audit value comes from the constrained MCP layer, not from the model being local | Inference | Research report, from E2, E3, E13 | Medium | Untested | 2×2 evaluation |
| I2 | The opening is the overlap no player covers: local + vendor-neutral + MCP + tested skills only | Inference | From E11, E12 | Medium | Siemens Edge and Augmentus could close it | Monitor |
| A1 | Robot-owning SMEs re-task often enough (e.g. weekly) for this to matter | Assumption | No dataset exists | **Unknown, highest impact** | None | Interviews |
| A2 | A local 8–32B model can reach acceptable reliability (e.g. pass^5 ≥ 90%) on single-intent re-tasking commands | Assumption | Extrapolated from E4 | Low–medium | None | Evaluation |
| A3 | Operators will trust and use a chat or voice interface on the shop floor | Assumption | None | Unknown | None | Non-programmer test |
| A4 | Firms will accept an AI command layer without having to redo the cell's risk assessment | Assumption | Contradicted in part by E14 | Low | None | Expert or legal check |
| D1 | Primary user: operators and shift leads of *existing* robot cells in SMEs | Decision | Team, 2026-12-09 | n/a | None | None |
| D2 | Drop the claim "Safe by design"; use "operational guards designed to sit above certified safety functions" | Decision | From E13 | n/a | None | Update the pitch |

## Contradiction Log

| Evidence IDs | Tension | Possible explanation | What would distinguish it? |
|---|---|---|---|
| P1, E6, E8 vs E7 | Programming friction is real, yet surveys rank capital cost first | Surveys mix firms with and without robots; friction matters only after purchase | Interview robot *owners* only |
| E10 vs P4 | Cloud AI adoption is rising, yet OT networks stay isolated | Cloud for office and engineering use, local for runtime | Ask which policy applies to the *cell PC* |
| P2 vs P3 | Operators can't edit programs, yet software may not be the bottleneck | It depends on whether the changeover changes tooling | Classify the last 10 changeovers in one plant |
| E4 (xLAM 70%) vs E5 | Some small models score high, others fail silently | Harness and fine-tuning matter more than size | Same harness, several models |

## AI Summaries Corrected by the Team

| AI output | Correction | Why |
|---|---|---|
| The earlier pitch said "cloud AI is not acceptable" | Changed to "local-first is a sensible default" | E10 contradicts the absolute claim |
| The earlier pitch said "safe by design" | Replaced by D2 | E13 |
| The draft persona "SME without robots" | Replaced by D1 | E7, E15: the agent does not help with capital cost |
