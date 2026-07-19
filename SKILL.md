---
name: screenreader-retrofit
description: Retrofit an existing website or web app so blind users can complete every core flow with a screen reader (NVDA, VoiceOver, TalkBack, JAWS). Use when asked to make a site accessible, add screen-reader support, fix accessibility for blind users, implement universell utforming (uu/WCAG), or respond to "this doesn't work with VoiceOver" feedback.
---

# Screen-Reader Retrofit

Turn an existing, visually-driven web app into something a blind person can
actually USE — not just "add ARIA until the linter is quiet". Battle-tested on a
real-time 3D sports simulator (cablegoal.com) after a blind accessibility
expert publicly challenged it; every rule below was verified with NVDA and a
headless-browser announcer feed, and several came from bugs a real screen-reader
user hit.

## The bar (define "done" before touching code)

A blind user completes the **entire core loop unassisted**: discover controls →
adjust settings → trigger the main action → follow what happens in real time →
get the outcome → act on it (vote/share/retry). In every language the app ships.

"Fully accessible" is not a claim you get to make. Ship a modest note: "tested
with NVDA + Chrome/Firefox; VoiceOver feedback welcome; known limits: X".

## Phase 0 — Recon (read before you write)

1. **Map the core loop** as a numbered flow of user intents, not pages.
2. **Inventory interactive elements.** Real `<button>`/`<input>`? Good — you
   inherit keyboard and semantics. `<div>` acting as a switch/tab/slider? Each
   one needs role + tabindex + keyboard + state, or replacement.
3. **Find where dynamic text is written** (log lines, status bars, score
   readouts). Check its CSS across ALL breakpoints: an element that is
   `display:none` on mobile is **silent for screen readers there** — you cannot
   reuse it as a live region. Plan a dedicated hidden announcer instead.
4. **Note scope constraints.** Minified vendor bundles, giant single-line
   dictionaries, closure-wrapped app code (new JS may have to live INSIDE the
   closure to reach state). Identify what you must never touch.
5. **Check CSS coupling to heading tags** (`#panel h3 {...}`). If styles key on
   tag names, do NOT re-level headings — solve duplicate-h1 problems with
   `aria-hidden` on the decorative copy instead.
6. **Find every `outline:none`.** You will restore `:focus-visible` for each.

## Phase 1 — Semantics (make controls exist)

- **Sliders** (`input type=range`): `aria-label` (localized) +
  `aria-valuetext` that speaks meaning, not raw numbers — "30 metres per
  second", "2 degrees to the right", not "30" / "2". Verify sign→direction
  empirically before wording left/right.
- **DIY toggles** (`div.switch`): `role="switch"`, `tabIndex=0`,
  `aria-checked` synced to state, Enter/Space triggers click. Cheaper than
  rebuilding as `<button>` when app code binds to the div.
- **State on controls**: `aria-pressed` (toggled buttons, tabs, language
  pickers, preset chips), `aria-expanded` (collapsible panels — re-sync on
  resize if breakpoints auto-collapse).
- **Dialogs**: `role="dialog"` + `aria-labelledby` + `tabindex="-1"`; true
  modals also get `aria-modal="true"` and a focus trap (Phase 3).
- **Kill the noise**: `aria-hidden="true"` on the 3D canvas, decorative
  banners, confetti/FX layers, toasts that duplicate announced content.
- **Boot & failure**: loading status `role="status"`, error box
  `role="alert"` — a WebGL/context crash must be announced, not just painted.
- **Focus visibility**: `:focus-visible` outlines on buttons, switches, and
  especially range inputs (they very often ship `outline:none`).
- Icon-only buttons get localized `aria-label`s, refreshed on language switch.

## Phase 2 — Live commentary (the app narrates itself)

Create **two dedicated hidden live regions** appended to `<body>`:

```html
<div class="visually-hidden" aria-live="polite" aria-atomic="true"></div>
<div class="visually-hidden" aria-live="assertive" aria-atomic="true"></div>
```

```css
.visually-hidden{position:absolute!important;width:1px;height:1px;margin:-1px;
padding:0;border:0;clip:rect(0 0 0 0);clip-path:inset(50%);overflow:hidden;
white-space:nowrap}
```

Rules that keep it usable instead of chatty:

- **Announce events, not renders.** Hook the moments state changes (goal
  scored, contact detected, out of play), never the functions that re-paint.
  Then a language switch re-renders silently and the NEXT event speaks the new
  language — flipping language must announce nothing by itself.
- **Assertive = decisive facts only** (the contact, the goal, the failure).
  Play-by-play goes polite. Interrupting narration for the money moment is
  correct; interrupting it for filler is hostile.
- **Write-clear-then-set** (clear textContent, set the message ~80 ms later) so
  identical consecutive messages re-announce; **dedupe** identical messages
  within ~3 s so loops don't spam.
- **Compose full sentences**: title + explanation joined with punctuation
  guards (avoid "GOAL!." artifacts).
- **Never announce continuous values** (per-frame telemetry, mouse-drag
  previews). Announce on discrete commits only.
