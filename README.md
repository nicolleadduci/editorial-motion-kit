# Editorial Motion Kit

A [Claude Code](https://claude.com/claude-code) skill with ten drop-in motion components for bold,
editorial, magazine-style homepages. Plain HTML, CSS and JavaScript: no framework, no build step.

![Preview of the demo page](docs/preview-red.jpg)

Built from a real homepage concept taken through many client feedback rounds, then cleaned of all
client content. Every component comes with the trap we hit while building it, so Claude gets it
right the first time.

## What's inside

| # | Component | What it does |
|---|---|---|
| 1 | Zoom-collage gallery | A pinned section opens as a scattered photo collage; scrolling grows the centre image to full bleed while the rest push out, then the copy fades in |
| 2 | Logo-to-rail flight | The logo sits large above the hero headline, then flies into the fixed side rail, turning to read vertically |
| 3 | Zone-coloured side rail | A slim fixed spine that recolours for dark and accent sections |
| 4 | Blur-in headlines | Lines rise out of a soft blur — no clipping masks, so letters are never cut mid-animation |
| 5 | Image reveals | Focus-pull (small window → full frame, blur → sharp), top wipe with zoom-out, parallax |
| 6 | Scatter letters | A big headline thrown across the screen flies together as the section scrolls in |
| 7 | Ink-reveal menu | Hover a link: the others dim, an accent rule draws, and an illustration inks in from the cursor on a recoloured stage |
| 8 | Rows and cases | Service rows that flood with the accent colour; case cards whose title and link turn accent |
| 9 | Continuous stem line | An accent line runs out of the rail and lands inside a letter's stem — matching its exact weight — drawn as you scroll |
| 10 | Stable text anchoring | Puts an illustration exactly above a word in an animated headline, correct on every load |

Open `skills/editorial-motion-kit/demo/demo.html` in a browser to see them all working. Add
`?still` to the URL to jump every animation to its end state.

## Install

**As a plugin (recommended):** in Claude Code run

```
/plugin marketplace add nicolleadduci/editorial-motion-kit
/plugin install editorial-motion-kit@editorial-motion-kit
```

**As a personal skill:**

```bash
git clone https://github.com/nicolleadduci/editorial-motion-kit.git
cp -R editorial-motion-kit/skills/editorial-motion-kit ~/.claude/skills/
```

Restart Claude Code. The skill loads when you describe a matching task, or call it with
`/editorial-motion-kit`.

## Use it

```
/editorial-motion-kit
Build our homepage hero with the logo-to-rail flight and the continuous stem line,
then a zoom-collage gallery of our office photos in ./photos.
Brand: accent #0B5FFF, display font "Your Display", script "Your Script".
```

## Customise

All colours, fonts and spacing are CSS custom properties in `components/_base.html`
(`--paper --paper2 --accent --ink --disp --text --script --rail --g`). Placeholder imagery in
`assets/` is generated SVG — replace it with real photography and illustration.

## License

MIT
