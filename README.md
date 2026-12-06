# Pillot marketing site

Static marketing site for Pillot, built with Astro. Separate from the iOS app repo.

## Develop

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # outputs to dist/
npm run preview  # serve the built dist/
```

## Config

`src/config.ts` holds the App Store URL and the support address. The App Store
badge (`src/components/CtaSlot.astro`) sits in the footer; the header has a
"Get the app" button.

## Deploy (Cloudflare Pages)

Framework preset: Astro. Build command `npm run build`, output directory `dist`.
Point the project at the GitHub repo; add `pillot.app` as a custom domain.

## Assets

- Homepage walkthrough: `public/walkthrough/` (`*-art.webp` illustrations,
  `device-*.webp` app captures in device frames).
- OG image: `public/og.png` (1200x630). Apple touch icon: `public/apple-touch-icon.png`.
- App Store badge: `public/appstore-badge.svg` (official Apple artwork).
