# MileleFleet.com Deployment Guide

**Date:** 1 January 2027
**Owner:** Milele Motors FZE Export Desk (JAFZA Dubai)
**Package Type:** 100% self-contained static website (zero build step, zero external CDNs, zero backend dependencies)

---

## 1. Package Contents

Upload the entire `milelefleet_site/` folder as the web root:

- `index.html`: Complete landing page, 22-country 2027 landed-cost calculator, 2027 customs intelligence cards, live JAFZA Matrix FOB pricing table, 6-language audio player showcase, 6-layer verification strip, and embedded Schema.org JSON-LD.
- `robots.txt`: Search engine and AI crawler allowlist linking `sitemap.xml` and `/llms.txt`.
- `llms.txt`: Structured plain-text inventory and corridor index for search crawlers and procurement tools.
- `sitemap.xml`: XML sitemap referencing the homepage and `/llms.txt`.
- `assets/*.jpg`: Five compressed studio vehicle and export-desk visuals.
- `assets/audio/*.mp3`: Six native-language MP3 export briefings (EN Nigeria, EN Kenya, FR Benin, ES LatAm/ZOFRI, AR Iraq, RU CIS).

---

## 2. Option A: Cloudflare Pages (Recommended)

Cloudflare Pages gives global edge caching across Africa, South America, Asia, and MENA at zero hosting cost on static assets.

1. Open the Cloudflare Dashboard and select **Workers & Pages > Create > Pages > Direct Upload**.
2. Name the project `milelefleet` and drag the entire `milelefleet_site/` folder into the upload box.
3. Click **Deploy site**. Cloudflare publishes a preview URL within 30 seconds.
4. Open **Custom domains > Set up a custom domain**, enter `milelefleet.com`, and add `www.milelefleet.com` as a redirect to `milelefleet.com`.
5. In Cloudflare DNS for `milelefleet.com`, confirm the proxied CNAME record points `@` and `www` to `milelefleet.pages.dev`.
6. Under **SSL/TLS**, set encryption mode to **Full (strict)** and enable **Always Use HTTPS** and **Brotli**.

CLI alternative (from the parent directory):

```bash
npx wrangler pages deploy milelefleet_site --project-name=milelefleet
```

---

## 3. Option B: Vercel

1. Install or run the Vercel CLI from inside `milelefleet_site/`:

```bash
npx vercel --prod
```

2. Accept the default static root (no framework preset and no build command).
3. In the Vercel project settings, open **Domains**, add `milelefleet.com` and `www.milelefleet.com`, and apply the shown `A` (`76.76.21.21`) and `CNAME` (`cname.vercel-dns.com`) DNS records.

---

## 4. Option C: Standard Static Web Server (Nginx / Apache / S3 + CloudFront)

1. Copy all contents of `milelefleet_site/` into your web root (for example, `/var/www/milelefleet.com/`).
2. Ensure files are world-readable (`chmod -R a+rX /var/www/milelefleet.com`).
3. Confirm these response headers and MIME types are active:
   - `.html` served as `text/html; charset=utf-8` with `Cache-Control: public, max-age=300`
   - `.txt` (`robots.txt`, `llms.txt`) served as `text/plain; charset=utf-8` with `Cache-Control: public, max-age=3600`
   - `.xml` served as `application/xml; charset=utf-8`
   - `.jpg` served as `image/jpeg` and `.mp3` served as `audio/mpeg` with `Cache-Control: public, max-age=2592000` and HTTP byte-range requests (`Accept-Ranges: bytes`) enabled so mobile audio scrubbing works smoothly.
4. Set standard security headers: `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`.

---

## 5. Post-Deployment 5-Point Verification

Run these checks within 5 minutes of DNS propagation:

1. Open `https://milelefleet.com/` on mobile and desktop. Confirm the hero image loads crisp and all 5 gallery visuals display with zero broken images.
2. Test the calculator: select **Kenya (RHD)** and confirm LHD vehicles lock automatically; select **Nigeria (LHD)** and verify the 4 Jan 2027 B'Odogwu eBL alert; toggle **NGO / Diplomatic / ZOFRI Tax-Exempt** and confirm duties drop to USD 0.00.
3. Tap **Get Official VIN Proforma on WhatsApp** and confirm it opens WhatsApp addressed to `+971 54 497 7510` with the itemized model, FOB, CIF, and landed cost pre-filled.
4. Play all 6 audio briefings (`EN`, `FR`, `ES`, `AR`, `RU`) and verify smooth playback and single-track pause behavior.
5. Check `https://milelefleet.com/robots.txt`, `https://milelefleet.com/llms.txt`, and `https://milelefleet.com/sitemap.xml` all return HTTP 200.

---

## 6. Ongoing Price and Inventory Updates

- Matrix FOB prices and yard counts in `index.html` sit inside two structured JavaScript arrays (`vehicles` and `matrixStock`) plus the `<script type="application/ld+json">` block in `<head>`.
- Official WhatsApp routing is controlled by one constant (`WHATSAPP_NUMBER = "971544977510"`).
- Refresh `llms.txt` and `index.html` whenever weekly JAFZA Matrix stock or FX rates change materially.
