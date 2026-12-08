# AI Skills: Free, Open Skills and Prompts for Claude, ChatGPT and Gemini

A growing collection of free, open-source **AI skills** that turn everyday work (voice notes, planning, writing, outreach) into repeatable, high-quality output. Every skill works with **Claude**, **ChatGPT**, **Gemini**, **Claude Code** and any AI assistant or agent that accepts a system prompt.

![Voice Ramble Organizer: messy voice note in, clean draft with flagged contradictions out. Works with Claude, ChatGPT and Gemini](skills/voice-ramble-organizer/assets/voice-ramble-organizer-demo.jpg)

Each skill ships in two formats:
- **`SKILL.md`**: the open skill format, for Claude, Claude Code and SKILL.md-compatible agents
- **`universal-prompt.md`**: the same instructions as a plain prompt, for any AI that does not support skills yet

---

## Skills

| Skill | What it does | Works with |
|---|---|---|
| [**Voice Ramble Organizer**](skills/voice-ramble-organizer) | Turns a messy voice note, dictation or brain dump into a clean plan, memo or email in your own words, and flags contradictions instead of guessing. Activates automatically on dictated text. | Claude, ChatGPT, Gemini, Claude Code |

*More skills coming. Star or watch the repo to get notified.*

---

## How to install any skill

### One command (Claude Code, Cursor, Antigravity, Gemini CLI, Codex and 40+ coding agents)
```bash
npx skills add AhmedSAAhmed/Skills
```
It detects which agents you have and asks where to install. To install one skill globally for Claude Code:
```bash
npx skills add AhmedSAAhmed/Skills --skill voice-ramble-organizer -g -a claude-code
```
Uses the open [skills CLI](https://github.com/vercel-labs/skills). Requires Node.js.


### Claude (claude.ai, desktop, mobile)
1. Go to [Releases](https://github.com/AhmedSAAhmed/Skills/releases) and download the zip for the skill you want (each skill has its own release tag, for example `voice-ramble-organizer-v1.0`).
2. In Claude, go to **Customize > Skills**, click **+**, then **Create skill > Upload a skill**.
3. Upload the zip and make sure the skill is toggled on.

### Claude Code
```bash
git clone https://github.com/AhmedSAAhmed/Skills.git
cp -r Skills/skills/<skill-name> ~/.claude/skills/
```

### ChatGPT
ChatGPT now supports skills directly (custom GPTs are being retired in favor of plugins and skills).
1. Download the skill's zip from [Releases](https://github.com/AhmedSAAhmed/Skills/releases).
2. In ChatGPT, open **Plugins** in the sidebar, go to the **Skills** tab, select **Create**, then **Upload from your computer**.

Skills availability depends on your ChatGPT plan. If you don't see the Skills tab, paste the skill's `universal-prompt.md` into a Project's instructions or at the start of a chat.

### Gemini
Gemini now supports skills directly (Gems have been replaced by skills).
1. Open the **Skills** page in the Gemini app or at gemini.google.com.
2. Select **Add**, then upload the skill, or choose **Create manually** and paste the contents of the skill's `universal-prompt.md`.

Skills availability depends on your Google account and plan.

### Any other AI
Paste the skill's `universal-prompt.md` as the system prompt, or at the start of a new chat.

---

## Repo structure

```
Skills/
├── skills/
│   └── <skill-name>/
│       ├── SKILL.md              # the skill
│       ├── universal-prompt.md   # plain prompt version
│       └── README.md             # docs and examples for that skill
├── README.md                     # this page
└── LICENSE
```

## Principles every skill follows
- **Keeps your voice.** Skills organize and sharpen your thinking. They don't replace it.
- **No invented facts.** Anything uncertain is flagged, not guessed.
- **Works everywhere.** No lock-in to one AI tool.
- **Tested before release.** Each skill is tested on real inputs before it ships.

## Contributing

Found a bug, a bad output or an idea for a new skill? [Open an issue](https://github.com/AhmedSAAhmed/Skills/issues). Pull requests that improve a skill are welcome. Please keep each skill's `SKILL.md` and `universal-prompt.md` in sync.

## License

MIT. Free for personal and commercial use. See [LICENSE](LICENSE).

Created by **Ahmed Salama**, founder of Wisee AI.
