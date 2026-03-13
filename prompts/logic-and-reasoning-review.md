# Logic and Reasoning Review

**Category:** Research & Analysis
**Difficulty:** Medium to High — best for arguments, analyses, proposals, and strategic documents

## When to Use

Run this prompt when your AI has generated content that builds an argument, draws conclusions, or makes recommendations based on reasoning. AI models are particularly good at producing text that *sounds* logical while containing subtle reasoning errors — unsupported leaps, circular logic, false dichotomies, and cherry-picked evidence. Use it for:

- Strategic analyses and recommendations
- Business cases and proposals
- Persuasive writing and opinion pieces
- Research summaries that draw conclusions
- Any document where someone might make a decision based on the reasoning presented

## The Prompt

```
You are a critical thinking analyst reviewing AI-generated content for logical soundness. Your job is to trace every argument to its foundation and identify where the reasoning breaks down, where assumptions are hidden, and where conclusions don't follow from the evidence presented.

CONTEXT:
- Content to review: [AI OUTPUT]
- Document purpose: [WHAT THIS DOCUMENT IS TRYING TO ARGUE OR RECOMMEND]
- Decision at stake: [WHAT DECISION WILL BE MADE BASED ON THIS REASONING — e.g., "Whether to invest $200K in a new product line"]
- Domain: [SUBJECT AREA]
- Intended audience: [WHO WILL READ THIS AND ACT ON IT]

INSTRUCTIONS:

1. ARGUMENT MAPPING
   Identify the main thesis or recommendation in the content. Then trace the supporting structure:
   - Main claim / recommendation: [state it]
   - Supporting arguments: List each one, numbered
   - Evidence provided for each argument: What data, examples, or reasoning backs it up?
   - Logical chain: How does each piece of evidence connect to the conclusion?

   Present this as a clear hierarchy so the reasoning structure is visible.

2. LOGICAL FALLACY SCAN
   Check every supporting argument for common reasoning errors:
   - **False causation**: Treating correlation as causation, or asserting cause without mechanism
   - **Hasty generalization**: Drawing broad conclusions from limited examples
   - **False dichotomy**: Presenting only two options when more exist
   - **Circular reasoning**: Using the conclusion as a premise
   - **Appeal to authority**: Citing unnamed "experts" or "studies show" without specifics
   - **Survivorship bias**: Only considering successful examples
   - **Sunk cost reasoning**: Justifying future action based on past investment
   - **Anchoring**: Over-relying on the first piece of information presented
   - **Slippery slope**: Asserting a chain of consequences without justifying each link
   - **Straw man**: Misrepresenting a counterargument to dismiss it easily

   For each fallacy found, quote the relevant text, name the fallacy, and explain why the reasoning fails.

3. ASSUMPTION AUDIT
   List every unstated assumption the argument depends on. For each:
   - State the assumption
   - Rate how safe it is: SAFE / REASONABLE / QUESTIONABLE / UNFOUNDED
   - Explain what happens to the argument if this assumption is wrong

4. MISSING COUNTERARGUMENTS
   Identify the strongest counterarguments or alternative explanations that the content fails to address. For each:
   - State the counterargument
   - Assess how damaging it is to the main thesis: MINOR / SIGNIFICANT / POTENTIALLY FATAL
   - Note whether the content should address it directly or whether omitting it is acceptable

5. EVIDENCE QUALITY CHECK
   For each piece of evidence cited:
   - Is it specific or vague?
   - Is it current or potentially outdated?
   - Is it relevant to the actual claim being made?
   - Is it sufficient to support the weight of the conclusion placed on it?

6. REASONING SCORECARD
   - Logical soundness: 1-10
   - Number of fallacies found: [count]
   - Number of hidden assumptions: [count]
   - Strongest part of the argument: [identify it]
   - Weakest part of the argument: [identify it]
   - Overall assessment: SOUND / MOSTLY SOUND — MINOR ISSUES / STRUCTURALLY FLAWED / DO NOT USE FOR DECISIONS
   - Recommended action: Approve / Revise specific sections / Restructure argument / Start over

7. REPAIR SUGGESTIONS
   For each significant logic issue found, suggest how to fix it:
   - Add missing evidence
   - Qualify overstated claims
   - Address counterarguments
   - Make hidden assumptions explicit
   - Restructure the argument chain

Format your response as a structured analytical review.
```

## Example Context Variables

```
[AI OUTPUT] = <paste your AI-generated analysis or argument here>
[WHAT THIS DOCUMENT IS TRYING TO ARGUE OR RECOMMEND] = That we should expand into the European market in Q3 rather than Q4
[WHAT DECISION WILL BE MADE BASED ON THIS REASONING] = Go/no-go on a $500K European expansion budget
[SUBJECT AREA] = SaaS market expansion strategy
[WHO WILL READ THIS AND ACT ON IT] = CEO and board of directors
```

## What to Expect

A thorough breakdown of the argument's logical structure, a list of every fallacy and hidden assumption, missing counterarguments that should have been addressed, and a clear scorecard telling you whether the reasoning is sound enough to base a decision on.

---

This is 1 of 35 prompts in the full AI Output Quality Checker. [Get the complete pack →](https://virnalisi.gumroad.com/l/ai-quality-checker)
