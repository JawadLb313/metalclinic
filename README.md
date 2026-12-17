# GymDemo — website

Static demo site for **GymDemo**, an assessment-led coaching gym in Beirut,
Lebanon (coach Karim Nader — ACSM-CPT, Pn1, ACE-FTS). A Demo by WebJuicers.
The coach's name and the phone number `+961 12 345 678` are placeholders.

No build step, no framework, no backend, no database. Plain HTML, CSS and about
120 lines of JavaScript. Every enquiry is a `tel:` or `mailto:` link.

---

## Run it locally

```bash
python3 -m http.server 8899      # then open http://localhost:8899
```

Any static server works. Don't open `index.html` straight off the disk —
the asset paths are absolute (`/assets/...`), so it needs to be served.

## Deploy

Drag the repository into **Netlify**, **Cloudflare Pages**, **Vercel** or
**GitHub Pages**. There is nothing to configure: no build command, no output
directory, no environment variables. Point the domain at it and it's live.

---

## Editing it

| What | Where |
|---|---|
| **Phone number** | `index.html` — search `+961 12 345 678` (shown on the page and in the JSON-LD) and `tel:+96112345678`. Also on the share image `assets/img/og.jpg`. |
| **WhatsApp** | `index.html` — search `wa.me/96112345678` (each link also prefills "Hi Karim") |
| **Coach's name** | `index.html` — search `Karim` |
| **Instagram** | `index.html` — search `instagram.com/gymdemo` |
| **Opening hours** | `index.html`, the `.hours` block **and** the `openingHoursSpecification` in the JSON-LD at the top |
| **Street address** | `index.html` — search `Starbucks building` |
| **All page text** | `index.html` — it reads top to bottom in the order it appears on screen |
| **Colours, type, spacing** | `assets/css/main.css` — section 2, `:root` |
| **Photos** | see `assets/img/README.md` |

### A note on WhatsApp

Every "WhatsApp" button opens `wa.me/96112345678` with a prefilled message.
`+961 12 345 678` is a placeholder, so those links open a dead chat until a real
number is put in. When it is, **test one on a real phone** — if the number isn't
registered on WhatsApp, delete the WhatsApp buttons; the `Call` links beside them
already cover it.

The email address is `info@gymdemo.com` — search for it in `index.html`
(contact rows, footer and the JSON-LD block).

---

## What's on the page

Hero · About Karim (the 100 lb story) · How it works (assess → prescribe → execute → review) ·
Programs accordion (Transformation, One-to-one, Small group, Nutrition, Online) ·
Why people stay with the gym-tour video · Pricing (no figures — each card opens WhatsApp with a
question about that package) · Contact with map and live open/closed status ·
Closing call to action · Footer.

**Interactive bits:** sticky header, mobile menu, programme accordion, sticky
WhatsApp/call bar on phones, an open/closed pill computed against Beirut time
from the hours in the markup, and an Instagram video that plays in a lightbox.

### The video
The hero "Watch" card plays Instagram post `DaxjQxGo6iD` in a lightbox. To
change it, edit the `data-ig` attribute and the `href` on `.hcard` in
`index.html` (and the "Open on Instagram" link in the `#vmodal` block).
Instagram's player does not autoplay; for an autoplaying loop, add the `.mp4`
to `assets/` and replace the embed with a `<video autoplay muted loop playsinline>`.

### Logo
The logo is drawn in code, not an image: a gold hexagon with a barbell (the
`#gd-mark` symbol in the icon sprite at the top of `index.html`) next to the
GYM**DEMO** wordmark. The favicon is the same hexagon (`favicon.svg`).

### Brand colour
Black and gold: `--brand` (#D4AF37) for text and lines on black, `--brand-fill`
(#C9A227) behind dark text on buttons and labels.
Both are in `assets/css/main.css`, section 2.

### Still to do
- Photos: optional — for the hero, Transformation and Small Group
- Confirm or soften the unverified copy (fact-check items 1–8)
- No Terms of Service or Privacy page, by decision: the site collects no data
  and has no forms

---

## Research and planning

- [`docs/research/`](docs/research) — business profile and digital-presence audit
- [`docs/plan/`](docs/plan) — strategy, design system, copy deck, architecture,
  interactions, static-build decision, and the open-questions tracker
- [`docs/mockups/`](docs/mockups) — the original design mockup and rendered screenshots
