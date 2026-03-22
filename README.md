# Gushwork Assignment

Responsive landing page built with vanilla HTML, CSS and JavaScript. No frameworks or libraries used.

## What's included

- **Sticky header** — hidden inside the hero, slides in after scrolling past it, disappears when scrolling down
- **Image carousel** — 3 columns desktop / 2 tablet / 1 mobile with prev/next controls, dot indicators and touch swipe
- **Zoom on hover** — hovering a product card reveals a zoomed version of the image that tracks the mouse cursor
- **FAQ accordion** — click to expand/collapse, only one open at a time
- **Catalogue CTA** — email input with validation
- **Counter animation** — stats count up on scroll into view
- **Scroll reveal** — sections animate in as they enter the viewport
- **Mobile drawer** — animated hamburger menu

## How to run

Open `index.html` directly in a browser. No build step needed.

Or use a local server:

```bash
python -m http.server 8080
# then open http://localhost:8080
```

## Files

```
index.html   — markup
styles.css   — all styles
script.js    — all interactivity
```

## Design notes

Colors, typography and component patterns are matched from the Figma design:
- Accent blue: `#3D52D5`
- Navy: `#1a237e`
- Background: `#f8f8fc` with subtle dot texture
- Font: Inter (Google Fonts)