- Offer a **"Replay commentary" button** (visually hidden is fine) that
  re-announces the last outcome + score — live regions are ephemeral; a missed
  announcement otherwise means restarting the whole flow.

## Phase 3 — Focus management

- **Open panel → move focus into it** (store the invoker on the panel);
  **close → restore focus to the invoker** if it still exists AND is visible —
  check `getClientRects().length`, not `offsetParent` (fails for
  `position:fixed`). Fall back to the primary action button.
- **Intro/splash dismissed → focus the primary CTA.**
- **Escape closes the top-most layer only.** One capture-phase keydown with an
  explicit priority stack (modal → result → panel → settings); defer to
  pre-existing Escape handlers instead of double-closing.
- **Tab traps ONLY on true modals.** Trapping non-modal panels is a cage.
- **A disabled primary button drops focus on `<body>`** — decide where focus
  goes when you disable it mid-flow (or accept it consciously: the announcer
  carries the narrative until the result panel takes focus).
- Result/outcome panels: take focus when they open (guard: not if a
  higher-priority overlay is open), so the SR reads the dialog title naturally.

## Phase 4 — Alternatives to gesture-only controls

Slider gestures are **flaky under mobile screen readers** (ARIA APG warns about
it; GOV.UK's rule: never make drag the only mechanic). Also on NVDA, arrows move
a slider only in focus mode — real users get stuck without ever "doing it
wrong".

- Add **−/+ stepper buttons** beside every slider: ≥24×24 px (WCAG 2.5.8),
  localized labels ("Decrease power"), clamp to min/max, dispatch a real
  `input` event so every existing listener fires, then announce the new value.
- Keep the native `<input type=range>` — custom slider widgets behave WORSE
  under TalkBack/VoiceOver than native ones with good valuetext.
- Every essential action needs a simple-tap path. Drag, multi-touch and
  hover-only = enhancement, never the only way.

## Phase 5 — Beyond compliance (what makes it genuinely good)

- **Sonification of continuous state**: map the key moving value to audio —
  pitch = height (log scale, e.g. 180–1000 Hz), stereo pan = lateral position.
  One sine oscillator → StereoPanner → the app's master gain (so the global
  mute covers it). **Opt-in, default OFF**, persisted. Blind users *feel* the
  trajectory instead of hearing a result.
- **Commentary density setting** — Minimal / Standard / Detailed:
  - Minimal: decisive facts + final score only (power users hate chatter);
  - Standard: full play-by-play;
  - Detailed: adds launch parameters and peak/summary stats.
  Implement as a gate in the announcer wraps; **assertive events are never
  filtered out**. A cycling button with `aria-label="Commentary: Standard"` is
  enough UI.
- **Haptics with a vocabulary** (mobile): distinct `navigator.vibrate`
  patterns for confirm / contact / success / failure. Check whether the app
  already has vibration calls before adding an engine — often you only need a
  **user on/off switch** (hide the row when unsupported) and a confirm tick on
  key submits.
- **Persist every accessibility preference** (localStorage) and localize every
  label you added, refreshed on language switch.

## Testing — where the real bugs are

**NVDA (free, Windows) is the workhorse.** Speech Viewer (NVDA menu → Tools)
gives you a text log of everything spoken.

Bugs we hit that a linter will never find:

| Symptom | Cause | Fix |
|---|---|---|
| NVDA re-reads the whole control name on every arrow press | `input` handler rewrote `aria-label` each keystroke | rewrite label only on language switch; update ONLY `aria-valuetext`, skip-if-unchanged |
| Total silence on phones | live region inside a container that is `display:none` at that breakpoint | dedicated hidden announcer on `<body>` |
| Everything announced twice on goal | visible banner + live region both firing | `aria-hidden` the banner; announce once, composed |
| Language flip re-announces old outcome | announcements wired to render functions | announce on events only |
| "Arrows don't change the slider" reports | NVDA browse vs focus mode (Insert/CapsLock+Space) | expected SR behavior — document it, and provide steppers |
| Settings rows unreachable | panel max-height assumed a static top while JS repositioned it | recompute max-height from the real top on open/resize |

**Headless verification** (no SR needed, every commit): drive the app with
DevTools/Puppeteer, attach a `MutationObserver` to both live regions, run the
core flow, assert the transcript — decisive events assertive, phases polite, no
dupes, both languages. Snapshot the accessibility tree for names/roles/states.

**Human matrix before claiming anything**: NVDA+Firefox/Chrome, VoiceOver
Safari (iOS + macOS), TalkBack+Chrome, JAWS if reachable. Invite actual blind
users (in Norway: Norges Blindeforbund; internationally: AppleVis, r/Blind with
mod approval) — pay them for sessions if you can.

## Order of operations

Semantics → Live commentary → Focus → Stepper alternatives → Beyond-compliance
extras. Each phase ships independently; a half-finished retrofit with solid
Phases 1–2 already beats a perfect plan. Verify the app's primary happy path
still works after EVERY phase — a11y wrappers around core functions (announce
wraps, focus wraps) are the classic place to break the sighted experience.
