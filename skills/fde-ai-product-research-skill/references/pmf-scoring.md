# AI PMF Scoring

Score each dimension 0–3 and attach evidence. Use `Unknown` when missing; do not manufacture precision.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| Problem severity | No cost | Mild | Material loss/risk | Critical repeated loss |
| Frequency & reach | Rare | Narrow | Recurring | Core, high-scale |
| Decision leverage | None | Simple rule | Judgment affects action | High-stakes uncertainty/tacit expertise |
| AI advantage | Non-AI sufficient | Convenience | Material improvement | Otherwise infeasible |
| Data readiness | None/blocked | Major gaps | Usable with prep | Accessible plus feedback labels |
| Workflow fit | No user/action | High friction | Clear insertion point | Embedded action/feedback loop |
| Measurability | None | Proxy | Operational KPI | Direct business KPI/baseline |
| Commitment | Polite interest | Discussion | User/data/time offered | Owner, trial, budget, or active workaround |
| Repeatability | One-off | Superficial similarity | Several similar cases | Confirmed shared job/data/value |
| Risk & feasibility | Blocking | Major unresolved | Manageable | Low risk, feasible |

Report sum and `known dimensions / 10`. Treat severity, AI advantage, data, workflow fit, and commitment as gates. AI advantage 0 normally means non-AI. Unknown data or commitment prevents P0 unless P0 is a cheap test resolving that unknown. Safety/compliance/rights blockers override totals.

- **P0 — validate immediately:** material problem, concrete user/Decision Point, plausible AI advantage, and a near-term evidence-producing test. This means validate, not build.
- **P1 — promising:** important assumptions remain; name the exact promotion criterion.
- **P2 — defer/reject/solve differently:** weak pain, pitch-led demand, adequate deterministic solution, blocking data/risk, or thin evidence.

Cross-merchant confidence: one case is a merchant hypothesis; two independent matching jobs/pain mechanisms are emerging; confirmed requires multiple cases with comparable workflow, data, value, willingness, and documented exceptions.
