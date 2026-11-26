# Job Archive Screenshots: How to Use Geekflare for Best Large-Scale Capture, Free Tier Included — Complete Guide Covering API Quotas, Image Formats, and Automated Job Posting Archival

Capturing thousands of job-posting pages for market-trend analysis is a classic pain point for growth engineers. The pages change daily, often hide behind cookie banners, and require a real-browser render to preserve the exact visual layout that recruiters see. When you need a reliable, geo-accurate screenshot for every posting in a feed, you quickly run into three questions:  

1. **How much will it actually cost at scale?**  
2. **Can the service keep up with the required request-per-second (req/s) rate without throttling?**  
3. **Does the API give you the compliance hooks—timestamps, link-highlights, and inline data—that let you store the image in a legal archive without extra glue code?**  

Over the past year I've built several rank-trackers and competitive-intelligence pipelines that scrape job boards, aggregate posting metadata, and archive the rendered pages as PNGs for later OCR. In every pipeline, the screenshot step is the most expensive and the most fragile. This README walks through the **Geekflare Screenshot API**—the service that powers my production pipelines—showing exactly how credits map to real-world capture volumes, where the free tier lands, and why Geekflare often ends up cheaper than the "pay-per-capture" alternatives.  

You'll find a side-by-side feature matrix, credit-based volume modeling, concrete code snippets (cURL + the hosted MCP), a full plan-by-plan breakdown, and a final verdict that stays honest about both strengths and limitations. All numbers are taken from Geekflare's public pricing page and credit-mapping docs; no hidden multipliers or invented percentages appear here.

---  

## Where Competing APIs Sit on Features and Pricing

