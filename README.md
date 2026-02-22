# 🎙️ OpenClaw Podcast Skill

**Turn your AI agent's daily work into personalized podcast briefings.**

Your OpenClaw agent already knows what you did today — your memory files, project status, decisions, and blockers. This skill turns that context into a professional podcast episode via [Superlore.ai](https://superlore.ai). Zero manual input required.

**Includes 4 free hours of podcast generation with your API key.**

## Quick Start

1. **Get an API key** at [superlore.ai](https://superlore.ai) → Account → API Keys
2. **Set the environment variable:**
   ```bash
   export SUPERLORE_API_KEY=your-api-key-here
   ```
3. **Generate your first episode:**
   ```bash
   node scripts/generate-episode.js
   ```

Your episode will be ready in ~2 minutes. That's it.

## 8 Briefing Styles

| Style | What it does |
|-------|-------------|
| **The Briefing** | Documentary narrator — accomplishments, metrics, blockers |
| **Opportunities & Tactics** | Growth opportunities and tactical moves |
| **10X Thinking** | Moonshot perspective, challenge assumptions |
| **The Advisor** | Honest mentor feedback and pattern recognition |
| **Focus & Priorities** | Ruthless prioritization — the ONE thing |
| **Growth & Scale** | Revenue, users, funnels, conversion |
| **Week in Review** | Weekly summary with trends (best Friday/Sunday) |
| **The Futurist** | 3/6/12-month trajectory and vision |

Plus: create your own custom styles with JSON files.

## Privacy

- All workspace data is sanitized before sending (secrets, keys, emails, IPs stripped)
- Episodes are always created with `visibility: private`
- Run `--dry-run` to see exactly what gets sent — nothing hidden

## Scheduling

```bash
node scripts/setup-crons.js
```

Interactive wizard to set up daily automated briefings at your preferred times.

## Install as OpenClaw Skill

Copy this repo to your OpenClaw skills directory:

```bash
git clone https://github.com/superlore-ai/openclaw-podcast.git ~/.openclaw/skills/openclaw-podcast
```

Or download from [ClawhHub](https://clawhub.com).

## Documentation

- **[SKILL.md](SKILL.md)** — Full setup guide and usage docs
- **[references/api.md](references/api.md)** — Superlore API reference
- **[references/styles.md](references/styles.md)** — Detailed style definitions

## License

MIT

---

**Made with ❤️ for the [OpenClaw](https://openclaw.ai) community. Powered by [Superlore.ai](https://superlore.ai).**
