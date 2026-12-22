# APILayer Pricing: What Every Plan Actually Costs, What the Free Tier Includes, and How to Pick the Right Tier

A quick heads-up before anything else: the links in this article are affiliate links, which means I earn a commission if you subscribe through them. That's exactly why I've written the kind of page I'd want to read before pulling out a credit card — full prices, the fine print on overages and refunds, and the situations where APILayer is the wrong pick. Check any number here against the official pages and you'll find it holds up.

## The one-sentence answer

There is no single "APILayer price." APILayer is a suite of around two dozen separate data APIs — exchange rates, stock market data, news, IP geolocation, flight tracking, email validation, geocoding and more — and each product has its own tier ladder and its own bill. One account and one dashboard cover everything, but you subscribe per product. Every product also has the same starting point: a free plan with 100 requests a month and no credit card required.

So the real question isn't "what does APILayer cost" — it's "what does the product I need cost." Here are the four flagship products with their current published tiers.

## Every plan, side by side

All prices are monthly billing. Annual billing saves up to 15% (yearly totals covered below).

| Plan | Exchange Rate API | IPstack | Marketstack | Mediastack |
| --- | --- | --- | --- | --- |
| Free | $0 · 100 req/mo | $0 · 100 req/mo | $0 · 100 req/mo | $0 · 100 req/mo |
| Entry tier | $14.99 · 10,000 | $12.99 · 50,000 | $9.99 · 10,000 | $24.99 · 10,000 |
| Professional | $59.99 · 100,000 | $59.99 · 500,000 | $49.99 · 100,000 | $99.99 · 50,000 |
| Top tier | $99.99 · 500,000 | $99.99 · 2,000,000 | $149.99 · 500,000 | $249.99 · 250,000 |

Two things to notice before you pick a column:

- The tier names aren't standardized. Exchange Rate calls its entry tier "Starter," IPstack and Marketstack call theirs "Basic," and the same name carries different request caps on different products. IPstack's Basic gets you 50,000 requests; Marketstack's Basic gets 10,000.
- The cheapest published entry tier in the whole catalog is Marketstack Basic at $9.99/month, and the most expensive top tier checked across these products is Mediastack Enterprise at $249.99/month.

