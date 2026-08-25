# Wet Paint — redesign notes

## Core idea

**Wet Paint documents ambitious companies while the story is still being told.**

The name now drives the entire presentation: the identity feels active, unfinished, tactile and optimistic rather than retrospective. The layout and scroll-led storytelling from the original site are preserved, while the visual system and key copy have been reworked around “missions still taking shape.”

## Visual direction

The palette is deliberately close in spirit to Odeko’s warm, single-note rebrand:

- Heroic yellow: `#FFD400`
- Deep mocha: `#43190F`
- Dark mocha: `#260B07`
- Ecru: `#FFFBE5`
- Warm secondary ecru: `#F5EBC8`

The display typography uses **Barlow Condensed** as an accessible, open alternative to Odeko’s custom condensed Swiss-style wordmark. **DM Sans** handles body copy. System fallbacks are included.

The navigation logo is an original Wet Paint mark: a slightly irregular mocha sticker with an ecru outline, a small paint drip and a slow wet-sheen animation. It borrows the friendly, tactile confidence of The Pudding’s sticker-like identity without copying its wordmark.

## Hero decision

The hero concept is the **SKA-Low radio telescope array in Western Australia**. This keeps the technological scale and ambition of the previous rocket image, but makes the visual distinctly Australian and focuses on people building a consequential system rather than a finished launch moment.

SKA-Low is an international megascience project hosted in Western Australia, not solely an Australian invention. The image direction should acknowledge the setting respectfully as Wajarri Yamaji Country and avoid invented cultural motifs.

A custom poster-style placeholder is included at:

- `assets/wet-paint-hero.jpg`
- `assets/wet-paint-hero.svg`

Replace the JPG with the final generated image using the same filename. No HTML or CSS changes are required.

The full image-generation prompt is in `assets/HERO-PROMPT.txt`.

## Paint transition

The old photographic gradient into the next section has been removed. A responsive inline SVG creates a yellow paint flood with uneven edges, long drips and detached droplets that hangs over the dark mocha story section.

## Copy updates

Key changes include:

- “Documenting companies while the story is still being told.”
- “The most interesting companies are not finished stories. They are missions still taking shape.”
- “Progress gets easier to believe in when you can see it taking shape.”

The rest of the original editorial structure and principles remain intact.

## Before publishing

The contact link is currently set to `hello@wetpaint.media`. Confirm that this is the intended address and domain before launch.

This is a static one-page site. Open `index.html` directly or serve the folder with any static web server.
