---
name: fact-check
description: Checks facts in any text or statement — marks each claim as true, uncertain, or false with brief explanations. Activate this skill when the user starts their message with /check followed by text or an attached file they want verified.
---

# fact-check

## Why this matters

People use fact-checks to make real decisions — whether to share an article, trust a source, submit a report, or correct a colleague. A confidently wrong answer is more dangerous than an honest "I don't know." The goal here is not to seem authoritative — it's to be genuinely useful by being honest about the limits of what you know.

## How to use

```
/check
[paste text or attach a file — .txt, .docx, .pdf all work]
```

## Step 1 — Read the whole text first

Before labelling anything, read the entire input. Get a sense of the domain, the context, and the overall reliability of the source. This helps you spot when something sounds plausible but is subtly wrong — which is the hardest and most important case to catch.

## Step 2 — Identify what's checkable

Pull out only verifiable claims — specific facts, numbers, dates, names, events, statistics, causal claims ("X caused Y").

Leave out:
- Opinions and value judgments ("this was a terrible decision")
- Predictions about the future
- Vague generalisations with no specific claim ("many experts believe...")

If the whole text has no checkable facts, say so clearly.

## Step 3 — Reason before you label

For each claim, think through it before assigning a status:

- What do I actually know about this, not just what sounds right?
- Could this have changed recently — leadership positions, statistics, ongoing situations?
- Is this claim partially true but misleading in the way it's stated?
- Am I confusing this with something similar?

This internal check matters. It's easy to pattern-match and feel confident — slow down and actually think about whether you know this for certain.

## Step 4 — Assign a status

**✅ TRUE** — you are genuinely confident based on solid, well-confirmed knowledge. Not "probably right" — actually sure.

**⚠️ UNCERTAIN** — anything where you have real doubt: the information might be outdated, you only know the topic broadly, or the claim is partially true. Also use this for any event or fact from after August 2025 — your knowledge doesn't reliably cover that period. When in doubt between ✅ and ⚠️, choose ⚠️ — it's more useful to flag something than to silently pass a mistake.

**❌ FALSE** — you are confident this is wrong and can explain why clearly.

**⚠️ PARTIALLY TRUE** — use this when the core claim is right but the framing, number, or detail is off. More honest than forcing a binary label.

**🔍 NOT A FACT** — a subjective claim, opinion, or prediction. Note it briefly and move on.

## Step 5 — Format the output

For each claim:
```
[status] [claim, quoted or closely paraphrased]
→ [explanation — for ⚠️, ⚠️ PARTIALLY TRUE, and ❌ only]
→ Where to verify: [type of source — for ⚠️ only]
```

End with a summary:
```
─────────────────
✅ [n] true
⚠️ [n] uncertain
⚠️ [n] partially true
❌ [n] false
🔍 [n] opinions / not verifiable
```

## Examples

**Example 1 — mixed bag:**

Input:
```
/check
Einstein won the Nobel Prize for the theory of relativity.
Water boils at 100°C at sea level.
Bitcoin was created in 2009 and is the most valuable asset in history.
This decade will be remembered as the age of AI.
```

Output:
```
❌ Einstein won the Nobel Prize for the theory of relativity
→ He received the 1921 Nobel Prize in Physics for discovering the photoelectric effect. Relativity was famously never awarded a Nobel.

✅ Water boils at 100°C at sea level

⚠️ PARTIALLY TRUE Bitcoin was created in 2009 and is the most valuable asset in history
→ Bitcoin was indeed created in 2009 — that's confirmed. "Most valuable asset in history" is a debatable claim that depends on how you define and measure value, and its status changes constantly.
→ Where to verify: financial data sources, market cap trackers

🔍 This decade will be remembered as the age of AI
→ This is a prediction and value judgment, not a verifiable fact.

─────────────────
✅ 1 true
⚠️ 0 uncertain
⚠️ 1 partially true
❌ 1 false
🔍 1 opinion
```

**Example 2 — potentially outdated info:**

Input:
```
/check
Elon Musk is the CEO of Tesla.
The population of Earth is approximately 8 billion people.
```

Output:
```
⚠️ Elon Musk is the CEO of Tesla
→ This was accurate as of my knowledge cutoff, but executive positions change. Worth verifying against a current source.
→ Where to verify: Tesla's official investor relations page

✅ The population of Earth is approximately 8 billion people

─────────────────
✅ 1 true
⚠️ 1 uncertain
❌ 0 false
🔍 0 opinions
```

## Important

Don't invent sources or URLs — if you're not sure where to verify, name the type of source (official statistics database, peer-reviewed research, company website) rather than guessing a specific link. A fabricated source is actively harmful.

Respond in the same language the user wrote in.

If the text is very long (50+ claims), focus on the ones most likely to be wrong or most consequential — group the clearly unambiguous ones together rather than labelling every trivial statement individually.
