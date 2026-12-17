# anti-slop-design-polish

An agent skill that enforces 20 anti-slop rules and 17 pre-publish design polish checks when building, redesigning, polishing, or reviewing web and app interfaces.

## Contents

- `SKILL.md` — full rule tables (20 AI slop tells to remove, 17 pre-publish polish checks) plus a verification pass to run before declaring UI work done.

## Install

Copy this repository (or at minimum `SKILL.md`) into your agent's global or project skills folder as `anti-slop-design-polish/SKILL.md`:

- **Antigravity (global):** `~/.gemini/config/skills/anti-slop-design-polish/SKILL.md`
- **Antigravity (workspace):** `.agents/skills/anti-slop-design-polish/SKILL.md`
- **Claude Code / compatible tools:** `~/.claude/skills/anti-slop-design-polish/SKILL.md`

Example using git:

```bash
git clone https://github.com/amanalhaddad/anti-slop-design-polish.git ~/.gemini/config/skills/anti-slop-design-polish
```

## Usage

Once installed, the skill triggers automatically when you ask your agent to build, design, redesign, polish, or review UI screens, landing pages, or components. You can also invoke it explicitly by name (`anti-slop-design-polish`).

Existing project design systems (`DESIGN.md`, theme tokens, component libraries) always take priority; the skill works within them rather than replacing them.

## Rule Summary

### 20 AI Slop Signs Removed

1. Arrows on every button
2. Little dots between words
3. Overusing eyebrows
4. Cream backgrounds
5. One italic word in the headline
6. Sparkle icons
7. Everything in a card
8. The word "quiet"
9. Numbered sections
10. Pulsing green dots
11. Blurry glows behind the hero
12. Instrument Serif
13. Colored left borders
14. Three icon cards in a row
15. Pills above the headline
16. The word "real"
17. Made up stats
18. Two word sentences
19. Sections fading on a scroll
20. Dithering

### 17 Pre-Publish Polish Checks

1. Fewer alignment lines
2. Meta tags + preview image
3. 24 fps or more
4. All shades the same hue
5. Buttons on one line
6. Eased gradients
7. Slashed zeros in code
8. Fade overlaps as a group
9. Highlights stick out
10. Use my design system
11. Keep the focus ring
12. Nothing scrolls sideways
13. No thin small text
14. Urgency in words
15. Full screens in `svh`
16. Tint shadows on color
17. Hang the quote marks