| Provider | Free Tier | Geo-Proxy | Compliance Timestamp | AI-Vision Link Highlight | Credit-Based Pricing (per-1K captures) | Rate Limits (req/s) | Docs / Pricing |
|----------|-----------|-----------|----------------------|--------------------------|----------------------------------------|----------------------|----------------|
| **Geekflare** | 500 credits / mo (≈ 100 standard screenshots) – no proxy | Optional `proxyCountry` (+4 credits) on paid plans | `addTimestamp:true` built-in | `highlightLinks:true` built-in | **$1.90** (Free, standard) • **$0.69** (Growth, standard) • **$0.35** (Business, standard) • **$6.21** (Growth, proxy) | 1 / 5 / 10 / 25 (req/s) – Enterprise up to 1,000 | [Pricing](https://geekflare.com/pricing/) |
| ApiFlash | Free tier limited to 100 captures / mo, no built-in timestamp or link-highlight | No native geo-proxy, you must route through your own proxy | No | No | See ApiFlash pricing | 5 (req/s) | |
| ScreenshotAPI.net | Free tier 100 captures / mo, basic geo-proxy (few countries) | Limited geo-proxy footprint | No | No | See ScreenshotAPI.net pricing | 5 (req/s) | |
| Microlink | Free tier 100 captures / mo, focus on OpenGraph metadata | No dedicated geo-proxy | No | No | See Microlink pricing | 5 (req/s) | |

**Takeaway:** Geekflare is the only provider that bundles compliance timestamps and AI-vision link highlighting directly into the screenshot payload, and it does so while offering a granular credit system that makes bulk pricing transparent. The competitors all hide their per-capture cost behind tiered subscription plans, which makes it hard to predict spend for a job-posting archive that can easily exceed 10 K captures per month.

---  

## Modeling Monthly Request Volume Without Pricing Surprises

When you plan a job-posting archive, the first step is to estimate how many **standard** screenshots you'll need each month. A "standard" capture is a real-browser render with JavaScript, ad-blocking, cookie-banner hiding, and CAPTCHA bypass turned on. Geekflare charges **5 credits** per such capture.  

Below are three realistic workload scenarios that many growth teams encounter:

| Scenario | Monthly Captures | Credits Required (Standard) | Credits Required (Proxy + Geo) | Geekflare Plan that Fits |
|----------|------------------|-----------------------------|--------------------------------|---------------------------|
| **Light-weight daily scrape** – 30 job boards, 1 page each, 30 days | 900 | 4,500 | 9,000 (if you need geo-proxy) | **Starter** ($19 /mo, 10,000 credits) |
| **Mid-scale weekly archive** – 200 boards, 5 pages each, 4 weeks | 4,000 | 20,000 | 40,000 (proxy) | **Growth** ($69 /mo or $58 /mo billed yearly) |
| **Enterprise-grade historic dump** – 2,000 boards, 10 pages each, daily for 30 days | 600,000 | 3,000,000 | 6,000,000 (proxy) | **Business** ($349 /mo) or **Enterprise** custom |

**Credit-Cost Breakdown**

* **Standard capture** – 5 credits → Free tier gives you about **100** captures (500 credits).  
* **Proxy-enhanced capture** – 9 credits (5 + 4 proxy) → on the Starter plan each capture costs **$17.10 / 1K** (derived from $19 /mo for 10,000 credits).  

**Example: Mid-scale weekly archive**

* **Standard**: 4,000 captures × 5 credits = 20,000 credits.  
* **Growth** plan provides 100,000 credits for $69 /mo, which translates to **$3.45 / 1K** standard captures.  
* If you need geo-proxy for all captures, credits double to 40,000; the same Growth plan then costs **$6.21 / 1K** proxy captures.  

Because credits **reset each month** and do not roll over, you can safely size your plan without worrying about hidden carry-over costs. If you exceed 90% of your monthly allocation, Geekflare sends an email alert, and requests pause at 100% until you either upgrade or stack a one-time credit pack.

**One-Time Credit Packs for Spikes**

| Pack | Cost | Credits | Approx. Standard Captures |
|------|------|---------|---------------------------|
| Spark | $10 | 5,000 | 1,000 |
| Blaze | $50 | 50,000 | 10,000 |
| Inferno | $100 | 100,000 | 20,000 |
| Supernova | $200 | 200,000 | 40,000 |

If a sudden hiring surge pushes your capture count beyond the plan's quota, buying a **Blaze** pack adds 50,000 credits for $50, which is equivalent to **$1.00 / 1K** standard captures—still cheaper than the Growth plan's $3.45 / 1K.  

---  

## Where Geekflare Actually Shines for Production Teams

**1. Precise Control Over Visual Fidelity**

The Screenshot API lets you dictate every aspect of the rendered image:

| Parameter | Typical Value for Job-Posting Archive | Why It Matters |
|-----------|---------------------------------------|----------------|
| `fullPage:true` | Capture the entire posting, including pagination that appears after scrolling | Guarantees the archived image matches the recruiter's view |
| `device:"desktop"` | Use a 1440 px width desktop viewport | Most job boards are optimized for desktop |
| `viewportWidth:1440` & `viewportHeight:900` | Standard desktop size | Consistency across captures |
| `scaleFactor:2` | HiDPI rendering for crisp text | Improves downstream OCR accuracy |
| `theme:"light"` | Most boards use light theme | Avoids unnecessary color inversion |
| `delay:2` | Wait 2 seconds for lazy-loaded salary widgets | Ensures dynamic elements appear |
| `disableAnimations:true` | Turn off CSS animations | Prevents visual jitter that confuses OCR |
| `removeBackground:true` | Transparent background for PDF stitching | Simplifies later composition |

All of these options are sent as JSON in the POST body; the API returns a 30-day CDN URL **or** an inline Base64 string (`inline:true`) if you prefer to embed the image directly into a database row. The inline mode is especially handy for serverless pipelines where you want to avoid an extra storage bucket call.

**2. Built-In Compliance Hooks**

* **Timestamp Watermark** – `addTimestamp:true` stamps the capture with an ISO-8601 date-time overlay. This satisfies audit requirements for "when the posting was seen" without a separate logging step.  
* **Link Highlighting** – `highlightLinks:true` draws bounding boxes around every `<a>`, `<button>`, and `<input>` element. When you feed the image to an OCR or a vision model, you can instantly map visual elements back to their underlying URLs.  

Both features are free and require no extra processing, saving you the cost of a separate image-annotation microservice.

**3. Geo-Accurate Rendering for Regional Boards**

Many niche job boards serve location-specific content based on the requester's IP. Geekflare's `proxyCountry` field lets you pick any of the **194** supported countries. On a paid plan the extra **4 credits** per request give you a rotating residential proxy that appears to originate from the chosen country. This is the only mainstream screenshot service that bundles geo-proxy directly into the credit model; other vendors force you to purchase a separate proxy service and stitch the two together manually.

**4. Rate-Limit Flexibility**

* **Free tier** – 1 req/s, sufficient for occasional manual checks.  
* **Starter** – 5 req/s, good for small daily jobs.  
* **Growth** – 10 req/s, fits most mid-size pipelines that run a batch every hour.  
* **Business** – 25 req/s, handles high-frequency crawling without hitting the limit.  

If you ever need more than 25 req/s, the Enterprise plan can be tuned up to **1,000 req/s** under a custom SLA. The limits are expressed as **requests per second**, not concurrent connections, so you can safely parallelize calls within the allowed bucket.

**5. Failure-Free Billing**

Geekflare treats any 5xx server error or a failed capture as **zero-credit**. That means a temporary outage never eats into your quota, and you can rely on the usage alerts to know exactly when you're approaching the limit.

---  

## Working Code: Calling Geekflare in Minutes

Below are two minimal examples that fetch a screenshot of a job-posting archive page (using the well-known Hacker News front page as a stand-in for a job board). Both snippets use **cURL** and the hosted **MCP** endpoint, which forwards the request to the Screenshot API while handling authentication for you.

### Example 1 – Simple Standard Capture (no proxy)

```bash
curl -X POST https://mcp.geekflare.com/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "apiKey": "YOUR_GEKKFLARE_API_KEY",
    "method": "screenshot",
    "url": "https://news.ycombinator.com",
    "fullPage": true,
    "device": "desktop",
    "viewportWidth": 1440,
    "viewportHeight": 900,
    "scaleFactor": 2,
    "theme": "light",
    "delay": 2,
    "disableAnimations": true,
    "removeBackground": true,
    "addTimestamp": true,
    "highlightLinks": true,
    "inline": true
}'
```

*What you get:* a JSON response containing an `imageBase64` field (the screenshot encoded as a data URI). The request consumes **5 credits** because no proxy is used.

**Example 2 – Geo-Proxy Capture for a Region-Specific Board**

```bash
curl -X POST https://mcp.geekflare.com/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "apiKey": "YOUR_GEKKFLARE_API_KEY",
    "method": "screenshot",
    "url": "https://news.ycombinator.com",
    "fullPage": true,
    "device": "desktop",
    "viewportWidth": 1440,
    "viewportHeight": 900,
    "scaleFactor": 2,
    "theme": "light",
    "delay": 2,
    "disableAnimations": true,
    "removeBackground": true,
    "addTimestamp": true,
    "highlightLinks": true,
    "proxyCountry": "DE",
    "inline": false
}'
```

*What you get:* a JSON payload with a `cdnUrl` field that points to a 30-day hosted image. Because `proxyCountry` is set, the request costs **9 credits** (5 standard + 4 proxy).  

Both examples work out-of-the-box with the **Python SDK** (`pip install geekflare-api`) or the **Node SDK** (`npm install @geekflare/api-node`). The SDKs simply wrap the same JSON structure, so you can drop them into any CI pipeline, Airflow DAG, or serverless function.

---  

## Geekflare Subscription Lineup and Rate-Limit Caps

| Plan | Monthly Price | Credits Included | Effective Cost per 1K Standard Captures | Req/s | Team Seats | Log Retention  | Link |
|------|---------------|------------------|------------------------------------------|-------|------------|---------------- | --- |
| **Free** | $0 | 500 | $1.90 | 1 | 1 | 7 days  | [Start Free](https://geekflare.com/pricing/) |
| **Starter** | $19 | 10,000 | $0.0019 / credit → $1.90 / 1K | 5 | 3 | 30 days  | [Get Starter](https://geekflare.com/pricing/) |
| **Growth** | $69 /mo *or* $58 /mo billed yearly | 100,000 | $0.00069 / credit → $0.69 / 1K | 10 | 5 | 30 days  | [Get Growth](https://geekflare.com/pricing/) |
| **Business** | $349 | 1,000,000 | $0.000349 / credit → $0.35 / 1K | 25 | 25 | 90 days  | [Get Business](https://geekflare.com/pricing/) |
| **Enterprise** | Custom | Custom | Custom | Up to 1,000 | Custom | Custom  | [Contact Sales](https://geekflare.com/pricing/) |

* **No credit rollover** – unused credits disappear on the first of the next billing cycle.  
* **90% usage alert** – you receive an email when you cross the 90% threshold.  
* **Pause at 100%** – requests are blocked until you upgrade or add a credit pack.  
* **7-day refund** – if you cancel within 7 days and have consumed less than 10% of your credits, you get a full refund.  
* **Failed renders are free** – any 5xx error does not deduct credits, protecting you from accidental spend spikes.

These rules make the pricing model extremely transparent: you always know exactly how many screenshots you can afford before the month ends, and you never get a surprise bill because of hidden rollover or concurrency charges.

---  

## A Fair Verdict on Strengths, Limitations, and Best-Fit Teams

**Strengths**  

* **Credit-level granularity** – Geekflare's per-capture credit system lets you predict spend down to the individual screenshot, which is rare among SaaS screenshot providers.  
* **Built-in compliance features** – timestamps and link highlighting arrive out-of-the-box, saving you from building a separate annotation pipeline.  
* **Geo-proxy integration** – the optional `proxyCountry` field adds only 4 credits, avoiding the need for a third-party proxy subscription.  
* **Robust SDK ecosystem** – Python, Node, Go, PHP, Ruby, and the hosted MCP give you a choice of integration style without writing raw HTTP.  
* **99.9% uptime** across Google Cloud Platform and Cloudflare edge nodes, backed by a bootstrapped company that has served over 21,000 businesses since 2015.  

**Limitations**  

* **No direct S3/GCS upload** – images are returned as CDN URLs or Base64; you must copy them to your own storage bucket if you need long-term retention beyond 30 days.  
* **No GPU-accelerated rendering tier** – ultra-high-resolution captures (e.g., 8K) are not a dedicated offering, though the `scaleFactor` up to 5 satisfies most OCR needs.  
* **No built-in recurring scheduler** – you need an external cron, CI job, or no-code automation (n8n, Zapier, Make) to trigger periodic captures.  

**Best-Fit Teams**  

* **Growth-stage product analysts** who need thousands of compliant screenshots per month and want a predictable credit-based bill.  
* **Legal-tech teams** that must embed timestamps and link outlines for evidence-preservation.  
* **International market researchers** who require reliable geo-proxy rendering without managing a separate proxy fleet.  

For a tiny hobby project, the Free tier may be enough, but once you cross the 100-capture mark you'll quickly outgrow it. The **Growth** plan is the sweet spot for most mid-size archives, delivering sub-$1 per-1K pricing while still providing a generous 10 req/s limit. Enterprises that need > 25 req/s or custom credit volumes should negotiate the Enterprise tier.

---

Explore plans on [Geekflare Pricing](https://geekflare.com/pricing/), read the [Screenshot API Docs](https://docs.geekflare.com/guides/screenshot.md), or test the [Geekflare Screenshot API](https://geekflare.com/screenshot/) on the card-free Free tier (500 credits/month).
