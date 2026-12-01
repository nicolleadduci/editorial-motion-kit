---
name: editorial-motion-kit
description: Drop-in editorial website motion components (plain HTML/CSS/JS, no framework) for bold, magazine-style homepages — a pinned zoom-collage photo gallery, a logo that flies from the hero into a fixed side rail, a side rail that recolours per section, blur-in headline reveals, focus-pull / wipe / parallax image reveals, scattered letters that assemble on scroll, a menu that inks in an illustration from the cursor, hover-flood service rows and case cards, a continuous accent line that runs out of the rail and lands inside a letter's stem, and a stable way to anchor an illustration above inline text. Use when the user asks for an "editorial" or "magazine-style" homepage, "cool/modern scroll animations", "photo gallery that zooms in", "logo moves to the side nav on scroll", "line that runs through the page / into a letter", "letters fly into place", "menu with image on hover", or to restyle any of these for a new brand.
---

# Editorial Motion Kit

Ten components lifted from a real homepage concept that went through many client rounds, cleaned
of all client content. Each file in `components/` is a standalone snippet (CSS + markup + JS) with a
header comment: what it does, how to configure it, and the traps we hit. `demo/demo.html` strings
all ten together; open it in a browser to see them working. `components/_base.html` holds the
shared tokens and the four tiny helpers every snippet assumes.

| # | Component | File |
|---|---|---|
| 1 | Zoom-collage gallery (pinned; collage → centre image goes full bleed → copy) | `01-zoom-collage-gallery.html` |
| 2 | Logo flies from above the hero into the side rail | `02-logo-to-rail-flight.html` |
| 3 | Side rail that recolours per section | `03-side-rail-zones.html` |
| 4 | Blur-in headline reveal (no clipping masks) | `04-blur-in-headline.html` |
| 5 | Image reveals: focus-pull, top wipe, parallax | `05-image-reveals.html` |
| 6 | Scattered letters that assemble as the section enters | `06-scatter-letters.html` |
| 7 | Menu with ink-reveal illustration stage | `07-ink-reveal-menu.html` |
| 8 | Hover-flood service rows + case cards | `08-rows-and-cases.html` |
| 9 | Continuous stem line (rail → letter, stem-width, scroll-drawn) | `09-continuous-stem-line.html` |
| 10 | Anchor an illustration above inline text, stable on every load | `10-anchor-above-text.html` |

## How to use

1. Ask which components the page needs, the brand colours and fonts, and where the real photos /
   illustrations live. Never ship the placeholder SVGs in `assets/`.
2. Start from `_base.html` (tokens: `--paper --paper2 --accent --ink --disp --text --script --rail --g`).
   Change tokens first; most components need no other edits.
3. Paste only the components asked for. Keep ONE `requestAnimationFrame` loop when combining
   several (the demo does) — each snippet runs its own loop only so it can stand alone.
4. Respect `prefers-reduced-motion`, and support a `?still` URL flag that jumps everything to its
   end state (handy for screenshots and reviews).
5. Verify in a real browser (see Checking) at 1280, 1440 and 1920 wide.

## Design rules that came from client feedback

- Motion must feel modern: no slide-in "PowerPoint" moves, no coloured bars sweeping across
  photos, no centre-line split reveals, no squash-and-stretch letters.
- Big type first; illustrations small, as accents.
- Buttons are solid accent; on dark sections they invert to solid white on hover.
- On cards, the link turns accent together with the title.
- Keep short lines on one line (`white-space:nowrap`) when there is room.
- The line (9) must match the letter's stem weight exactly and stop inside the letter, which is
  recoloured to the accent so the two read as one mark.
- The hero title lands first; illustrations and the line follow.

## Gotchas (each cost a round)

- **clamp() custom properties**: `getComputedStyle(root).getPropertyValue('--g')` returns the
  string `clamp(…)`; `parseFloat` gives NaN and the SVG path silently fails to draw. Read a resolved
  length instead (e.g. a section's `paddingLeft`).
- **`$$` in `String.replace` replacement strings becomes `$`**. When patching files with
  `.replace(a, b)`, a `$$('…')` inside `b` turns into `$('…')`. Use `split(a).join(b)`, a function
  replacer, or edit the file directly.
- **IntersectionObserver + clip-path**: an element clipped to (almost) nothing may never intersect.
  Observe its parent.
- **Measure text where it will land**: subtract or remove entrance-animation transforms before
  measuring (`getBoundingClientRect` includes them; `offsetTop/Left` do not).
- **Mask slide-ups clip descenders** and show half-cut letters mid-animation. Use blur-in (4).
- **Anchoring by top needs the image height**, which is 0 until it loads — anchor by `bottom` (10),
  and re-run on fonts `loadingdone` + ResizeObserver.
- **Adobe Fonts kits can number weights differently** from the desktop install (for some families
  Regular = 500 and Medium = 600 in the kit). Check by comparing canvas text widths of the local
  family vs the kit family at each weight, then use the kit family name everywhere so local and
  live match.
- **System script fonts** (e.g. Snell Roundhand) exist only on Apple devices; always give a web
  fallback and tell the client.
- **Line z-order**: `#line` behind `main` (z 1 vs 2) so text paints over strokes; sections with
  their own background hide it naturally.
- **Global utility classes on captions** (e.g. `.cap` = uppercase + tracking) can silently restyle
  a script word. Give captions their own class.
- **Script swashes** overhang their box: a write-on `clip-path` must use negative insets
  (`inset(-30% … -30% -30%)`) or the first letter's swash gets cut.

## Checking

Headless Chrome over CDP: load the page, wait for fonts, scroll in small steps (so observers fire),
screenshot each component and READ the images. Capture timed frames of the intro every 120–250 ms
to catch load glitches, and query positions numerically across several reloads for anything that
"sometimes" misplaces. Plain `chrome --screenshot` mis-renders sticky/pinned sections after
scrolling — use CDP. `--virtual-time-budget` freezes CSS transitions, so don't judge motion with it.
