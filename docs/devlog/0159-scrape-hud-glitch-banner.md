# 0159 — Scrape HUD alignment · tap variance + glitch border · minigames banner

## 1. HUD row three-zone alignment

`.scrape-hud-row` grid changed from `16px 74px 1fr auto` (fixed 74px
name column that overlapped the 8-unit bar on narrow phones) to
`16px minmax(0,1fr) auto minmax(40px,auto)`: glyph, **name left**
(shrinks with ellipsis), **8-unit bar centered** (justify-self center),
**count right**. No more overlap.

## 2. Scrape-button tap variance + glitch screen border

- Every tap (manual AND auto) nudges the button by ±4px x / ±3px y and
  ±3% scale via CSS vars set imperatively on the button ref (no
  re-render) and folded into the existing perspective transform.
- New `.scrape-screen-border`: a fixed, feathered green inset frame
  rendered inside the scrape dialog (so exit buttons + controls stay
  above it, background below). `is-tap` fires a one-shot feathered
  pulse per tap (retriggered by reflow); `is-hold` runs a slow strobe
  of green shades + opacity while holding / auto-tapping. Both disabled
  under prefers-reduced-motion.

## 3. Minigames hanging banner

`.protocols-launch-banner` gains a rounded, purple-bordered dark pill
background hanging from the button's bottom edge, so "(Minigames)"
reads against the ASCII background instead of vanishing into it.

## Note

Game-wide button restyle (matching the MAIN MENU / PROTOCOLS
worn-analogue look across the whole app) is a separate, larger PR.
