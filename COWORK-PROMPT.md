# Scovel Surfboards — Scrollable Landing Page Build

## Who You're Building For

**Will Scovel** is a custom surfboard shaper. Brand: **Scovel Surfboards** (scovelsurfboards.com). He shapes boards by hand, made to order. The brand aesthetic is dark, premium, craft-forward — think gallery meets shaping bay. Will doesn't have his full model lineup documented yet, so this is a single scrollable landing page (not a full multi-page site) that gives him a real web presence using the photos he has right now.

## What to Build

A single-file `index.html` with all CSS inline (no external stylesheets needed). Vanilla HTML + CSS + minimal JS. No frameworks, no build tools. Must be deployable by dragging to any static host.

Build a **single scrollable page** with these sections, each linkable via anchor nav:

### Navigation (fixed, top)
- Wordmark: "SCOVEL" in Playfair Display + "SURFBOARDS" small caps below in Inter
- Nav links (anchor scroll): Home | About | Boards | Order | Contact
- Transparent on hero, solid dark (`#0D1B22`) on scroll past 80px
- Mobile: hamburger → full-screen overlay with staggered link animation

### Section 1 — HERO (100vh)
- Full-screen dark background with the B&W photo of Will (`will-scovel-portrait-bw.jpg`) as the centerpiece
- The photo should be large and prominent — this IS the hero
- Overlay text: "SCOVEL" wordmark large + tagline: "Hand-shaped boards built for the wave you're chasing"
- CTA button: "See the Boards" (scrolls to Boards section)
- Subtle scroll chevron animation at bottom

### Section 2 — ABOUT
- Two columns: Will's B&W portrait on one side (reuse the same photo or crop differently), text on the other
- Label: "THE SHAPER"
- Headline: "Will Scovel"
- Body (placeholder — Will can replace later): "Every board that leaves my bay is shaped by hand, one at a time. I don't do production runs. I don't cut corners. When you order a Scovel, you're getting a board built by the person whose name is on it. I got into shaping because I wanted to ride boards that felt right — and I never stopped chasing that feeling. Now I build them for surfers who feel the same way."
- Link: scroll to Contact section

### Section 3 — BOARDS (Gallery)
- Heading: "THE BOARDS"
- Subline: "Custom shapes. Every wave. Every surfer."
- Display ALL available board photos in a responsive grid/masonry layout
- The photos we have (filenames in `assets/images/`):
  - `will-scovel-portrait-bw.jpg` — B&W of Will with two guns
  - `board-camo-funboard.jpg` — camo print funboard against wood wall
  - `board-white-splatter.jpg` — white shortboard with orange/brown/black splatter
  - `board-red-splatter.jpg` — red board with black splatter paint
  - `boards-three-camo-leaf.jpg` — three shortboards with forest camo leaf patterns
- Each image should be clickable → opens in a simple CSS/JS lightbox (no libraries)
- Hover effect: slight scale + brightness shift
- Below the gallery: "Every board is built to order. Want something specific? Let's talk." + CTA to Order section
- NOTE: If the image files aren't in the repo yet, use `<img>` tags with the filenames above and add an `onerror` handler that shows a styled placeholder div instead

### Section 4 — ORDER
- Heading: "ORDER YOUR SCOVEL"
- Subline: "Every board starts with a conversation."
- Brief process steps (3-4 steps, horizontal on desktop, stacked on mobile):
  1. "Reach out" — Tell Will what you're looking for
  2. "Dial it in" — Will works with you on dims, fins, glass
  3. "Will shapes it" — 4–6 weeks, shaped by hand
  4. "Ride it" — Ships to your door
- Simple inquiry form below:
  - Name* / Email* / Phone (optional)
  - "What are you looking for?" (textarea)
  - Submit button: "SEND TO WILL"
  - On submit: hide form, show success message
  - Form should use `mailto:will@scovelsurfboards.com` as action or just show the success state (no backend)

### Section 5 — CONTACT
- Heading: "GET IN TOUCH"
- Two columns:
  - Left: Phone (placeholder: update later), Email: will@scovelsurfboards.com, Instagram: @scovelsurfboards, Location: placeholder region
  - Right: Reuse one of the board photos or Will's portrait as a visual
- Instagram link prominently displayed

### Footer
- "SCOVEL SURFBOARDS" wordmark
- Quick links: About | Boards | Order | Contact
- Social: Instagram SVG icon
- © 2025 Scovel Surfboards · Hand-Shaped by Will Scovel

## Design System

```css
:root {
  --color-dark:     #0D1B22;   /* page background */
  --color-ocean:    #1A3A4A;   /* section alternating bg */
  --color-foam:     #FFFFFF;
  --color-sand:     #F5F0E8;   /* light sections */
  --color-reef:     #2E6B5E;   /* CTA buttons */
  --color-sun:      #D4A853;   /* gold accents */
  --color-tide:     #8BA89B;   /* muted text */
  --color-charcoal: #2A2A2A;
  --color-mist:     #E8EDE9;
  --font-display: 'Playfair Display', Georgia, serif;
  --font-body: 'Inter', system-ui, sans-serif;
}
```

- Dark overall aesthetic — the hero and several sections should use `--color-dark` or `--color-ocean` backgrounds
- Alternate between dark and light sections for contrast
- Suggested section backgrounds: Hero (dark), About (dark/ocean), Boards (sand/light), Order (mist), Contact (dark)
- Gold (`--color-sun`) for accents, labels, dividers
- Green (`--color-reef`) for CTA buttons
- Typography: Playfair Display for headings, Inter for body. Load from Google Fonts.
- Buttons: uppercase, letter-spaced, 14px padding, reef green with hover invert
- Spacing: generous whitespace, 96px section padding desktop / 64px mobile
- Scroll reveal animations using IntersectionObserver (fade up on enter)
- Mobile-first, breakpoints at 768px and 1024px

## Image Handling

The 5 photos should be placed in `assets/images/` with these exact filenames:
- `will-scovel-portrait-bw.jpg`
- `board-camo-funboard.jpg`
- `board-white-splatter.jpg`
- `board-red-splatter.jpg`
- `boards-three-camo-leaf.jpg`

All `<img>` tags need `loading="lazy"` and descriptive `alt` text. Add an `onerror` fallback that replaces broken images with a styled gradient placeholder so the page still looks good without the photos.

## Technical Requirements
- Single `index.html` file, all CSS in a `<style>` tag, all JS in a `<script>` tag at the bottom
- No external dependencies except Google Fonts
- Smooth scroll behavior
- Nav scroll detection (transparent → solid)
- Mobile hamburger menu with full-screen overlay
- Lightbox for board images (pure CSS/JS, no libraries)
- Form validation (required fields, show inline errors)
- Scroll reveal animations
- Fully responsive: 375px → 768px → 1024px → 1280px

## Repository
- Repo: `jarviskruse/Openclaw`
- Branch: `claude/scovel-surfboards-build-Sbsi6`
- Replace the existing `index.html` with the new scrollable version
- Commit and push when done

## Done When
- Page loads with no console errors
- All 5 sections scroll smoothly via nav links
- Mobile nav works (open/close/link click)
- Board images display in grid with lightbox on click
- Form validates and shows success state
- Scroll reveal animations fire
- Looks good at 375px, 768px, and 1280px
- All images have lazy loading and alt text
- Committed and pushed to the branch above
