# Madhav & Cheshta — Wedding Invitation (static site)

## Files
index.html            – whole site (HTML + CSS + JS inline). Edit CONFIG at the bottom script; events live in the #schedule HTML (data-* attributes).
assets/hero.jpg       – hero background + desktop portrait (860x1280)
assets/hero-sm.jpg    – gallery thumbnail of hero
assets/photo-01..08.jpg     – gallery full-size (lightbox)
assets/photo-01..08-sm.jpg  – gallery thumbnails (lazy-loaded)
assets/og-preview.jpg – 1200x630 social preview image
All photos resized and stripped of EXIF/location metadata.

## Preview locally
cd site && python3 -m http.server 8080   → open http://localhost:8080
(Opening index.html directly also works; share/copy needs https or localhost.)

## Deploy (any static host: Netlify drop, Vercel, GitHub Pages, Cloudflare Pages, cPanel)
Upload index.html + assets/ as-is. Then:
1. Set CONFIG.siteUrl to the public URL.
2. Set <meta property="og:url"> and make og:image absolute: https://YOUR-DOMAIN/assets/og-preview.jpg
3. robots noindex is on: it only hides the page from search engines; anyone with the link can view it.
