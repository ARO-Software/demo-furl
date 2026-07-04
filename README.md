# Furl · فورل — Demo Site

**Business:** Furl (فورل) — مطعم ومشاوٍ على الفحم / contemporary charcoal grill
**Category:** restaurant · Amman, Jordan
**pitch_type:** site
**Build date:** 2026-07-04
**Demo URL:** https://aro-software.github.io/demo-furl/

## Notes
- Arabic-first, RTL (`<html lang="ar" dir="rtl">`), mobile-first design.
- **No photos available** for this listing → typographic art direction: ember-on-char
  palette, generated Latin logotype ("Furl" in Fraunces), CSS-gradient signature-dish
  cards instead of empty image boxes. No external image URLs, no broken `<img>` tags.
- No phone / WhatsApp on this row → primary contact CTA is **الاتجاهات على الخريطة**
  (Directions) linking to the business's Google Maps listing; no dead `wa.me` links.
- Hours not provided → tasteful "مفتوح يوميًا" block with generic evening framing.
- Google Map embedded via iframe; directions button links to the Maps listing.
- Motion (scroll-reveal, hero ember drift, sticky condensing header, hover states) is
  wrapped in `@media (prefers-reduced-motion: no-preference)` with static fallbacks;
  transform/opacity only for 60fps. Static single-page, no backend, no trackers.

## Files
- `index.html` — markup (RTL, semantic sections)
- `styles.css` — mobile-first styles, art direction, responsive scale-up
- `script.js` — sticky header, mobile nav, IntersectionObserver reveals

Demo by ARO Solutions
