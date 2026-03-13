![AI Quality Checker](../../covers/github-banner-github-ai-quality-checker.png)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![COCÓ](https://img.shields.io/badge/by-COC%C3%93-ff6b35?style=flat&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxMDAgMTAwIj48Y2lyY2xlIGN4PSI1MCIgY3k9IjUwIiByPSI0NSIgZmlsbD0iI2ZmNmIzNSIvPjwvc3ZnPg==)](https://virnalisi.gumroad.com/l/ai-quality-checker)
[![Prompts](https://img.shields.io/badge/free%20prompts-5%20of%2035-blue)]()

# AI Output Quality Checker — Free Starter Kit

**Stop shipping hallucinations. Review AI output before it goes live.**

---

## The Problem

AI generates confident-sounding text that is often wrong. It doesn't hedge. It doesn't flag uncertainty. It presents fabricated citations, flawed logic, and invented statistics with the same polished tone it uses for accurate information.

This matters now more than ever:

- **30% of new code at Amazon and Google is AI-generated** (internal reports, 2025)
- AI-written marketing copy, business proposals, and emails are going out daily with zero quality review
- LLMs hallucinate at rates between 3% and 27% depending on the task and model
- A single uncaught error in a client deliverable, a contract, or production code can cost thousands

**The gap isn't generation. It's review.** Most teams have no systematic process for checking AI output before it ships.

---

## What's in This Free Starter Kit

This repo contains **5 ready-to-use review prompts** from the full 35-prompt AI Output Quality Checker. Each prompt is a structured review template with context variables you fill in — paste your AI-generated content, run the prompt, and get a detailed quality report.

| # | Prompt | Category |
|---|--------|----------|
| 1 | [Factual Accuracy Audit](prompts/factual-accuracy-audit.md) | Research & Analysis |
| 2 | [Tone and Voice Check](prompts/tone-and-voice-check.md) | Content & Copy |
| 3 | [Logic and Reasoning Review](prompts/logic-and-reasoning-review.md) | Research & Analysis |
| 4 | [Code Security Scan](prompts/code-security-scan.md) | Code Review |
| 5 | [Email Professionalism Check](prompts/email-professionalism-check.md) | Email & Communication |

---

## All 6 Categories (Full Version)

The complete AI Output Quality Checker covers every type of AI output you need to review:

| Category | Description | Prompts |
|----------|-------------|---------|
| **Content & Copy** | Marketing copy, blog posts, social media, ad text | 7 prompts |
| **Code Review** | Security, performance, readability, dependency risks | 6 prompts |
| **Business Docs** | Proposals, SOWs, contracts, reports, slide decks | 6 prompts |
| **Research & Analysis** | Fact-checking, source verification, reasoning, data claims | 6 prompts |
| **Email & Communication** | Professional tone, clarity, intent alignment, follow-ups | 5 prompts |
| **Meta-Review** | Review-of-reviews, consistency checks, pre-publish gate | 5 prompts |

---

## How to Use

### 1. Pick a prompt

Choose the review prompt that matches what you need to check. Each file tells you when to use it.

### 2. Fill in the context variables

Every prompt has `[BRACKET VARIABLES]` — replace them with your specific content and context.

### 3. Run it

Paste the completed prompt into any capable LLM (Claude, GPT-4, Gemini, etc.) along with the AI-generated content you want reviewed.

### Example

Using the **Factual Accuracy Audit** prompt:

```
[AI OUTPUT] = A blog post your AI wrote about GDPR compliance
[DOMAIN] = EU data privacy law
[INTENDED AUDIENCE] = Small business owners in the US
[CRITICALITY LEVEL] = High — this will be published on our company blog
```

The review prompt will return a structured report flagging unsupported claims, outdated references, misleading generalizations, and confidence ratings for each factual assertion.

---

## Get the Full Version

The complete **AI Output Quality Checker** includes:

- [x] All **35 review prompts** across 6 categories
- [x] Every category fully covered (not just samples)
- [x] **Pre-publish quality gate system** — a final meta-review workflow that runs before anything goes live
- [x] **Scoring rubric** for each review type (pass / flag / fail thresholds)
- [x] **Chaining guide** — how to run multiple review prompts in sequence for high-stakes output
- [x] Priority prompt updates as models evolve

**[$12.99 on Gumroad →](https://virnalisi.gumroad.com/l/ai-quality-checker)**

---

## Try It Free

Run a quality check right now without downloading anything.

**[Try the free demo on Hugging Face Spaces →](https://huggingface.co/spaces/virnalisi/ai-quality-checker)**

---

## About

**By [COCÓ](https://virnalisi.gumroad.com/) — Smart Tools & Products | Good Stories LLC**

COCÓ builds practical AI tools for professionals who use AI daily and need their output to be reliable. We focus on the gap between generating AI content and shipping it with confidence.

---

## License

This free starter kit is released under the [MIT License](LICENSE).

Copyright 2026 Good Stories LLC. See [LICENSE](LICENSE) for details.

The free prompts in this repository may be used, modified, and shared freely. The full 35-prompt pack is a separate commercial product available on [Gumroad](https://virnalisi.gumroad.com/l/ai-quality-checker).
