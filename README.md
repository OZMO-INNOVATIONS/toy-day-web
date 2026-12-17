# Toyday — Static HTML5 & CSS3 E-Commerce Front-End

**Tagline:** *Where every day is playtime.*
**Powered by:** Ozmo Innovations

An award-grade, zero-JavaScript e-commerce storefront built exclusively with semantic HTML5 and modern CSS3 (`:has()`, `:target`, `:checked`, CSS Grid, Flexbox, `scroll-snap`, `animation-timeline: view()`, `prefers-color-scheme: dark`, and `prefers-reduced-motion`).

---

## 1. Folder Structure

```text
.
├── index.html                 # Main 12-section storefront
├── shop.html                  # Full catalog with CSS-only category filters
├── about.html                 # Craftsmanship, safety testing & return policy
├── 404.html                   # Offline-friendly & 404 fallback page
├── favicon.svg                # Vector brand icon
├── _headers                   # Netlify & Cloudflare Pages caching/security rules
├── .htaccess                  # Apache caching, Brotli/Gzip, ETag & MIME types
├── vercel.json                # Vercel clean URLs, caching & security headers
├── .vercelignore              # Excludes non-runtime files from Vercel deploys
├── robots.txt                 # Crawler rules & sitemap reference
├── sitemap.xml                # Search engine sitemap
├── css/
│   ├── base.css               # Self-hosted @font-face, tokens, dark mode, reset
│   ├── components.css         # Sticky glass header, drawers, arch cards, :target modals
│   ├── sections.css           # All 12 storefront sections & scroll-reveal animations
│   ├── utilities.css          # 8px spacing helpers, aspect ratios, skip link
│   ├── style.min.css          # Combined minified stylesheet
│   └── style.5347b8.min.css   # Fingerprinted production CSS bundle
├── fonts/                     # Self-hosted, fingerprinted WOFF2 (Fredoka & DM Sans)
└── images/                    # Fingerprinted 400w–2000w AVIF, WebP, and JPG/PNG assets
```

---

## 2. Image Optimization Steps

Every `<picture>` element serves **AVIF -> WebP -> JPG/PNG** across four responsive widths (`400w`, `800w`, `1200w`, `2000w`) with explicit `width` and `height` attributes to eliminate Cumulative Layout Shift (`CLS < 0.05`).

Example commands to generate responsive variants from a master image (`hero.png` / `product.jpg`):

```bash
# 1. Resize into responsive widths (400, 800, 1200, 2000) using ImageMagick or vips
for w in 400 800 1200 2000; do
  magick source.jpg -resize "${w}x" -quality 84 "product-${w}.jpg"
  cwebp -q 82 "product-${w}.jpg" -o "product-${w}.webp"
  avifenc --min 20 --max 34 -s 4 "product-${w}.jpg" "product-${w}.avif"
done
```

For transparent hero cutouts (`hero-abacus-*.png/.webp/.avif`), keep the alpha channel intact by converting directly from a transparent PNG with `cwebp -q 85` and `avifenc`.

---

## 3. Caching & Performance Strategy

- **Immutable Fingerprinted Assets (`1 year`):**
  CSS (`css/style.<hash>.min.css`), self-hosted WOFF2 fonts (`/fonts/*`), and images (`/images/*`) carry content-hashed filenames and `Cache-Control: public, max-age=31536000, immutable`.
- **HTML Revalidation + Edge SWR:**
  `index.html`, `shop.html`, `about.html`, and `404.html` use `Cache-Control: public, max-age=0, s-maxage=3600, stale-while-revalidate=86400` so CDNs serve instantaneously while content updates propagate smoothly.
- **Zero Render-Blocking Requests:**
  Critical above-the-fold CSS is inlined in `<head>`, fonts and the hero cutout AVIF (`fetchpriority="high"`) are preloaded, and below-the-fold sections use `content-visibility: auto` plus `loading="lazy" decoding="async"` images.
- **Compression & Protocols:**
  `.htaccess` enables Brotli (`mod_brotli`), Gzip fallback (`mod_deflate`), and `FileETag MTime Size`. Netlify and Cloudflare Pages serve HTTP/2, HTTP/3 (QUIC), and Brotli automatically.

---

## 4. Deployment

- **Vercel:**
  - **Git Import:** Set Framework Preset to `Other`, leave Build Command empty, and set Output Directory to `.` (or root). `vercel.json` automatically configures `cleanUrls`, security headers, 1-year immutable caching on `/css/*`, `/fonts/*`, `/images/*`, and edge SWR on HTML.
  - **CLI:** Run `npx vercel --prod` from the project root.
- **Cloudflare Pages:** Connect the repository with build command *(none)* and output directory `.` — `_headers` and `404.html` apply automatically.
- **Netlify:** Drag-and-drop the folder or connect Git with publish directory `.` — `_headers` and `404.html` apply automatically.
- **GitHub Pages:** Enable Pages on the `main` branch root (`/`). Note: GitHub Pages does not read `_headers`; place behind Cloudflare if custom `Cache-Control` headers are required.
- **Apache:** Upload all files to `public_html/`; ensure `mod_headers`, `mod_expires`, and `mod_deflate` (or `mod_brotli`) are active for `.htaccess`.

---

## 5. Connecting Dynamic Commerce Later

Because this front-end is **100% pure HTML5 and CSS3**, dynamic placeholders are marked in HTML comments:
- **Cart & Checkout (`#cart-panel`, Add to Cart buttons):** Connect Shopify Buy Button / Cart API, Snipcart attributes, or Stripe Payment Links.
- **Search (`#search-panel`):** Wire the `<form action="shop.html">` to a static search index (Pagefind) or backend search endpoint.
- **Newsletter (`#newsletter`):** Set the `<form action="...">` endpoint to Mailchimp, Klaviyo, or Netlify Forms.
# toy-day-web
