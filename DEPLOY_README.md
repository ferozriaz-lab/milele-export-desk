# Milele Motors Export Desk v2.0 Deployment Guide

**Date:** 1 January 2027
**Owner:** Milele Motors FZE Export Desk (JAFZA Dubai)
**Package Type:** 100% self-contained static website (zero build step, zero external CDNs, zero backend dependencies, 100% relative links ready for immediate corporate CNAME attachment)

---

## 1. Package Contents (6 Core Pages)

- `index.html`: Global Export Hub with 22-country 2027 Landed-Cost Calculator, Instant Indicative Proforma Invoice Generator (printable PDF quote sheet + 1-click WhatsApp/email dispatch), 2027 customs intelligence cards, live JAFZA Matrix FOB table, 6-language audio briefings, Your Direct JAFZA Desk (Nadia Mansour & Tariq Haddad), and 6-layer verification strip.
- `hilux-africa-export/index.html`: Brand-new 0 km Toyota Hilux GR Sport & 4x4 export corridor for Nigeria, Kenya, Benin, Ghana, DRC, and Tanzania.
- `rhd-land-cruiser-prado-export/index.html`: Factory RHD Land Cruiser 300, Prado 250, Nissan Patrol Y63, and Land Cruiser 79 corridor for Kenya, Tanzania, Sri Lanka, Zambia, Mozambique, UK, and New Zealand.
- `south-america-zofri-export/index.html`: Bilingual Spanish/English 0 km LHD corridor for ZOFRI Iquique, Venezuela, Paraguay, Argentina, Colombia, Bolivia, and Dominican Republic.
- `diplomatic-un-fleet-export/index.html`: Duty-free Diplomatic Mission, Embassy, UN & NGO tropicalized fleet desk (10 minutes from Dubai Humanitarian).
- `partners/index.html`: Certified Export Broker, Clearing Agent & Auto Creator Partner Program (USD 500 to USD 1,500 per funded vehicle) with live commission estimator.
- `assets/corridor.css`: Shared Milele Motors FZE design system for all corridor pages.
- `assets/nadia_mansour_648.jpg` & `assets/tariq_haddad_648.jpg`: Direct JAFZA Desk executive portraits.
- `assets/*.jpg` & `assets/audio/*.mp3`: Studio vehicle visuals and 6 native-language audio briefings.
- `robots.txt`, `llms.txt`, and `sitemap.xml`: Full search and discovery index aligned to `https://export.milele.com/`.

---

## 2. Attaching an Official Corporate Domain (1-Step CNAME)

Always present this microsite to buyers on an official Milele corporate domain such as `export.milele.com` or `export.milelemotors.com`.

1. In corporate DNS for `milele.com`, create a `CNAME` record for `export` pointing to the static hosting edge endpoint (Cloudflare Pages, Vercel, or GitHub Pages custom domain).
2. Add a single-line `CNAME` file containing `export.milele.com` at the repository root (or assign `export.milele.com` in Cloudflare Pages / Vercel custom domains) and enforce HTTPS.
3. All internal links, styles, images, and deep-links use relative paths and work immediately with zero code changes.

---

## 3. Verification Checklist

1. Confirm all 6 HTML pages plus `sitemap.xml`, `llms.txt`, and `robots.txt` return HTTP 200.
2. Verify the Instant Indicative Proforma Invoice Generator updates FOB/CIF totals live, prints cleanly on white paper via `window.print()`, and populates the WhatsApp link (`+971 54 497 7510`) and email link (`nadia.mansour@milele.com`).
3. Verify Your Direct JAFZA Desk portraits (`nadia_mansour_648.jpg`, `tariq_haddad_648.jpg`) and 1-click WhatsApp / `mailto:` buttons work across desktop and mobile.
4. Confirm zero broken links across all 5 corridor subpages and back-links into `#calculator` and `#proforma`.
