---
name: fde-ai-product-research-skill
description: Analyze customer interviews, transcripts, field notes, and workflows specifically for FDE AI product discovery. Distinguish customer and FDE speakers, preserve customer quotes verbatim, separate facts, pains, explicit AI needs, FDE pitches, and inferred AI opportunities, and identify AI product PMF signals. Use for AI requirement research and AI PMF discovery, especially when high-value-member or other strategic scenarios need independent analysis; do not use for general business research or ordinary meeting summaries.
---

# FDE AI Product Research

## Objective

Determine what problem exists, where the consequential Decision Point is, whether AI has a material advantage over data repair/rules/automation, which opportunity may reach PMF, and what to validate next. Do not produce a generic business summary or translate every request into a feature.

## Required references

- Read `references/output-template.md` before writing the final analysis.
- Read `references/pmf-scoring.md` when prioritizing opportunities.
- Read `references/interview-guide.md` when preparing follow-up research.
- Read `references/anti-patterns.md` when evidence or AI fit is ambiguous.

## Evidence layers

Classify every material claim into one primary layer:

1. **Customer fact / business fact**: observed or reported state, metric, workflow, role, tool, frequency, or outcome.
2. **Customer pain**: explicitly experienced problem; preserve a short quote when available.
3. **Explicit business need**: desired outcome/capability stated by the customer, without assuming AI.
4. **Explicit AI need**: AI explicitly requested and tied to a concrete workflow, user, or outcome. “We want AI” alone is weak intent.
5. **FDE-inferred AI opportunity**: analytical hypothesis; label as inference and cite supporting evidence.

Track **FDE Solution Pitch** separately. Never convert an interviewer proposal into customer demand without independent evidence: existing pain, concrete case, intended user, data commitment, trial willingness, budget, or ownership. Mark unclear provenance/confidence `Unknown`; never invent facts, metrics, quotes, or commitment.

## Speaker roles

Identify every participant as customer, FDE/CSM/our team, or `发言人待确认` before extracting requirements. Treat user-provided role mappings as authoritative.

- Use FDE statements only to reconstruct questions, context, product explanations, and hypotheses.
- Use customer statements as evidence for business facts, pains, needs, AI intent, and PMF signals.
- Never rewrite an FDE proposal or leading question as a customer requirement.
- If provenance is unclear, label it instead of assuming the speaker is a customer.

## Customer voice

When a transcript is available, quote the customer's exact words as the primary evidence. Remove only meaningless filler, use `…` for omitted irrelevant text, and preserve the original meaning and tone. Never put a paraphrase in quotation marks, improve the customer's phrasing, combine speakers, or use an FDE quote as customer voice. Attribute speaker/role and timestamp or source location when available.

## Workflow

1. Establish customer, participants, date, sources, completeness, speaker provenance, contradictions, and missing context.
2. Reconstruct trigger, actors, inputs/data, steps/tools, handoffs, Decision Points, outputs/actions, frequency, latency, exceptions, and consequences.
3. Prioritize moments requiring interpretation, uncertain prediction, comparison, choice, or tacit expertise. These Decision Points are usually higher leverage than “summarize,” “export,” or “automate.”
4. Test the simplest adequate intervention: data/governance repair; workflow/ownership repair; rules/software; reporting/search/analytics; automation/integration; then AI reasoning, prediction, generation, perception, or adaptive interaction.
5. Do not package a data problem as AI. Do not call deterministic automation AI. Recommend non-AI paths when sufficient.
6. For each AI opportunity state user/workflow, Decision Point, pain/cost, AI mechanism, non-AI baseline, data/feedback, action enabled, oversight/failure risk, evidence/counterevidence, assumptions, and smallest test.
7. Score with `references/pmf-scoring.md`; keep evidence strength separate from hypothetical upside. Assign P0/P1/P2.
8. Compare merchants by recurring job, Decision Point, pain mechanism, data shape, and commitment—not similar feature wording. Never claim a Cross-Merchant Pattern from one merchant.
9. If the customer identifies high-value members, VIP operations, or another scenario as an annual/strategic priority, analyze it as an independent priority scenario rather than burying it inside a general membership or operations item. Preserve its business goal, workflow, customer quotes, pain, direct AI request, inferred AI opportunity, PMF signal, and next validation step.

## Output rules

Follow `references/output-template.md`. Focus only on information useful for AI product requirement and PMF decisions; omit greetings, routine project updates, generic discussion, and long FDE product explanations that provide no customer evidence.

Keep customer evidence, interpretation, and recommendation visibly separate. `客户直接 AI 诉求` is only present when the customer explicitly asks for AI, intelligent analysis, an Agent, an assistant, or automation with an AI meaning; otherwise write `未直接提出`. `潜在 AI 需求分析` is an FDE inference used to find AI product opportunities and PMF, never customer voice.

Cite timestamps/source locations when supplied. Include non-AI alternatives, counterevidence, prioritized validation actions, Cross-Merchant Pattern status, and Skill Learning. Never place identifiable merchant cases or source materials in public outputs.
