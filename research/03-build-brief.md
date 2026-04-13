# Toy Story Ranch — Website Build Brief

## Executive Summary

Toy Story Ranch is a 20-acre event venue and petting zoo in Rosenberg, TX offering birthday parties, weddings, quinceaneras, corporate events, graduation parties, family reunions, baby showers, and summer camp. Their current Wix site fails to communicate their unique value: hands-on animal experiences + flexible event space + Texas hospitality at an accessible price point.

The rebuild goal: a premium, scroll-animated site that makes TSR look like the obvious choice for families within 30 miles of Rosenberg/Sugar Land/Katy, and drives online bookings.

---

## Design Direction

### Color Palette
| Role | Color | Hex |
|------|-------|-----|
| Primary | Deep Forest Green | `#2D5016` |
| Secondary | Saddle Brown | `#7B3F20` |
| Accent | Golden Amber | `#D4880E` |
| Light Background | Warm Cream | `#FAF7F2` |
| Dark Section | Deep Charcoal | `#1A1A1A` |
| Text | Near-Black | `#1C1C1C` |

**Why:** Green anchors the nature/ranch feel. Brown brings western authenticity. Amber drives warmth, celebration, and harvest. Cream makes the site feel premium vs. generic white. Backed by BlissWood (brown/gold = premium ranch positioning) and Turquoise Acres (turquoise/cream = approachable but polished).

### Typography
| Role | Font | Weight |
|------|------|--------|
| Display/Hero | Playfair Display | 700, 900 |
| Section Headings | Playfair Display | 600 |
| Body | DM Sans | 400, 500 |
| Labels/Tags | DM Sans | 600 uppercase |
| Accent Italics | Playfair Display | Italic |

**Why:** Playfair Display has the classic Texas ranch editorial feel without being a cliché western font. DM Sans keeps the body readable and modern.

### Photography Style Guide
- Warm golden-hour lighting (6-8pm shoot window)
- Animals prominently featured — ponies, pygmy goats, mini pigs
- Children interacting with animals (not posed, candid)
- Wide establishing shots of the full 20-acre property (drone ideal)
- Event celebrations: birthday tables decorated, families gathered
- Seasonal shots: autumn colors, holiday lights
- **Avoid:** Stock photography, dark/shadowy shots, empty venue

### Animation Approach
- Scroll-triggered fade-up on all section entries (GSAP ScrollTrigger)
- Parallax depth on hero background image
- Auto-scrolling image marquee (like Turquoise Acres) — gives gallery energy
- Counter animations: "20 Acres," "9 Event Types," "Since 2018"
- Hover scale (1.03) on service cards
- Smooth nav scroll-spy
- `prefers-reduced-motion` support throughout

### What to AVOID
- Generic Wix template look (what they have now)
- Cramped text walls (current hero body copy is unreadable)
- No-social-proof sections
- All events on one page (current /blank is overwhelming)
- Dated Google+ links (replace with Instagram)

---

## Site Architecture

### Pages to Build

| Page | URL | Purpose |
|------|-----|---------|
| Home | `/` | Hero, services overview, animal highlight, social proof, CTA |
| Rental Spaces | `/spaces` | Two spaces: Lodge + Outdoor. Capacity, photos, amenities |
| Events & Services | `/events` | Service cards: Birthday, Wedding, Quince, Corporate, etc. |
| Summer Camp | `/summer-camp` | Dedicated camp page with program details |
| Gallery | `/gallery` | Masonry photo grid — animals, parties, weddings |
| Our Story | `/our-story` | About page with timeline and team |
| FAQ | `/faq` | Accordion FAQ |
| Book Online | `/book` | Booking + contact CTA page |
| Contact | `/contact` | Map, phone, form |
| Pricing | `/pricing` | Transparent pricing + included amenities table |

### Navigation Structure
```
HOME | SPACES | EVENTS ▾ | SUMMER CAMP | GALLERY | OUR STORY | BOOK NOW [CTA button]

EVENTS dropdown:
  → Birthday Party
  → Wedding
  → Quinceanera  
  → Company Event
  → Graduation Party
  → Family Reunion
  → Baby Shower
```

### CTA Strategy
| Page | Primary CTA | Secondary CTA |
|------|-------------|---------------|
| Home | Book Your Event | View Our Spaces |
| Spaces | Check Availability | See Pricing |
| Events | Book This Event | View Pricing |
| Gallery | Book Your Event | — |
| Our Story | Visit the Ranch | Contact Us |
| FAQ | Still have questions? Contact us | — |
| Contact | Send Message | Call 281-258-6514 |

