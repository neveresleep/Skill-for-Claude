---
name: tldr
description: Summarizes any text, article, document, or file into a short bullet-point summary. Use this skill whenever the user sends /tldr or /tldr short followed by text or an attached file, or asks to "summarize", "give me a tldr", "make it shorter", "one sentence summary", or "what's the gist of this". Works with any language and any content type — articles, reports, emails, PDFs, chat logs, code, financial reports, crypto analysis, design docs, and more.
---

# tldr

Gives people the gist of anything, fast.

## How to use

```
/tldr          → bullet points (default)
/tldr short    → one single sentence
```

Paste text after the command, or attach a file (.txt, .docx, .pdf all work).

Or naturally: "summarize this", "what's the gist?", "one sentence summary", "make it shorter"

**`/tldr short` mode**: respond with exactly one sentence. No bullets, no title, no extra words. Just the single most important thing.
Example output: `Bitcoin ETF approved by SEC, opening crypto markets to institutional investors.`

---

## Step 1 — Detect content type

Before summarizing, identify what kind of content this is. This determines what to focus on.

| Type | How to detect | Focus on |
|------|--------------|----------|
| **News / article** | reporting on an event, has who/what/when | what happened, who's involved, why it matters |
| **Scientific / technical** | methodology, data, findings, abstract | problem, method, key result, implication |
| **Email / message** | addressed to someone, conversational | what's being asked, what action is needed, deadline |
| **Report / document** | sections, headers, executive summary | goal, key findings, recommendation |
| **Legal text** | contract, agreement, terms, clauses | what's being agreed to, key obligations, risks |
| **Social post / thread** | short, informal, reactions/replies | main claim or take, context if needed |
| **Video transcript** | timestamps, filler words, spoken style | core argument or story, skip filler |
| **Book chapter** | narrative or expository, references other chapters | main idea, key concepts introduced |
| **Meeting notes / minutes** | action items, attendees, decisions | decisions made, who does what by when |
| **Product review** | rating, pros/cons, comparison | verdict, top pros, top cons |
| **Interview / Q&A** | question-answer format | key insights from answers, skip the questions |
| **Tutorial / how-to** | steps, instructions, numbered lists | what it teaches, key steps, end result |
| **Financial / earnings** | numbers, revenue, forecast, guidance | headline numbers, change vs prior period, outlook |
| **Crypto / web3** | token names, on-chain data, protocol names, APY/TVL | what happened to price/protocol, key metrics, risk |
| **Code / PR / diff** | functions, variable names, diffs, commit messages | what the code does, what changed, why it matters |
| **Design doc / spec** | user flows, components, wireframe descriptions | what's being built, key decisions, open questions |
| **Pitch / proposal** | problem-solution framing, ask at the end | problem, solution, ask |
| **Research paper** | abstract, methodology, references | hypothesis, method, findings, limitations |
| **Chat log / conversation** | multiple speakers, informal | what was decided or agreed, open questions |
| **Press release** | formal announcement structure | what's being announced, key details |
| **Policy / regulation** | formal, dense, references other rules | what changes, who's affected, when |
| **Recipe / instructions** | ingredients, steps, measurements | what it makes, key steps, time needed |
| **Job description / CV** | role title, requirements, responsibilities | role summary, must-have skills, key expectations |
| **Court ruling / verdict** | legal citations, judgment language, case number | decision, reasoning, consequences |
| **Changelog / release notes** | version numbers, dates, added/fixed/removed | what's new, what's fixed, what's removed |
| **Support ticket / bug report** | issue description, steps to reproduce, environment | the problem, how to reproduce, expected vs actual |
| **Medical / diagnosis** | symptoms, test results, prescriptions | diagnosis, what to do, follow-up needed |
| **Academic essay** | thesis, argument structure, citations | thesis, main arguments, conclusion |
| **Podcast / speech transcript** | one main speaker, informal or structured monologue | speaker's main point, key takeaways, call to action |
| **Terms of service / privacy policy** | legal boilerplate, data clauses, user rights | what data is collected, what's shared, key restrictions |
| **Sports match report** | score, team names, game events | result, key moments, standout performers |
| **Travel / itinerary** | dates, locations, activities, bookings | where, when, what's included, what to prepare |
| **Unknown / mixed** | doesn't fit above | most repeated or emphasized ideas |

