# Indexing & SEO/GEO Checklist — Mahesh Consultancy Services

Live site: https://maheshconsultancy.appkits.in/
Host: Vercel (static hosting — `robots.txt`, `sitemap.xml`, `llms.txt` and `og-image.png` will be served from this repository).

## What was fixed in this repository

- **Canonical URL corrected.** It previously pointed to `https://www.maheshconsultancy.in/`, a domain that does not resolve (DNS not found). Google was therefore told the "real" page was unreachable. It now points to the live URL.
- **`og:url`, Open Graph and Twitter/X cards added**, including a 1200×630 share image (`og-image.png`).
- **`robots.txt` added** — allows Google, Bing and AI/answer-engine crawlers, and declares the sitemap.
- **`sitemap.xml` added** with the homepage and share image.
- **`llms.txt` added** — a plain-language, machine-readable summary for AI search and answer engines (GEO).
- **Structured data expanded** — `AccountingService`, `WebSite`, `WebPage`, `ImageObject` and `FAQPage`, with address, geo coordinates, contact point, service catalog and practice-division descriptions.
- **Local SEO signals strengthened** — `geo.position`, `ICBM`, `geo.region`, `geo.placename`, service-area text, and Hyderabad/Telangana keywords in the title and description.
- **`noindex` verified absent** — the live page uses `index, follow`.
- **Performance hints added** — preconnect/dns-prefetch for the Tailwind, Font Awesome and Google Fonts CDNs.
- **`lang="en-IN"`** and hreflang tags for India.
- **Visible "Last updated" date** and copyright line.

## Deploy, then verify these URLs return `200`

After pushing to GitHub (and Vercel finishes deploying), open each:

- https://maheshconsultancy.appkits.in/robots.txt
- https://maheshconsultancy.appkits.in/sitemap.xml
- https://maheshconsultancy.appkits.in/llms.txt
- https://maheshconsultancy.appkits.in/og-image.png

Also confirm the page source contains:

```html
<link rel="canonical" href="https://maheshconsultancy.appkits.in/">
<meta name="robots" content="index, follow, ...">
```

## Step 1 — Google Search Console (the site will not be indexed quickly without this)

1. Go to https://search.google.com/search-console and sign in.
2. Add a **URL-prefix** property: `https://maheshconsultancy.appkits.in/`
   - Add the **domain** property `maheshconsultancy.appkits.in` only if you can create the DNS TXT record for `appkits.in`; you probably cannot, so use URL-prefix.
3. Verify with the **HTML tag** method. Search Console gives you a tag like:
   `<meta name="google-site-verification" content="abc123...">`
   Paste it into `index.html` at the commented placeholder near the canonical tag, redeploy, then click Verify.
4. Open **Sitemaps**, enter `sitemap.xml`, and submit.
5. Open **URL Inspection**, paste the homepage URL, and click **Request Indexing**.
6. Repeat "Request Indexing" after any major content change.

## Step 2 — Bing Webmaster Tools

1. Go to https://www.bing.com/webmasters.
2. Add the site (or use **Import from Google Search Console**).
3. Submit `https://maheshconsultancy.appkits.in/sitemap.xml`.

Bing also feeds DuckDuckGo and some AI answer engines.

**IndexNow (already set up):** the repository contains a verification key file (`6aae0042d7dad19a2c46e207a94deab5.txt`) and the homepage was submitted to `api.indexnow.org`. To resubmit after future content changes, run:

```bash
curl -s -X POST https://api.indexnow.org/indexnow \
  -H "Content-Type: application/json" \
  -d '{
    "host": "maheshconsultancy.appkits.in",
    "key": "6aae0042d7dad19a2c46e207a94deab5",
    "keyLocation": "https://maheshconsultancy.appkits.in/6aae0042d7dad19a2c46e207a94deab5.txt",
    "urlList": ["https://maheshconsultancy.appkits.in/"]
  }'
```

IndexNow notifies Bing, Yandex, Seznam and Naver. Google does not participate in IndexNow — use Search Console for Google.

## Step 3 — Google Business Profile (highest-impact local SEO step)