---

## Content Framework

### Homepage Headline Options (3)
1. **"Where Every Celebration Comes Alive"** — emotional, broad appeal
2. **"Your Kids' Dream Party. Your Family's Favorite Memory."** — parent-focused, outcome-led
3. **"20 Acres of Pure Texas Fun — Just 20 Minutes from Sugar Land"** — location authority + proximity

**Recommended:** Option 2 for hero H1, Option 3 as a supporting subheadline below.

### Value Proposition Structure (Homepage)
```
[H1] Your Kids' Dream Party. Your Family's Favorite Memory.
[H2] 20 acres of ranch magic, just 20 minutes from Sugar Land & Katy.
[CTA] Book Your Event  |  See Our Spaces
```

### Homepage Section Order
1. **Hero** — Full-screen with headline + CTA + hero image
2. **Trust Bar** — "20 Acres · 9 Event Types · Since 2018 · Rosenberg, TX"
3. **The Animals** — Feature the animals (pony rides, petting zoo, pygmy goats, mini pigs). "This isn't your average party venue."
4. **Our Spaces** — Lodge + Outdoor (two cards with photos, capacity, key features)
5. **What We Host** — Service grid: Birthday, Wedding, Quince, Corporate, Graduation, Family Reunion, Baby Shower, Summer Camp
6. **The Experience** — Scroll-triggered section: "Come for the animals. Stay for the memories."
7. **Social Proof** — 3 testimonials with names + event type
8. **Gallery Marquee** — Auto-scrolling image strip
9. **Summer Camp CTA** — Seasonal highlight with dedicated CTA
10. **Contact/Book CTA** — Final "Ready to Book?" section + phone + form link

### SEO Targets Per Page
| Page | Primary Keyword | Secondary Keywords |
|------|----------------|-------------------|
| Home | ranch birthday party Houston | event venue Rosenberg TX, petting zoo party |
| Spaces | outdoor event venue Rosenberg TX | ranch rental space Houston |
| Birthday | birthday party with animals Houston | kids birthday ranch TX |
| Wedding | outdoor wedding venue Houston | western wedding Texas |
| Quinceanera | quinceanera venue Houston | quinceañera ranch Texas |
| Summer Camp | summer camp Rosenberg TX | farm summer camp Houston |
| Pricing | ranch party pricing Houston | event venue cost Texas |

---

## Conversion Playbook

### Primary Conversion Goal
Phone call or form submission to request booking → confirmed reservation with $100 deposit.

### Lead Capture Strategy
1. **Sticky "Book Now" button** — always visible in nav (desktop) / floating button (mobile)
2. **Contact form on every page** — not just /contact
3. **Phone number in header** — visible without scrolling
4. **"Check Availability" CTA** on Spaces page

### Social Proof Plan
| Type | Placement | Content |
|------|-----------|---------|
| Counter stats | Homepage trust bar | 20 Acres, 9 Event Types, Since 2018 |
| Named testimonials | Homepage + event pages | 3 real reviews from Facebook/Google with names |
| Photo gallery marquee | Homepage | Real event photos — parties, weddings, animals |
| "As seen on" | Press page | Any media mentions |

### Trust Signal Checklist
- [ ] Phone number in header (not just footer)
- [ ] Physical address visible (2455 Randon Dyer Rd, Rosenberg TX)
- [ ] Payment methods listed (Cash, Check, Credit Card, Zelle, PayPal)
- [ ] $100 deposit policy clearly stated (builds trust by being upfront)
- [ ] Cancellation policy linked from booking page
- [ ] "Closed-toe shoes required" safety note on animal pages
- [ ] SSL certificate active (implied by Wix → custom build)
- [ ] ADA accessibility (keyboard nav, alt text, ARIA)

---

## Approval Required Before Build

**Key decisions to confirm:**
1. **Headline:** Do you prefer "Your Kids' Dream Party. Your Family's Favorite Memory." or one of the other two options?
2. **Color palette:** Forest green / brown / amber — does this feel right for the brand?
3. **Font pairing:** Playfair Display + DM Sans — approve or request alternative?
4. **Architecture:** 10 pages listed above — any to add or remove?
5. **Photography:** Do you have existing photos to use, or should we use stock + placeholders?

**→ Reply "Ready to build" (or with any changes) to proceed to Phase 5.**
