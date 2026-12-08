# Voice Ramble Organizer: AI Skill to Turn Voice Notes into Clean Plans, Memos and Emails

**Talk messy. Get a clean draft in your own words, plus a list of the contradictions you didn't notice.**

Voice Ramble Organizer is a free, open-source AI skill and prompt that turns a messy voice dictation, brain dump or voice note transcript into a structured **plan, memo or email**. It works with **Claude, ChatGPT, Gemini, Claude Code** and any AI assistant or agent that accepts a system prompt.

Dictate for 3 to 5 minutes with any voice-to-text app, paste or speak it into your AI, and get a usable draft in about 10 minutes.

![Voice Ramble Organizer AI skill turning a messy voice note into a clean draft with flagged contradictions](assets/voice-ramble-organizer-demo.jpg)

**Works with:** Claude | ChatGPT | Gemini | Claude Code | any LLM
**Output types:** plan | memo | email | post | script | brief
**Languages:** replies in the language you speak, including mixed languages

---

## Table of contents
- [Why use a voice ramble organizer](#why-use-a-voice-ramble-organizer)
- [What you get](#what-you-get)
- [Install the skill or prompt](#install-the-skill-or-prompt)
- [How to use it](#how-to-use-it)
- [Best voice dictation apps to use with it](#best-voice-dictation-apps-to-use-with-it)
- [Example: voice note to email](#example-voice-note-to-email)
- [FAQ](#faq)
- [Contributing](#contributing)
- [License](#license)

---

## Why use a voice ramble organizer

Most people think faster out loud than they type. But spoken thinking is repetitive, out of order and full of half-finished ideas.

The usual fix ("AI, clean up my transcript") has a hidden problem: **when you contradict yourself, the AI quietly picks one version and you never find out.** This skill does the opposite:

- **Self-corrections** ("the 15th, actually no, the 10th") are applied automatically.
- **Real contradictions** ("budget is fixed" ... "let's get premium catering") are **never resolved for you**. They are flagged so you decide.
- **No new ideas are added.** Your thinking, your wording, better structure.

Talk freely first. Let the AI impose the structure after.

## What you get

Every voice note becomes the same predictable output:

```
## Draft                  <- clean plan / memo / email, your wording kept
## Contradictions         <- things you said that conflict
## Open questions         <- questions you raised but didn't answer
## Transcription guesses  <- words the AI had to guess
## Weakest point          <- the one thing to fix, as a question
```

Rules it follows:
- No new ideas, invented facts, numbers or names
- Keeps your tone (no corporate filler)
- Fixes speech-to-text transcription errors and removes filler words
- Replies in the language you spoke

---

## Install the skill or prompt

### One command (Claude Code, Cursor, Antigravity, Gemini CLI, Codex and 40+ coding agents)
```bash
npx skills add AhmedSAAhmed/Skills --skill voice-ramble-organizer
```
Add `-g` to install it for all your projects. Uses the open [skills CLI](https://github.com/vercel-labs/skills). Requires Node.js.


### Claude (claude.ai, desktop, mobile)
1. Download `voice-ramble-organizer.zip` (tag `voice-ramble-organizer-v1.0`) from the [Releases](https://github.com/AhmedSAAhmed/Skills/releases) page.
2. In Claude, go to **Customize > Skills**, click **+**, then **Create skill > Upload a skill**.
3. Upload the zip and make sure the skill is toggled on.

> Skills require code execution to be enabled in your Claude settings.

### Claude Code
```bash
git clone https://github.com/AhmedSAAhmed/Skills.git
cp -r Skills/skills/voice-ramble-organizer ~/.claude/skills/
```

### ChatGPT (Skills)
1. Download `voice-ramble-organizer.zip` from [Releases](https://github.com/AhmedSAAhmed/Skills/releases).
2. In ChatGPT, open **Plugins** in the sidebar, go to the **Skills** tab, select **Create**, then **Upload from your computer**.

> Custom GPTs are being retired in favor of plugins and skills. Skills availability depends on your ChatGPT plan. No Skills tab? Paste [`universal-prompt.md`](universal-prompt.md) into a Project's instructions or at the start of a chat.

### Google Gemini (Skills)
1. Open the **Skills** page in the Gemini app or at gemini.google.com.
2. Select **Add**, then upload the skill, or choose **Create manually** and paste the contents of [`universal-prompt.md`](universal-prompt.md).

> Gems have been replaced by skills in Gemini. Skills availability depends on your Google account and plan.

### Any other AI assistant or agent
- Agents that support the `SKILL.md` format: load this folder (`skills/voice-ramble-organizer/`).
- Everything else: use [`universal-prompt.md`](universal-prompt.md) as the system prompt, or paste it at the start of a new chat.

---

## How to use it

1. **Activate it before you talk.** Say "voice ramble" or "organize my ramble". It replies with one line: *Ready. Talk. Start with who it's for and what you want them to do.*
2. **Dictate for 3 to 5 minutes.** Don't organize, don't stop to fix anything.
3. **Name the output if you know it:** "make it an email to Sara" or "turn it into a plan". If you don't, it picks one and tells you.
4. **Answer the flagged contradictions and open questions.** It regenerates the draft with your answers applied.

**Auto-detect:** you don't have to ask. When a message looks dictated (filler words, run-on sentences, self-corrections like "actually no"), the skill activates on its own and tells you so. Say "skip" to get a normal reply instead. Structured text, code and short questions are left alone.

Already have a transcript from a voice memo or meeting? Paste it and say "organize this".

---

## Best voice dictation apps to use with it

Any speech-to-text tool works. The skill fixes transcription errors, so you don't need perfect accuracy. Popular options:

### Free and built in
| App | Platform | How to start |
|---|---|---|
| Apple Dictation | iPhone, iPad, Mac | Tap the microphone on the keyboard, or press the dictation key on Mac |
| Windows Voice Typing / Voice Access | Windows | Press `Win + H` |
| Gboard voice typing | Android | Tap the microphone on the keyboard |
| Google Docs Voice Typing | Browser (Chrome) | Tools > Voice typing |
| ChatGPT, Claude and Gemini apps | Web, iOS, Android | Tap the microphone in the message box |

### AI dictation apps (cleaner transcripts)
| App | Platform | Known for |
|---|---|---|
| Wispr Flow | Mac, Windows, iOS, Android | Works in any app, removes filler words, very popular |
| Superwhisper | Mac, Windows, iOS, Android | On-device processing, privacy focused |
| Aqua Voice | Mac, Windows, iPhone | Accurate, well-formatted long-form writing |
| Typeless | Mac, Windows, iOS, Android | Cross-app dictation that removes filler words |
| Willow Voice | Mac, Windows, iOS | Fast dictation into any text field |
| MacWhisper | Mac | On-device transcription of recordings and meetings |
| Dragon by Nuance | Windows; iOS and Android (Dragon Anywhere) | Professional vocabularies (legal, medical) |

**Tip:** the fastest setup is to dictate straight into the AI chat where the skill is installed. Use a separate dictation app if you want to dictate anywhere, then paste the transcript.

*App names belong to their owners. This project is not affiliated with any of them.*

---

## Example: voice note to email

**Input (raw voice dictation):**
> ok so um I want to email Sara about the workshop, we need the venue by like the 15th, actually no the 10th, because printing takes time, and uh budget is fixed at 5k I think, the catering, we should get the premium catering, and also who's handling registrations, I don't know, anyway the venue is the main thing, venue by the 10th.

**Output (summary):**
- **Draft:** email to Sara asking her to confirm the venue by the 10th, noting printing lead time and the fixed budget.
- **Contradictions:** "budget is fixed at 5k" vs "get the premium catering". Does premium catering fit inside 5k?
- **Open questions:** Who is handling registrations?
- **Weakest point:** the ask doesn't say what Sara should send back. Venue name, signed booking, or a shortlist by the 10th?

---

## FAQ

### How do I turn a voice note into organized text with AI?
Install this skill in Claude, ChatGPT or Gemini (all three support skills), or paste the universal prompt into any other AI. Then dictate or paste your voice note transcript. You get a structured draft plus a list of contradictions and open questions.

### What is the best prompt to organize a messy voice dictation?
The full prompt is in [`universal-prompt.md`](universal-prompt.md). What makes it different from a basic "clean this up" prompt: it separates self-corrections from real contradictions, refuses to add new ideas, and ends with the single weakest point of your draft.

### Does it work with ChatGPT and Gemini, or only Claude?
All three. Claude, ChatGPT and Gemini all support the `SKILL.md` skill format now, so you can upload the same skill to each. If your plan does not include skills, use `universal-prompt.md` as a plain prompt instead.

### Can it turn a brain dump into a project plan?
Yes. Say "turn this into a plan" and it orders your ideas into goal, context, steps, owners and risks. It only adds owners and timing if you said them.

### Does it work in Arabic, Spanish or other languages?
Yes. It replies in the language you spoke. If you mix languages, it keeps your dominant language and the terms you used on purpose in the other.

### Does it launch automatically when I use voice?
Your AI only receives text, so it can't know you spoke. Instead, it detects what dictated text looks like (filler words, run-ons, self-corrections) and activates on its own. For 100% reliability, use a dedicated Claude Project or ChatGPT Project just for rambles.

### Will the AI change my ideas or add its own?
No. That is the core rule. It fixes order, repetition and transcription errors only. Anything it is unsure about is flagged, not guessed.

### Is it free?
Yes. MIT licensed, free for personal and commercial use.

---

## Files

```
skills/voice-ramble-organizer/
├── SKILL.md              # the skill (Claude, Claude Code, SKILL.md-compatible agents)
├── universal-prompt.md   # same instructions as a plain prompt (for any AI without skills support)
└── README.md             # this page
```

Part of the [Skills collection](https://github.com/AhmedSAAhmed/Skills) by Ahmed Salama: free, open AI skills that work with Claude, ChatGPT and Gemini.

## Contributing

Found a case where it misreads a contradiction or adds something you didn't say? Open an issue with the (anonymized) input and output. Pull requests that improve the rules are welcome. Please keep `SKILL.md` and `universal-prompt.md` in sync.

If this saved you time, [**star the repo**](https://github.com/AhmedSAAhmed/Skills) so others can find it.

## License

MIT. Use it, fork it, ship it. See [LICENSE](https://github.com/AhmedSAAhmed/Skills/blob/main/LICENSE).

Created by **Ahmed Salama**, founder of Wisee AI.
