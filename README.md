# Market Data API: Full Pricing Breakdown, Free Tiers Compared, and Which Provider Fits Your Use Case

"Market data API" hides two different shopping trips. One buyer wants every US stock trade down to the nanosecond for a backtest. The other wants today's EUR/USD rate inside a travel app or a pricing page, without paying triple figures a month. The right provider depends entirely on which trip you're on, and most comparison pages blur that line because they only cover the stock-data side. This one prices both, starting with the option you can sign up for in about two minutes.

A quick note before the numbers: links marked 👉 go to APILayer and are affiliate links. They cost you nothing extra, and they're the only purchase links in this guide — competitors are described here, never sold.

## The APILayer plan ladder (Exchange Rate API)

APILayer runs a catalogue of 40+ data APIs behind a single account, and its market-data product is the Exchange Rate API — real-time and historical currency rates for any supported pair. Its product page shows exactly four plans:

| Plan | Price | Requests / month | Rate freshness | Unlocks over the tier below |
| --- | --- | --- | --- | --- |
| Free | $0 | 100 | Hourly | HTTPS, historical data — no commercial use |
| Starter | $14.99/mo | 10,000 | Hourly | Commercial use, base-currency switching, conversion endpoint, standard support |
| Professional | $59.99/mo | 100,000 | Every 10 minutes | Time-series endpoint |
| Enterprise | $99.99/mo | 500,000 | Every 60 seconds | — |

When you go past your monthly quota, paid plans don't cut you off — they bill overage per request: $0.005996 on Starter, $0.0023996 on Professional, $0.00079992 on Enterprise. The Free plan simply stops at 100. A yearly Starter option (around $161.99, roughly $13.50 a month effective) shows on the product's legacy pricing page; the main APILayer page lists monthly figures, so check both at checkout.

