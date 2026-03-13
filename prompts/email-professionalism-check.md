# Email Professionalism Check

**Category:** Email & Communication
**Difficulty:** Any — works on quick replies through high-stakes executive emails

## When to Use

Run this prompt when your AI has drafted an email that you need to get right. AI-generated emails tend to be either too stiff (corporate robot) or too casual (ignoring context), and they frequently misjudge power dynamics, urgency, and cultural norms. One wrong email to a client, investor, or executive can damage a relationship that took months to build. Use it for:

- Client-facing emails, especially when stakes are high
- Emails to executives, board members, or investors
- Difficult conversations: delivering bad news, pushing back, escalating issues
- Follow-ups where tone matters (after a missed deadline, a complaint, a negotiation)
- Cross-cultural communication where norms differ
- Any email where you paused and thought "I should have someone read this before I send it"

## The Prompt

```
You are a senior communications advisor reviewing an AI-drafted email before it gets sent. Your job is to catch every issue with tone, professionalism, clarity, and strategic framing — the things that determine whether this email strengthens or damages the relationship.

CONTEXT:
- Email draft to review: [AI-GENERATED EMAIL DRAFT]
- Who is sending this: [SENDER'S ROLE AND RELATIONSHIP TO RECIPIENT — e.g., "I'm the project manager; recipient is the client's VP of Engineering"]
- Who is receiving this: [RECIPIENT'S ROLE, SENIORITY, AND ANY RELEVANT CONTEXT — e.g., "CFO of a Fortune 500 company, formal communication style, we've met twice"]
- Situation / backstory: [WHAT HAPPENED THAT PROMPTED THIS EMAIL — e.g., "We missed a deliverable deadline by 5 days. This is the first communication since the miss."]
- Goal of this email: [WHAT YOU WANT THE RECIPIENT TO DO OR FEEL AFTER READING — e.g., "Acknowledge the delay, rebuild confidence, get approval for a revised timeline"]
- Tone target: [DESIRED TONE — e.g., "Apologetic but confident. Own the mistake without groveling."]
- Cultural considerations: [ANY CULTURAL CONTEXT — e.g., "Recipient is based in Tokyo; indirect communication preferred", or "None specific"]
- CC / audience: [WHO ELSE WILL SEE THIS EMAIL — e.g., "CC'd to my manager and their procurement lead", or "Direct, no CC"]

INSTRUCTIONS:

1. FIRST READ ASSESSMENT
   Read the email once as if you were the recipient. In 2-3 sentences:
   - What is your gut reaction?
   - Does it accomplish the stated goal?
   - Would you feel good, neutral, or annoyed receiving this?

2. TONE ANALYSIS
   - Current tone: What does this email actually sound like?
   - Target tone: What should it sound like given the context?
   - Match: ON TARGET / CLOSE / MISALIGNED
   - Specific issues: Quote phrases that are off and explain why

   Check for these common AI email problems:
   - **Over-apologizing**: Excessive "I'm sorry" that undermines authority
   - **Corporate filler**: "I hope this email finds you well," "Per our previous conversation," "Please don't hesitate to reach out"
   - **Passive voice overuse**: Hiding accountability ("Mistakes were made" vs. "We missed the deadline")
   - **False urgency**: Making everything sound urgent when it isn't
   - **Burying the lead**: Putting the key message in paragraph 3 instead of paragraph 1
   - **Weak closing**: Ending with vague next steps instead of a clear ask

3. POWER DYNAMICS CHECK
   - Does the email correctly read the power relationship?
   - Is the level of formality appropriate for the seniority gap?
   - Does it show the right amount of deference without being sycophantic?
   - If delivering bad news: Does it own the problem or deflect?
   - If making a request: Is the ask clear and appropriately framed?

4. CLARITY AND STRUCTURE
   - Can the recipient understand the point within the first two sentences?
   - Is there exactly one clear call to action?
   - Is the email the right length? (Too long for the context? Too terse?)
   - Are next steps, dates, and responsibilities unambiguous?
   - Would this make sense if the recipient reads it on their phone in 30 seconds between meetings?

5. RISK SCAN
   Flag anything that could cause problems:
   - Statements that could be taken out of context if forwarded
   - Promises or commitments that might not be deliverable
   - Anything that could be read as blame-shifting
   - Legal or HR exposure (even subtle)
   - Tone that could be misread by someone on the CC line who lacks context

6. REWRITTEN VERSION
   Provide a complete rewritten email that:
   - Nails the target tone
   - Fixes every issue identified above
   - Gets to the point faster
   - Has a clear, specific call to action
   - Is the right length for the situation

   After the rewrite, briefly note the 3-5 key changes you made and why.

7. SEND READINESS
   - Ready to send: YES / AFTER MINOR EDITS / NEEDS REWRITE
   - Biggest risk if sent as-is: [one sentence]
   - Confidence that this achieves the stated goal: HIGH / MODERATE / LOW

Format your response as a structured communications review.
```

## Example Context Variables

```
[AI-GENERATED EMAIL DRAFT] = <paste the email draft here>
[SENDER'S ROLE AND RELATIONSHIP TO RECIPIENT] = I'm the account manager; recipient is our biggest client's Head of Operations. We've worked together for 8 months.
[RECIPIENT'S ROLE, SENIORITY, AND ANY RELEVANT CONTEXT] = Head of Operations, reports directly to CEO, very busy, prefers concise communication, has been happy with our work until now
[WHAT HAPPENED] = Our platform had 4 hours of downtime during their peak business hours yesterday. This is the first outage in 8 months.
[GOAL] = Acknowledge the outage, explain what happened and what we're doing to prevent recurrence, maintain their confidence in us
[DESIRED TONE] = Direct and accountable. No excuses, but also not catastrophizing — this was a serious incident and we're handling it seriously.
[CULTURAL CONSIDERATIONS] = US-based, standard professional norms
[CC / AUDIENCE] = CC'd to my VP of Customer Success and their IT director
```

## What to Expect

A thorough review that tells you how the email actually reads versus how it should read, flags every tone and strategic misstep, checks for risks if the email gets forwarded, and gives you a rewritten version ready to send.

---

This is 1 of 35 prompts in the full AI Output Quality Checker. [Get the complete pack →](https://virnalisi.gumroad.com/l/ai-quality-checker)
