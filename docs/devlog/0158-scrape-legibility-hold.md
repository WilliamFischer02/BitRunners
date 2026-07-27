# 0158 — data_scrape: legibility pass + hold-to-convert

## (a) Bigger text, per-section identity

Type scale bumped inside `.scrape-panel` (titles 14px with a dashed
underline, keys 13px, mini buttons 13px with fatter padding, HUD
names/values 14px with bold values). Every zone now carries a tinted
3px left rail + faint wash so element classes read apart instantly:
buffer green, tabulate cyan, calculate/trade amber, bots violet,
prestige orange — ready buttons inside tabulate/trade also adopt their
zone's tint. Two previously anonymous sections got classes
(`scrape-tabulate`, `scrape-trade`). Appended cascade-last so the
bumps override every breakpoint variant.

## (b) Sustained pull on the conversions

The SCRAPE button's hold-to-repeat now applies to the three ladder
conversions: press-and-hold any `[ 8 → 1 ]` tier button (bits→strings,
strings→serials, serials→passcodes) repeats at the same HOLD_MS=110
cadence through the shared hold timer (one hold active at a time; the
existing stopHold covers pointer up/leave/cancel). Same Path-2
hold-scrape unlock gates it; a hint line under `$ tabulate` says so.
Tap behavior unchanged. Aura conversion deliberately excluded — the
owner listed exactly the three refinable tiers.