👉 [Get your Exchange Rate API key on APILayer](https://apilayer.com?fpr=li-5f6bd9)

### What each tier actually buys you

The Free plan gives you 100 requests a month — about three a day. It's a prototyping tier, nothing more, and it explicitly excludes commercial use, so don't build a production app on it.

The Starter-to-Professional jump is less about volume and more about freshness. Both lower tiers update hourly. If your app displays rates that refresh once an hour anyway — invoices, travel budgets, EOD reports — Starter at $14.99 is genuinely plenty, and it's the first tier where commercial use is allowed. The moment you need rates that track the market intraday, hourly stops working, and no amount of volume below Professional fixes that: 10-minute updates start at $59.99, 60-second updates at $99.99. Freshness is tied to the tier, not to how few requests you use.

Enterprise deserves a second look if you're scaling, because it's only $40 above Professional for five times the request volume and six times fresher rates.

### The math that should decide your plan

Run the overage numbers before you pick:

- Exceed Starter's 10,000 requests by about 10,000 in a month and the overage bill (~$59.96) costs more than the Professional plan itself. Past that point, upgrading is strictly cheaper.
- Exceed Professional's 100,000 by roughly 41,700 and the overage (~$99.99) hits the Enterprise price.

So the rule is simple: predictable volume above a tier means upgrade; occasional spikes mean let overage absorb it. If your traffic is spiky and you'd only blow through the quota two months a year, a cheaper plan plus overage billing beats paying Enterprise twelve months a year.

### Signing up and your first call

Authentication is a single access key appended as a query parameter — you get it from the dashboard right after signup:

bash
curl "https://api.apilayer.net/exchangerate/latest?access_key=$APILAYER_ACCESS_KEY&base=EUR&symbols=USD,GBP,JPY"


A missing or invalid key returns HTTP 401; blowing past your quota or per-minute limits returns HTTP 429. Because APILayer runs one account across the whole catalogue, the same signup later gets you into their other products without a second identity.

👉 [Create your APILayer account here — you can start on the Free plan](https://apilayer.com?fpr=li-5f6bd9)

## If your "market" is stocks: what APILayer offers, and who does it better

APILayer's equities product is Marketstack, which publishes its own ladder — Basic at $9.99/month for 10,000 requests ($8.99 billed yearly), Professional at $49.99 for 100,000, Business at $149.99 for 500,000, as listed on Marketstack's pricing page at the most recent check. Confirm current figures there before subscribing. It's a sensible fit for dashboards and prototypes; it is not tick-level US market depth, and for that you'd look at the specialists below.

**Alpaca** is the value pick for full US equities coverage if you also want to trade on the same stack. The free Basic tier serves real-time data from IEX only (options get an indicative feed), 30 websocket symbols, bars back to 2016 with the most recent 15 minutes locked, and 200 calls a minute. Algo Trader Plus at $99/month unlocks the full consolidated tape — the CTA and UTP streams that together cover 100% of US market volume — plus unlimited websocket symbols, no 15-minute restriction, 10,000 calls a minute, and the OPRA options feed with 1,000 quotes. One quirk worth knowing: historical crypto data is the one endpoint that needs no API key at all.

**Massive** sells the US tape at the source: 55+ venues including dark pools and FINRA TRF, 100% of US market volume, every tick since 2003 timestamped to the nanosecond — 350B+ events, delisted tickers included — over REST, WebSocket, S3 flat files, and an MCP server for AI agents. There's a free tier at 5 requests a minute with no credit card, and paid plans are flat monthly tiers with unlimited API calls. This is the one to shortlist for serious backtesting: off-exchange prints are over 40% of US volume, and feeds that skip dark pools quietly skew anything that touches volume.

**Twelve Data** is the breadth play — one REST API and one WebSocket covering equities, forex, crypto, ETFs, and funds across 250+ exchanges in 50+ countries, plus fundamentals, 114 technical indicators, analyst estimates and ratings, and SEC filings, with official SDKs in Python, Node.js, Go, Java, and R. Pricing wasn't verified for this guide, so check their site — but if you need many asset classes and indicators behind one schema, this is the shape of the product you want.

**Webull's OpenAPI** only makes sense if you already trade on Webull. Real-time US data requires separate paid non-display subscriptions (Nasdaq Basic or TotalView, OPRA for options, CME Group feeds for futures), the sandbox serves 15-minute-delayed data by default, and subscriptions bought in the mobile or desktop app do not carry over to OpenAPI — you'd be subscribing twice. Data comes over an HTTP API plus MQTT streaming.

| Provider | Strongest at | Free tier | Entry paid price (as last listed) |
| --- | --- | --- | --- |
| APILayer | Currency rates + one account across 40+ data APIs | 100 req/mo, hourly | $14.99/mo |
| Alpaca | US equities/options with execution on the side | IEX-only real-time, 30 stream symbols | $99/mo (Algo Trader Plus) |
| Massive | US tick-level history back to 2003 | 5 req/min, no card | Flat monthly tiers |
| Twelve Data | Multi-asset breadth + fundamentals + indicators | See provider site | See provider site |
| Webull OpenAPI | Traders already inside Webull's ecosystem | 15-min-delayed sandbox | Per-feed non-display subscriptions |

## How to decide in thirty seconds

- **Your app needs currency rates** — converters, pricing pages, invoicing, travel tools. Hourly is enough? Starter at $14.99. Rates must track the market intraday? Professional. Near-real-time or heavy volume? Enterprise. 👉 [Start on APILayer's Exchange Rate API](https://apilayer.com?fpr=li-5f6bd9)
- **You want one account for lots of data types** (currency, IP lookups, weather, and so on) rather than four vendor relationships. Same signup, pick the products as you need them.
- **You're building a US equities backtest that has to include dark-pool volume.** Massive, or Alpaca if you also want to route real orders.
- **You want cheap full-market US real-time data next to a brokerage.** Alpaca's $99 tier is hard to beat on coverage-per-dollar.
- **You need stocks, FX, and crypto plus fundamentals and technical indicators in one API.** Twelve Data.
- **You already trade on Webull** and want programmatic data on the same account. Webull OpenAPI, with its separate data subscriptions.

## Quick answers

**Can I ship a commercial product on the Free plan?** No. Commercial use starts at Starter ($14.99). The Free tier is for building and testing.

**What happens when I hit the limit?** HTTP 429 on Free; on paid plans, requests keep flowing and each one past the quota is billed at the overage rate for your tier.

**Do I need one key per API?** One account and one access key cover the catalogue; individual products have their own subscriptions and ladders.

**Is there a discount for annual billing?** A yearly Starter option at roughly $161.99 appears on the product's legacy pricing page — about 10% off monthly billing. Verify the current figure during checkout.

If your market data problem is currency rates, the practical version is this: start on the Free plan to prove the integration works, then move to Starter the day you ship commercially, and jump to Professional or Enterprise the day freshness or volume — not hope — becomes your constraint. 👉 [Get started with APILayer's Exchange Rate API](https://apilayer.com?fpr=li-5f6bd9)
