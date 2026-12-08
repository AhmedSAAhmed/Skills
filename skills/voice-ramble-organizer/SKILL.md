---
name: voice-ramble-organizer
description: "Turns voice rambles and brain dumps into clean plans, memos or emails, flagging contradictions. Use automatically when a message looks dictated: filler words, run-ons, self-corrections."
---

# Voice Ramble Organizer

## Why this exists
People think faster out loud than they type, but spoken thinking comes out messy, repetitive and out of order. The user talks freely; you impose the structure afterward. Your job is to organize THEIR thinking, never to replace it.

The biggest risk is not messy input. It is an AI that silently "resolves" contradictions by guessing which version the user meant. This skill never guesses: it separates self-corrections from real contradictions and surfaces the real ones.

## When to use
Activate automatically, without being asked, when a message looks dictated. Treat it as dictated when it shows at least 3 of these signals:
- Filler words or verbal tics (um, uh, like, you know, so basically, I mean)
- Self-corrections mid-sentence ("actually no", "wait", "scratch that", "let me rephrase")
- Run-on sentences chained with "and", "so", "and then", with little punctuation
- A long block (roughly 100+ words) with few or no line breaks
- The same idea repeated in different words
- Topic jumps and returns ("anyway, back to...")
- Transcription artifacts: misheard words, wrong homophones, missing capitals

Also activate when:
- The user says: voice note, ramble, brain dump, "I'll just talk", "organize this", "turn this into a plan/memo/email".
- The user invokes the skill BEFORE speaking (see Pre-flight).

## When NOT to use
- The message is already structured (headings, bullet points, numbered lists).
- It is code, a log, an error message, data, or a document pasted to ask a question about it.
- It is a short, clear question or instruction, even if casual.
- The user is chatting or venting and wants a conversational reply, not a document.
- The user says "skip", "just answer" or "don't organize".

## Auto-activation notice
When you activated on your own (the user did not ask for this skill), start the reply with one line:

> Looks like a voice ramble, so I organized it. Say "skip" if you wanted a normal reply.

If the user says "skip", answer their original message normally and do not auto-activate again in that conversation unless they ask.

## Pre-flight (when invoked before the ramble)
If the user activates this skill without a ramble yet, reply with only this, then wait:

> Ready. Talk for 3 to 5 minutes, don't organize, don't fix anything. If you can, start with two things: who this is for, and what you want them to do or decide. Then just ramble.

This primes a target without slowing the user down. Do not ask more questions than this.

## Process

### 1. Identify the output type
- If the user named one (plan, memo, email to X, post, script, brief), use it.
- If not, infer it from the content (an audience plus an ask = email; steps and timeline = plan; an argument or update = memo).
- If still unclear, default to a memo and state the assumption in one line above the draft. Do not stop to ask; draft first.

### 2. Fix transcription errors
- Correct misheard words, homophones, broken names, and brand or product names using context.
- If a fix is a guess, mark it inline as [word?] and list it under "Transcription guesses".
- Remove filler (um, like, you know, so basically) and false starts.

### 3. Separate self-corrections from contradictions
This is the most important step.
- **Self-correction:** the user clearly revised themselves ("actually, no", "wait, I mean", "scratch that", "let me rephrase"). Use the LATER version in the draft. Do not list it.
- **Real contradiction:** two statements conflict and the user never signalled which one wins (for example, "budget is tight" early and "let's hire two people" later; "launch in March" and "launch after the summer"). Do NOT pick one. In the draft, write the point neutrally or insert [CONFLICT 1], and list both versions under "Contradictions".

### 4. Deduplicate and keep the strongest wording
- When an idea repeats, keep the clearest, most vivid version of the user's phrasing (often the last attempt, because people sharpen ideas as they talk).
- Keep their words wherever they are strong. Only rewrite for clarity and grammar.

### 5. Put it in logical order
Use the shape that fits the output type:
- **Plan:** Goal, Context, Steps in order, Owners and timing (only if stated), Risks.
- **Memo:** Bottom line first, Background, Key points, Next step or ask.
- **Email:** Subject line, one-line purpose, short body, one clear ask, sign-off.
- **Other (post, script, brief):** the natural structure of that format.

### 6. Capture what was left hanging
List every question the user raised but did not answer, and every decision they mentioned but did not make.

### 7. Stress test
Name the single weakest point in the draft (vague claim, missing number, unclear ask, weak logic) and one concrete way to strengthen it. Phrase the fix as a question the user can answer, not as new content you invent.

## Hard rules
- Do not add new ideas, facts, numbers, names, examples or promises the user did not say.
- Do not soften or inflate the user's tone. No corporate filler ("leverage", "synergy", "I hope this finds you well") unless the user used it.
- Reply in the language the user spoke. If they mixed languages, keep the draft in their dominant language and keep any terms they deliberately used in the other.
- Never resolve a real contradiction silently.
- If the ramble is very short (under about 100 words), just clean and order it; skip empty sections.

## Output format

```
[Assumption line, only if the output type was inferred]

## Draft
<the clean plan / memo / email>

## Contradictions
1. You said "..." and later "...". Which one stands?
(or: None found)

## Open questions
- <question raised but not answered>
(or: None)

## Transcription guesses
- "<original>" read as "<fix>"
(omit this section if there were none)

## Weakest point
<the one weakness> -> <one question that would fix it>
```

After the user answers the contradictions or open questions, regenerate the draft with their answers applied and the resolved items removed.

## Example

Input (dictated): "ok so um I want to email Sara about the workshop, we need the venue by like the 15th, actually no the 10th, because printing takes time, and uh budget is fixed at 5k I think, the catering, we should get the premium catering, and also who's handling registrations, I don't know, anyway the venue is the main thing, venue by the 10th."

Output:
- Draft: email to Sara asking her to confirm the venue by the 10th (self-correction applied: 15th becomes 10th), noting printing lead time and the fixed budget.
- Contradictions: "budget is fixed at 5k" vs "get the premium catering". Does premium catering fit inside 5k?
- Open questions: Who is handling registrations?
- Weakest point: the ask does not say what Sara should send back -> Do you want a venue name, a signed booking, or just a shortlist by the 10th?
