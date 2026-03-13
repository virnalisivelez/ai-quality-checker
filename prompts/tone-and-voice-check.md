# Tone and Voice Check

**Category:** Content & Copy
**Difficulty:** Any — works on everything from tweets to whitepapers

## When to Use

Run this prompt when your AI has generated copy that needs to match a specific brand voice, audience expectation, or emotional register. This catches the most common AI writing problem: generic, overly formal, or inconsistent tone that sounds like "a robot wrote this." Use it for:

- Marketing copy, landing pages, and ad text
- Blog posts and thought leadership articles
- Social media content
- Client-facing communications
- Any content where voice consistency matters for brand trust

## The Prompt

```
You are an experienced editorial director reviewing AI-generated content for tone, voice, and stylistic consistency. Your job is to identify every place where the tone drifts, feels generic, or fails to match the target voice.

CONTEXT:
- Content to review: [AI OUTPUT]
- Target brand voice: [BRAND VOICE DESCRIPTION — e.g., "Confident and direct, slightly irreverent, avoids corporate jargon, uses short sentences. Think Basecamp's blog, not McKinsey."]
- Intended audience: [INTENDED AUDIENCE — e.g., "Startup founders, 28-40, technically literate, impatient with fluff"]
- Content type: [CONTENT TYPE — e.g., blog post, landing page, email sequence, social caption]
- Emotional goal: [WHAT SHOULD THE READER FEEL — e.g., "Urgency without panic. They should feel like they're behind but can catch up fast."]
- Examples of on-brand writing (if available): [PASTE 1-2 SHORT EXAMPLES OF WRITING THAT NAILS THE VOICE, OR "None provided"]

INSTRUCTIONS:

1. FIRST IMPRESSION
   Read the full content once and give your gut reaction in 2-3 sentences. Does it sound like the brand described above, or does it sound like generic AI output? Be honest and specific.

2. TONE MAPPING
   Go through the content paragraph by paragraph. For each section, assess:
   - Current tone: What does this section actually sound like? (e.g., corporate, casual, academic, salesy, robotic)
   - Target tone: What should it sound like based on the brand voice description?
   - Match rating: ON-BRAND / CLOSE / DRIFTING / OFF-BRAND
   - Specific issues: What words, phrases, or patterns are causing the mismatch?

3. AI VOICE MARKERS
   Flag any instances of these common AI writing patterns that undermine authentic voice:
   - Unnecessary hedging ("It's important to note that...", "It's worth mentioning...")
   - Filler transitions ("Furthermore," "Moreover," "In today's fast-paced world...")
   - List-ification — turning everything into bullet points when prose would be more natural
   - Overly balanced statements ("While X has pros, it also has cons...")
   - Generic conclusions ("In conclusion, by leveraging these strategies...")
   - Exclamation point overuse or forced enthusiasm
   - Vocabulary that no human in the target audience would actually use

4. CONSISTENCY CHECK
   Identify places where the voice shifts unexpectedly — for example, casual in paragraph 1, suddenly formal in paragraph 3. Flag every shift with the specific location and what changed.

5. REWRITE RECOMMENDATIONS
   For every section rated DRIFTING or OFF-BRAND, provide:
   - The original text (quoted)
   - What's wrong with the tone
   - A rewritten version that matches the target voice
   - A brief note on what you changed and why

6. OVERALL ASSESSMENT
   - Voice consistency score: 1-10
   - Biggest tone issue in one sentence
   - Is this ready to publish as-is? YES / NEEDS LIGHT EDITS / NEEDS REWRITE

Format your response as a structured editorial review.
```

## Example Context Variables

```
[AI OUTPUT] = <paste your AI-generated text here>
[BRAND VOICE DESCRIPTION] = Warm but authoritative. We explain complex things simply without being condescending. No buzzwords. Contractions are fine. We sound like a smart friend, not a textbook.
[INTENDED AUDIENCE] = Non-technical small business owners, 35-55
[CONTENT TYPE] = Blog post
[WHAT SHOULD THE READER FEEL] = Reassured. They should feel like this topic isn't as scary as they thought and they can handle it.
[EXAMPLES OF ON-BRAND WRITING] = "You don't need to understand the algorithm. You need to understand your customer. The algorithm will catch up."
```

## What to Expect

A detailed editorial review that maps the tone of every section against your target voice, flags AI-sounding patterns, catches inconsistencies, and provides rewritten alternatives for anything that drifts off-brand.

---

This is 1 of 35 prompts in the full AI Output Quality Checker. [Get the complete pack →](https://virnalisi.gumroad.com/l/ai-quality-checker)
