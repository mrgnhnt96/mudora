# Explainers

**Marker:** `<meta name="mudora-type" content="explainer">`
**Starter:** none yet; reuse `starters/base.css`

- Explain in simple terms, with visuals and concrete examples (for example real stack traces).
- Prove the claim before explaining it, with a repro or prototype when possible.
- A gallery that compares several options across several designs or sizes shows one slice at a time. Give each axis its own small segmented control with an icon per choice (strip: Tall | Wide; photos: Vertical | Horizontal), show the options for the chosen slice with every design side by side under each option (tap to enlarge), not as a row of option tabs or a design picker. Every choice of the controls keeps the same layout (the same grid of designs under each option: tall items in one row, wide items in a wrapping grid of three, never a sideways-scrolling list), so switching shows only what differs, and keep the choice in the URL. Never lay out every combination down one long page.

## Checklist

- Is each idea shown with a visual or a concrete example?
- Is the central claim proven (repro, prototype, real trace) before it's explained?
- If it's a gallery of options × designs, is only one slice on screen at a time, picked with one icon segmented control per axis?
- When options are points along one scale (how much to trim, how big a margin), give a slider that swaps every design's picture at once and updates the size and amount next to it, instead of one block per point.
- In a visual comparison viewer, the pictures carry it: each view gets a short heading and fact chips only, with no intro line or description paragraph above it. The page's lede says what the viewer is once.
