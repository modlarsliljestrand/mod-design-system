# SafetyBadge

The safety badge every MOD app carries: folded into a pill in the hero's top-right corner ("Säkerhet 7/10") that opens a small panel with two to four concrete facts about what protects the app, and the review date.

**Where:** last in the Hero's `.brandmeta`, under the UserChip. The standard since 2026-12-03, on every page of every app; the pages of one app carry the same badge and change together. A page with no hero carries the open row (`.safety`) first in `main.wrap` instead.

**It is a promise**, under the same rules as the SecurityCard: the score is the honest close-out rating, every fact is proven (trigger the control and read the log back before claiming it), and a change in posture updates the badge and its date in the same change. Re-dating it re-claims every fact.

**The folded badge: `.safety-pill` + `.safety-pop`**
- `button.safety-pill` with `popovertarget` = the panel's id. No script: the browser opens and closes it, Esc and a click outside fold it back, and the panel opens in the top layer, so the hero's `overflow:hidden` cannot clip it. It works under a CSP that blocks inline scripts.
- In the pill: `.shield` (a 24px `ok-bg` circle with the shield icon in `ok-ink`), `.score` "Säkerhet **7/10**" (the number in lime `accent`), then `svg.chev`, which turns over while the panel is open.
- `div.safety-pop[popover]` right after the pill: `p.safety-pop__title` "Så skyddas <appens namn>", `ul.facts` with 2–4 `li` that name the mechanism ("Entra-låst till ekonomigruppen", "Externa konton blockerade", "Endast aggregerad statistik – ingen PII"), and `p.rev` "Granskad 5 sep 2026".
- Where the browser has CSS anchor positioning the panel hangs under the pill, right edges aligned, and flips to stay on screen on a phone. Elsewhere the browser shows it centred: still readable, never cut off.
- Not reviewed yet: add `unreviewed` to the pill (the shield turns `warn`), write "Säkerhet: ej granskad" with no number, and end the panel with "Granskad —". Never show a number that has not been reviewed.
- Hidden in print. Check it open at 1024px and 375px, light and dark.

```html
<div class="brandmeta">
  <!-- UserChip -->
  <button type="button" class="safety-pill" popovertarget="safetyPanel">
    <span class="shield" aria-hidden="true"><svg><!-- shield --></svg></span>
    <span class="score">Säkerhet <b>7/10</b></span>
    <svg class="chev" aria-hidden="true"><path d="m6 9 6 6 6-6"/></svg>
  </button>
  <div class="safety-pop" id="safetyPanel" popover>
    <p class="safety-pop__title">Så skyddas Appens namn</p>
    <ul class="facts"><li>Entra-låst till ekonomigruppen</li><li>Externa konton blockerade</li></ul>
    <p class="rev">Granskad 5 sep 2026</p>
  </div>
</div>
```

**The open row: `.safety`, for a page with no hero**
- `.shield`: a 32px `ok-bg` square with the shield icon in `ok-ink`.
- `.score`: "Säkerhet **9/10**", the number in `ok-ink`.
- `.facts`: 2–4 `span`s, each after a small `ok-ink` dot.
- `.rev`: "Granskad 5 sep 2026", pushed to the right end.
- Not reviewed yet: add `unreviewed` to `.score` and write "Säkerhet: ej granskad ännu" (a `warn-bg` pill with `warn-ink` text).
- Below 760px the date wraps under the facts. Check the row at 1024px too: a long fact widens it.
