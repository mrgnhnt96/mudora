# Review tools

**Marker:** `<meta name="mudora-type" content="review-tool">`
**Starter:** none yet; reuse `starters/base.css`

A page where several people leave comments, approve or answer, saved to the page's shared storage. Load the `artifact-capabilities` skill before changing how it saves. The interactive rules in [components.md](../components.md#interactive-pages-review-tools-answerable-cards) apply in full.

## Checklist

- Is there a pinned, semi-transparent reminder while work is unsent, and no toast repeating it?
- Can a reviewer hide everyone else's input, with viewed/approved still shown?
- Does every control stay put when text next to it changes?
- Are people who share a status grouped into one line?

## Showing a design for feedback

- **Put the real, working design on the page, not recordings or screenshots.** Reviewers scroll, hover and open things themselves. Export the pages as static HTML with their styles, fonts and images, publish them as files beside the review page, and show them in a frame. Keep the review controls to one slim bar: design, desktop or phone width, pick, comment. Morgan: "The feedback person should be able to scroll and do everything on his own, not need you to do that."
- **Check the phone width in a real phone-width frame** (390px) before publishing, and fix the design's own phone layout if it scrolls sideways or reads in the wrong order.
