# screenreader-retrofit

**An AI-agent skill that retrofits existing websites and web apps for blind
screen-reader users** (NVDA, VoiceOver, TalkBack, JAWS) — semantics, live
commentary, focus management, gesture alternatives, and beyond-compliance
extras like sonification, commentary density and haptics.

> **🇳🇴 Kort på norsk:** Dette er en «skill» (arbeidsinstruks) for
> KI-kodeverktøy som gjør om eksisterende nettsider/apper slik at blinde kan
> bruke dem med skjermleser — hele flyten, ikke bare ARIA-pynt. Bygget på
> erfaringen fra å gjøre cablegoal.com tilgjengelig etter en offentlig
> utfordring fra en blind uu-ekspert. Gratis, MIT-lisens — gi den til
> utviklerne dine eller lim den inn i KI-verktøyet deres.

## What makes it different

This is not a WCAG checklist. It is a field playbook distilled from actually
retrofitting a real-time 3D sports simulator ([cablegoal.com](https://cablegoal.com))
until a blind accessibility expert confirmed it works — including the bugs only
a real NVDA user hits (label re-announcement spam, live regions that are
`display:none` on mobile, slider focus-mode confusion) and the features that
make an app *good* rather than merely compliant (audio ball tracking with
pitch = height, commentary density levels, a haptic vocabulary).

Thanks to **David Hole** for the public challenge that started this.

## Use it with Claude Code

```bash
git clone https://github.com/MOZARTINOS/screenreader-retrofit.git
# personal (all projects):
cp -r screenreader-retrofit ~/.claude/skills/screenreader-retrofit
# or per-project:
cp -r screenreader-retrofit your-project/.claude/skills/screenreader-retrofit
```

Then just ask: *"make this app work with screen readers"* — the skill activates
automatically, or invoke it explicitly with `/screenreader-retrofit`.

## Use it with Codex, Cursor, Copilot, or any other AI tool

The skill is plain Markdown — no runtime, no dependencies.

- **Codex CLI / Cursor / Windsurf**: drop `SKILL.md` into the repo and
  reference it from `AGENTS.md` (or the tool's rules file):
  `When making this app accessible, follow SKILL.md in screenreader-retrofit/.`
- **ChatGPT / Claude.ai / any chat**: paste `SKILL.md` into the conversation
  along with your code, and ask for a retrofit plan phase by phase.
- **Human developers**: it reads fine as a plain playbook. Start at Phase 0.

## What's inside

| Phase | What it delivers |
|---|---|
| 0 · Recon | Map the core loop, find the traps before writing code |
| 1 · Semantics | Sliders, DIY switches, dialogs, states, focus visibility |
| 2 · Live commentary | Hidden announcers; the app narrates itself, correctly |
| 3 · Focus management | Open/close/restore, Escape stack, modal traps |
| 4 · Gesture alternatives | −/+ steppers; never drag-only (APG/GOV.UK) |
| 5 · Beyond compliance | Sonification, commentary density, haptics |
| Testing | NVDA bug table, headless announcer-feed verification, human matrix |

## The bar it holds you to

A blind user completes the **entire core flow unassisted** — in every language
the app ships. And you never claim "fully accessible": you ship a modest
"tested with…" note and keep listening to feedback.

## License

MIT — see [LICENSE](LICENSE). Use it, fork it, translate it.

---

Made with ♥ by Alexeev Digital Lab
