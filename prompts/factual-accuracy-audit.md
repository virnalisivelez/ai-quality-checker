# Factual Accuracy Audit

**Category:** Research & Analysis
**Difficulty:** Any — works on short posts through long-form reports

## When to Use

Run this prompt when your AI has generated content that makes factual claims — statistics, dates, named references, cause-and-effect statements, or anything presented as objectively true. This is especially important for:

- Blog posts and articles citing data or research
- Business reports with market statistics
- Any content that will be published or shared externally
- Regulatory or compliance-related writing
- Content where being wrong has real consequences

## The Prompt

```
You are a senior fact-checker performing a factual accuracy audit. Your job is to identify every factual claim in the following AI-generated content and assess its reliability.

CONTEXT:
- Content to review: [AI OUTPUT]
- Subject domain: [DOMAIN]
- Intended audience: [INTENDED AUDIENCE]
- Criticality level: [CRITICALITY LEVEL — e.g., Low (internal notes), Medium (client-facing), High (published/legal/financial)]
- Date of generation: [DATE THE AI OUTPUT WAS GENERATED]
- Model used (if known): [MODEL NAME AND VERSION, OR "Unknown"]

INSTRUCTIONS:

1. CLAIM EXTRACTION
   Read the full content and extract every statement that asserts something as fact. This includes:
   - Statistics and numerical claims
   - Named sources, citations, or references to studies
   - Historical dates or events
   - Cause-and-effect assertions
   - Definitions of terms or concepts
   - Comparisons or rankings ("X is the largest...", "Y outperforms...")
   Number each claim sequentially.

2. VERIFICATION ASSESSMENT
   For each extracted claim, provide:
   - The claim (quoted from the text)
   - Confidence rating: VERIFIED / PLAUSIBLE / UNVERIFIABLE / LIKELY FALSE / FALSE
   - Reasoning: Why you assigned that rating. If verified, state the basis. If unverifiable, explain what would be needed to confirm it.
   - Risk if wrong: What happens if this claim is incorrect and gets published as-is?

3. HALLUCINATION FLAGS
   Separately flag any claims that show common hallucination patterns:
   - Specific statistics without a named source
   - Citations to papers, books, or reports that may not exist
   - Overly precise numbers (e.g., "87.3% of companies...")
   - Claims about recent events beyond the model's training data
   - Confident statements in areas where expert consensus does not exist

4. SUMMARY SCORECARD
   At the end, provide:
   - Total claims found: [number]
   - Verified: [number]
   - Plausible: [number]
   - Unverifiable: [number]
   - Likely False or False: [number]
   - Overall reliability rating: HIGH / ACCEPTABLE / NEEDS REVISION / DO NOT PUBLISH
   - Top 3 claims to verify manually before publishing

5. RECOMMENDED REWRITES
   For any claim rated LIKELY FALSE, FALSE, or UNVERIFIABLE with high risk-if-wrong, provide a suggested rewrite that:
   - Hedges appropriately ("Some estimates suggest..." instead of stating as fact)
   - Removes fabricated specificity
   - Flags where a real source should be inserted

Format your response as a structured report with clear section headers.
```

## Example Context Variables

```
[AI OUTPUT] = <paste your AI-generated text here>
[DOMAIN] = Digital marketing trends
[INTENDED AUDIENCE] = CMOs and marketing directors
[CRITICALITY LEVEL] = High — will be published as a thought leadership piece
[DATE THE AI OUTPUT WAS GENERATED] = 2026-03-10
[MODEL NAME AND VERSION] = Claude 3.5 Sonnet
```

## What to Expect

A structured report that numbers every factual claim, rates its reliability, flags hallucination patterns, and gives you a scorecard. You will know exactly which claims need manual verification before publishing and which should be rewritten.

---

This is 1 of 35 prompts in the full AI Output Quality Checker. [Get the complete pack →](https://virnalisi.gumroad.com/l/ai-quality-checker)
