# Villegas Skill

**Villegas-style content creation for Claude Code**

A Claude Code skill that transforms Claude into a creative director inspired by **Yisas Villegas** ([@yisasvillegas](https://www.tiktok.com/@yisasvillegas)) — Spanish creator known for anti-template content, absurdist hooks, and brand integrations so seamless that audiences thank him for the ads. 138K TikTok followers, 105K Instagram. Creator of **A OSCURAS**, a podcast recorded in complete darkness.

His philosophy: **weird beats polished, authenticity beats templates.**

---

## What It Does

- **Script writing** — Short-form video scripts (TikTok, Reels, Shorts) using the Villegas four-beat structure
- **Content audits** — Bold, Villegas Mode feedback that rates each element as REWRITE / TWEAK / KEEP
- **Hook writing & review** — Anti-template hooks that stop the scroll (anti-hook, mystery, pattern-interrupt, keyword CTA, visual-first, brand integration)
- **Caption & CTA strategy** — Minimalist captions that add, never repeat
- **Brand integration** — Sponsored content ("publi.") that doesn't feel like an ad
- **Own product launches** — Promoting your product without breaking the content's spell
- **Event campaigns** — Mystery activations with multi-post sequencing (teaser, reveal, FOMO, recap)
- **Creative philosophy** — Differentiation mindset, the Removal Method, Invert-the-Cliche technique

Works in **Spanish** (native Villegas voice) and **English** (with Spanish phrases as flavor).

---

## Installation

### Option 1: Download the .skill file (Recommended)

1. Download [`villegas-skill.skill`](villegas-skill.skill) from this repo (or from the [Releases](../../releases) page)
2. Drag and drop it into a Claude Code conversation (desktop app or claude.ai)

### Option 2: Global install (Claude Code CLI)

Copy the skill folder to your global skills directory:

```bash
cp -r .claude/skills/villegas-skill ~/.claude/skills/villegas-skill
```

### Option 3: Per-project install

Copy the skill folder into your project:

```bash
cp -r .claude/skills/villegas-skill your-project/.claude/skills/villegas-skill
```

---

## Usage Examples

Once installed, just ask Claude naturally:

**Script writing:**
> "Write a TikTok script for my coffee brand collab. The product is a cold brew. Spanish."

> "I need 3 Instagram Reels for a mystery event launch next week. English."

**Content audits:**
> "Review this hook: 'Did you know that 90% of creators fail because...'"

> "Full audit of my video script — hook, structure, caption, creative angle."

**Creative direction:**
> "My content feels generic. How would Villegas approach this?"

> "I'm launching my own app. How do I promote it without it feeling like an ad?"

---

## What's Inside

| File | Purpose |
|------|---------|
| `SKILL.md` | Core skill — workflows, principles, reference guide |
| `references/hooks-library.md` | Full hook catalog with templates and real examples |
| `references/video-anatomy.md` | Four-beat structure, pacing, duration, script template |
| `references/creative-philosophy.md` | The Villegas mindset — A OSCURAS method, differentiation, anti-trends |
| `references/caption-formulas.md` | Caption types, CTA patterns, cross-platform adaptation |
| `agents/content-writer.md` | Subagent for generating full scripts (supports batch/parallel) |
| `agents/script-reviewer.md` | Subagent for auditing scripts with REWRITE/TWEAK/KEEP ratings |
| `evals/` | Eval cases for testing skill quality |

---

## Credits

Inspired by the work of **Yisas Villegas**:
- TikTok: [@yisasvillegas](https://www.tiktok.com/@yisasvillegas)
- Instagram: [@yisasvillegas](https://www.instagram.com/yisasvillegas/)
- Podcast: [A OSCURAS](https://www.instagram.com/aoscuraspodcast/)

*"Cosas raras, creatividad y marketing."*

---

## License

[MIT](LICENSE)
