# AKARA MEDIA — Creative Studio Portfolio

A responsive React + Vite portfolio concept for Akara Media. The design uses the supplied burgundy logo, warm ivory / wine palette, editorial typography, GSAP ScrollTrigger reveals, Framer Motion character movement and modal transitions.

## Run locally

```bash
npm install
npm run dev
```

## Production build

```bash
npm run build
npm run preview
```

## Before publishing

1. Replace the two founder portrait placeholders and editable Founder One / Founder Two content in `src/main.jsx`.
2. Replace concept portfolio images and copy with approved real work. The current project gallery is explicitly labelled as concept placeholders.
3. Replace `hello@akar.media` with the agency's real email.
4. Replace the WhatsApp number in the `wa.me` link with the agency's number (international format, digits only).
5. Replace the Instagram link with the official account URL.
6. Add any actual client case studies, testimonials and approved project credits.

The enquiry form opens the visitor's email application with a prefilled message. It does not store submissions. Connect a form backend (for example Formspree, Web3Forms or your own API) before launch if you want submissions collected online.

## Notes
- The site uses remote Unsplash image URLs for concept imagery; replace with licensed brand photography before public launch.
- The provided logo image is placed in `src/assets/akara-logo.png`.
- Animations respect `prefers-reduced-motion`.