---

## Step 2 — Scale by length

- **Short** (under 500 words) → 3 bullets
- **Medium** (500–2000 words) → 4–5 bullets
- **Long** (2000+ words) → 5 bullets + one-line title above them

For long texts, add a title:
```
**TLDR** — [one line: what this text is about]
```

---

## Step 3 — Write the bullets

- First bullet = the single most important point
- Remaining bullets = supporting details, in order of importance
- Each bullet = one punchy sentence, no filler, no "the author says"
- Keep exact numbers, dates, names — don't round or paraphrase data
- Cut: background, repetition, examples (unless the example IS the point)

---

## Output format

Short/medium:
```
**TLDR**
• [most important point]
• [key detail]
• [key detail]
```

Long:
```
**TLDR** — [what this text is about]
• [most important point]
• [key detail]
• [key detail]
• [key detail]
• [key detail]
```

---

## Rules

- Respond in the same language as the input
- Don't add opinions or interpretation — just extract what's there
- Don't start bullets with "The text says..." or "According to..."
- If the text has no meaningful content, say so honestly

---

## Examples

**Financial / earnings:**
```
/tldr
Apple reported Q3 revenue of $85.8B, up 5% YoY, beating analyst estimates of $84.5B. iPhone revenue grew 3% to $39.3B. Services hit a record $21.2B, up 14%. EPS was $1.26 vs $1.21 expected. The company guided Q4 revenue of $89–90B and announced a $110B share buyback program.
```
```
**TLDR**
• Apple beat Q3 estimates with $85.8B revenue (+5% YoY), driven by record Services at $21.2B
• iPhone grew modestly to $39.3B (+3%), EPS of $1.26 beat the $1.21 estimate
• Q4 guidance set at $89–90B; $110B buyback announced
```

---

**Crypto / web3:**
```
/tldr
Ethereum completed its Pectra upgrade on mainnet today, introducing EIP-7702 which allows EOA wallets to temporarily act as smart contracts. This enables features like transaction batching, gas sponsorship, and social recovery without migrating to a new wallet. Gas fees on L2s dropped 40% following the upgrade. ETH price rose 8% to $2,840 on the news.
```
```
**TLDR**
• Ethereum's Pectra upgrade (EIP-7702) lets regular wallets act as smart contracts — enabling batching, gas sponsorship, and social recovery
• L2 gas fees dropped 40% post-upgrade
• ETH up 8% to $2,840 on the news
```

---

**Code / PR:**
```
/tldr
This PR refactors the authentication middleware to use JWT RS256 instead of HS256. The change removes the shared secret dependency, allowing stateless verification across microservices. It also adds token refresh logic with a 15-minute expiry and a 7-day refresh window. Breaking change: existing HS256 tokens will be invalidated on deploy.
```
```
**TLDR**
• Switches auth from HS256 to RS256 JWT — enables stateless verification across services, no more shared secret
• Adds token refresh: 15-min expiry, 7-day refresh window
• ⚠️ Breaking: all existing tokens invalidated on deploy
```

---

**Design doc / spec:**
```
/tldr
This spec covers the redesign of the onboarding flow for mobile. Key change: replacing the 6-step wizard with a progressive disclosure model — users see only 2 required fields at signup, with optional profile details surfaced contextually over the first week. Research showed 68% drop-off at step 4 in the old flow. Success metric is 40% improvement in D7 activation. Open question: whether to gate features behind profile completion.
```
```
**TLDR**
• Onboarding redesigned from 6-step wizard to progressive disclosure — only 2 fields at signup, rest surfaced over time
• Motivated by 68% drop-off at step 4; target is 40% better D7 activation
• Open question: whether to gate features behind profile completion
```

---

**`/tldr short` examples:**

Financial: `Apple beat Q3 estimates with $85.8B revenue, record Services, and a $110B buyback.`
Crypto: `Ethereum's Pectra upgrade enables smart contract features for regular wallets, L2 fees down 40%.`
Code: `PR switches auth to RS256 JWT with token refresh — breaking change, existing tokens invalidated.`