This matters more than on-page tweaks for searches like "accountant in Hyderabad".

- Create/claim a Business Profile at https://business.google.com.
- Category: **Accountant** / **Tax consultant** / **Bookkeeping service** (choose the closest primary category).
- Use the exact same name, phone and website everywhere: **Mahesh Consultancy Services**, **+91 9133095062**, **https://maheshconsultancy.appkits.in/**.
- Add the full street address if the practice has a client-facing office. Local rankings rely on a real, verifiable address.
- Add service areas: Hyderabad, Secunderabad, Cyberabad, Telangana.
- Upload the logo, the `og-image.png` visual, office photos and team photos.
- Add services with descriptions and prices/ranges if appropriate.
- Ask happy clients for Google reviews (reviews are a major local ranking factor).
- Post updates at least monthly (deadlines, Budget changes, GST reminders).

## Step 4 — Citations and backlinks

Create consistent listings linking to the site. Use the exact same name, address and phone:

- LinkedIn company page and Y. Uma Mahesh's personal profile
- Justdial, Sulekha, IndiaMART, TradeIndia
- Google Business Profile (above)
- Facebook / Instagram / X business pages
- Local chambers of commerce, CA/accountant associations, startup communities
- Client websites ("accounting partner" footer link, with permission)

Even 5–10 real citations make a noticeable difference for a new subdomain.

## Step 5 — Content that can rank for non-brand searches

One page can rank for the brand name, but competitive terms ("GST consultant Hyderabad", "ITR filing Hyderabad") usually need dedicated pages. Recommended additions, each with its own title/description/schema:

- `/income-tax-return-filing-hyderabad`
- `/gst-registration-consultant-hyderabad`
- `/company-registration-hyderabad`
- `/bookkeeping-services-hyderabad`
- `/payroll-epf-esic-services`
- A short "About Y. Uma Mahesh" page with credentials and experience
- A blog/knowledge section for deadline updates and Budget summaries

Keep the single-page app as the hub and link to these pages.

## Step 6 — Technical performance (optional but recommended)

- The site loads Tailwind from `cdn.tailwindcss.com`, which is not intended for production and adds render-blocking JavaScript. For best Core Web Vitals, compile Tailwind to a static CSS file and remove the CDN script.
- Self-host the Google Fonts (Inter, Plus Jakarta Sans) to remove third-party requests.
- Add real images (office, practitioner, team) with descriptive `alt` text and explicit width/height.
- Re-run https://pagespeed.web.dev/ after deploying.

## Step 7 — Custom domain (strongly recommended long-term)

The canonical currently uses the `appkits.in` subdomain because that is the only live address. If you own or buy `maheshconsultancy.in`:

1. Connect it to the same Vercel project.
2. Update the canonical, `og:url`, `og:image`, `twitter:image`, sitemap and `llms.txt` to the custom domain.
3. Add a 301 redirect from `maheshconsultancy.appkits.in` to the custom domain.
4. Submit the new domain in Search Console and keep the old property verified during the transition.
5. Do **not** run both domains with identical canonical-less content.

A branded domain builds more trust and is less likely to be affected by platform-level reputation issues.

## Step 8 — Monitor

- Search Console → **Pages / Indexing**: confirm the homepage moves from "Discovered" to "Indexed".
- Search Console → **Enhancements**: check FAQ and local business rich results.
- Test schema at https://validator.schema.org/ and https://search.google.com/test/rich-results.
- Check `site:maheshconsultancy.appkits.in` in Google every few days.
- Use **Bing URL Submission** and **IndexNow** later if you add pages.

## Realistic expectations

- **Brand searches** ("Mahesh Consultancy Services Hyderabad"): usually indexed within days to a few weeks after requesting indexing, provided the URLs above return 200.
- **Generic local searches** ("accountant near me", "GST consultant Hyderabad"): these are competitive and depend mostly on Google Business Profile, reviews, citations and dedicated content. On-page SEO alone cannot guarantee top rankings.
- No one can guarantee a #1 ranking. Avoid "guaranteed SEO" services.