👉 [APILayer](https://apilayer.com?fpr=li-5f6bd9) — browse the full catalog and grab a free key for any product

If you already know the product you need, jump straight to its tier table:

- 👉 [Exchange Rate API plans](https://apilayer.com/products/exchangerate?fpr=li-5f6bd9) — 170+ currencies, real-time and historical rates
- 👉 [IPstack plans](https://apilayer.com/products/ipstack?fpr=li-5f6bd9) — IP geolocation with security signals
- 👉 [Marketstack plans](https://apilayer.com/products/marketstack?fpr=li-5f6bd9) — stock market data across 70+ exchanges
- 👉 [Mediastack plans](https://apilayer.com/products/mediastack?fpr=li-5f6bd9) — news from 7,500+ sources in 50+ countries

## What the tiers actually buy you, per product

The request caps are only half the story. On several products, real features gate at specific tiers, and buying the wrong tier is the most common way to overpay.

**Exchange Rate API.** The free plan gives you hourly rates, historical data, and SSL encryption, but no base-currency switching, no conversion endpoint, and no commercial use — those arrive at Starter ($14.99/mo). Professional ($59.99/mo) is where the update frequency jumps from hourly to every 10 minutes and the time-series endpoint unlocks. Enterprise ($99.99/mo) pushes updates to every 60 seconds. If your app shows exchange rates to users, hourly updates on the free tier may be all you need to test; for a live product you're almost certainly on Starter or higher anyway, since that's also where commercial use begins.

**IPstack.** Basic ($12.99/mo) adds the currency and timezone modules with standard support. Professional ($59.99/mo) is a pure volume step — notably, the security module that flags VPNs, proxies, and threat indicators is still off. If you're buying IPstack for fraud detection rather than plain geolocation, Professional+ ($99.99/mo) is the actual entry point. That's the single most important line in this section: geolocation buyers can stop at Professional, fraud-signal buyers need Professional+.

**Marketstack.** The historical depth column moves with the tier: free covers 1 year of history, Basic ($9.99/mo) covers 10 years, Professional ($49.99/mo) and above cover 15+ years. Intraday US data starts at Professional, real-time stock prices only ship at Business ($149.99/mo), and commercial use rights only arrive at Enterprise (by quote). If you're building anything commercial on top of market data, budget for Enterprise — that's confirmed in the product's own FAQ.

**Mediastack.** The free plan serves delayed news data only. Live news, historical articles, and commercial use all start at Starter ($24.99/mo). Professional ($99.99/mo) and Enterprise ($249.99/mo) are volume steps with the same feature set.

## Overage billing: what happens when you hit the cap

APILayer doesn't hard-cut you at your monthly quota. Once you cross 100%, overage fees kick in so your app keeps running, and you get automatic notifications at 75%, 90%, and 100% of your quota by email and on the dashboard. Per-request overage prices are published per plan:

| Product | Entry tier | Professional | Top tier |
| --- | --- | --- | --- |
| Exchange Rate API | $0.005996/req (up to 20,000 extra) | $0.0023996/req (up to 200,000 extra) | $0.00079992/req (up to 1,000,000 extra) |
| Mediastack | $0.009996/req (up to 20,000 extra) | $0.0079992/req (up to 100,000 extra) | $0.00399984/req (up to 500,000 extra) |

To make that concrete: a Mediastack Starter subscriber who burns through 10,000 extra requests would see a $99.96 overage charge on top of the $24.99 base — five times the subscription. The per-request cost drops sharply as you climb tiers, which is the whole logic of the ladder: if you're regularly paying overages, the next tier up usually costs less than the overages do. Watch the dashboard usage stats rather than waiting for the billing surprise.

## Annual billing and the yearly math

Every product page carries a monthly/yearly toggle with a "save up to 15%" label. For the Exchange Rate product, the published yearly totals are $161.99 (Starter), $629.99 (Professional), and $1,019.99 (top tier) — roughly two months free versus monthly billing. Marketstack's yearly equivalents are $8.99, $43.99, and $127.99 per month billed annually.

One caution before you click yearly, which leads into the next section.

## Read this before you pay

APILayer's Trustpilot score sits at 1.7 out of 5 (64 reviews as of late 2026), and the complaints cluster around a specific theme: subscriptions and refunds. Reviewers report trouble cancelling and describe the paid subscriptions as non-refundable once charged. That matches the Marketplace Terms of Use, which enforce a strict non-refundable policy on paid plans. On the positive side of the ledger, G2 reviewers consistently praise how fast and developer-friendly the integration itself is, while the recurring criticisms are that paid plans feel expensive for small projects and that some currency and IP endpoints have shown occasional latency.

The practical takeaway isn't "avoid APILayer" — it's "structure your purchase so the refund policy never matters to you":

1. Start on the free tier. 100 requests a month, no credit card, and it doesn't expire. Validate that the data quality and latency are acceptable for your use case before any money changes hands.
2. Pick monthly billing for your first paid month, even if you intend to go annual eventually. Monthly is how you exit cheaply if something doesn't fit.
3. Only switch to annual once you've had at least one clean month on the paid tier. That's the point where the 15% saving is actual money saved instead of money at risk.
4. Note where you'd cancel — it's in your account dashboard — before you need to know.

## APILayer vs. RapidAPI on price

These two get compared constantly and they're solving different problems. APILayer charges a flat monthly subscription with request caps per product; your maximum monthly spend per product is the top tier, full stop. RapidAPI is a marketplace where each third-party provider sets its own metered per-call pricing, and cost scales with usage.

If your priority is a predictable, budgetable line item, APILayer's model is easier to plan around. If you need one specific niche API that only exists on RapidAPI's marketplace, no subscription structure on APILayer will fix that — go where the API is. If your usage is wildly spiky, metered billing can sometimes work out cheaper than a subscription tier sized for your peak, though you lose the cost ceiling.

## Who APILayer pricing fits — and who should pass

It fits if you're building a product around one or two of their data types (FX rates, news, market data, geolocation), you want a fixed monthly cost, and your traffic fits inside a published cap. A typical working setup looks like a free tier for development, then a single $9.99–$24.99 entry subscription on one product once you go live.

It's the wrong fit if you need burst capacity far beyond the caps (overages max out at defined limits), if you want commercial rights on market data below the Enterprise tier, or if your budget is so tight that $10–25/month per product is real money — in that case the free tier is genuinely usable for testing and side projects, and nothing forces you to pay before you're ready.

If that describes your situation, the free key costs nothing and takes about a minute: 👉 [get started on APILayer's free tier](https://apilayer.com?fpr=li-5f6bd9), confirm the data works for you, and only then decide which row of the table above is yours.
