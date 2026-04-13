# Toy Story Ranch — Website

Premium rebuilt website for **Toy Story Ranch** (Rosenberg, TX).  
Operated by Toy Story Texas Kids Club, Inc.

---

## Project Structure

```
ToyStoryRanch/
├── site/                        # ← The website lives here
│   ├── index.html               # Homepage
│   ├── events.html              # All 7 event types
│   ├── spaces.html              # The Lodge + The Outdoors
│   ├── gallery.html             # Photo gallery with lightbox + filters
│   ├── our-story.html           # About / history
│   ├── pricing.html             # Transparent pricing + amenities
│   ├── faq.html                 # FAQ accordion
│   ├── summer-camp.html         # Summer camp program
│   ├── contact.html             # Contact form + booking
│   ├── css/
│   │   └── main.css             # All styles
│   └── js/
│       └── main.js              # GSAP animations + interactions
├── research/
│   ├── 01-client-brand.md       # Brand extraction
│   ├── 02-competitor-analysis.md# Competitor research
│   ├── 03-build-brief.md        # Build brief
│   └── 04-quality-audit.md      # Final audit
├── competitive-analysis.html    # PDF-ready client deliverable
└── README.md
```

---

## Design System

| Token | Value | Use |
|-------|-------|-----|
| `--green` | `#2D5016` | Primary — nav, buttons, CTAs |
| `--brown` | `#7B3F20` | Secondary — camp CTA, accents |
| `--amber` | `#D4880E` | Accent — eyebrows, highlights |
| `--cream` | `#FAF7F2` | Light background |
| `--dark`  | `#1A1A1A` | Dark sections |

**Fonts:** Playfair Display (headings) + DM Sans (body) — loaded from Google Fonts

---

## Deployment

### Option 1: Vercel (Recommended)
```bash
npm install -g vercel
cd site
vercel --prod
```

### Option 2: Netlify
1. Drag the `site/` folder to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Done — live in ~30 seconds

### Option 3: GitHub Pages
```bash
cd site
git init
git add .
git commit -m "Initial deploy"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/toystoryranch.git
git push -u origin main
# Enable GitHub Pages in repo Settings → Pages → main branch
```

---

## Form Setup

The contact form on `contact.html` currently shows a success message client-side only.  
To make it functional, wire to one of:

- **Formspree** (free): Add `action="https://formspree.io/f/YOUR_ID"` to the `<form>` tag
- **Netlify Forms**: Add `netlify` attribute to the `<form>` tag (works automatically on Netlify)
- **EmailJS**: Configure JS to send directly to email

---

## To Add Later

- [ ] Real photos from the ranch (replace Wix CDN links)
- [ ] Google Maps embed on contact page
- [ ] Instagram feed integration (homepage / gallery)
- [ ] Online booking system (FareHarbor or similar)
- [ ] Blog for SEO content
- [ ] Google Analytics / tracking

---

## Content Credits

All event copy sourced from existing Toy Story Ranch website (toystoryranch.com).  
Competitive analysis: Turquoise Acres Ranch, BlissWood, Oil Ranch, Smith Ranch, Houston Petting Zoo.
