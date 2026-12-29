# PriceTrackify

**Finds the lowest price for a product in over 100 shops in 22 countries, new and used, and tracks prices across Europe and the US every week.**
Live: [pricetrackify.com](https://pricetrackify.com) · Status: **version 1 complete** (December 2026)

![PriceTrackify demo: searching iPhone 18 Pro in Germany](pricetrackify_demo.gif)
*(The demo shows an earlier design of the page.)*

## What it does

**Search.** Pick a country and type a product, e.g. "iPhone 18 Pro" or "galaxy a57 256gb black".
Every connected shop in that country is searched live: Amazon (22 countries), eBay (13 countries) and local shops such as MediaMarkt, Galaxus, Coolblue, Currys, Trendyol, Rakuten or Takealot.
Each shop shows its cheapest offer that really is the searched product (not a case for it, not a spare part, not a similar model), separately for **new** and **used/refurbished**.

**Price trends.** Every week, 49 popular products in 10 categories (phones, tablets, smartwatches, laptops, cameras, headphones, speakers, graphics cards, gaming controllers, coffee machines) are searched in 10 countries: 7 euro countries (Germany, France, Italy, Spain, Netherlands, Belgium, Ireland), Poland and Sweden (EU, no euro) and the US. The "Price trends" tab shows two charts per product: the shops within one country, and the cheapest offer per country in euros.

## Architecture

```mermaid
flowchart LR
    U[Browser] --> CF[Cloudflare]
    CF --> N[nginx]
    N --> API[FastAPI server]
    API --> J[Background jobs<br/>one queue per shop]
    J --> S[Shops<br/>Amazon, eBay, MediaMarkt, ...]
    J --> M[Matching<br/>text rules + AI]
    M --> AI[OpenAI<br/>product research, title checks]
    API --> DB[(SQLite<br/>cache, search profiles,<br/>weekly prices)]
    C[Weekly collector<br/>runs every hour] --> API
```

## Key decisions

**Rules first, AI second.**
Problem: a shop's results for "Galaxy A57" are full of cases, screen protectors and other models, and asking an AI about every title was slow and expensive.
Decision: cheap code checks run first: a price floor (far below the product's usual price = not the product), the product's name must be in the title, no longer model name ("Pro Max" when searching "Pro"), and for Amazon a brand of the product must be among the first words of the title. Only the remaining titles go to an AI model, cheapest first, five per call, until the first match.
Result: about 14 times lower AI cost per search than the first version, and better picks.

**A research profile for every new search.**
Problem: new products are newer than the AI's training data, and shops name the same product in many ways.
Decision: each search phrase is researched once into a stored profile: the names shops use, similar models to reject, the usual price. The AI answers from memory first and searches the web only when it doesn't know the product.

**An exact check for Amazon.**
Problem: Amazon has many look-alike listings (bundles, other editions, resellers).
Decision: before a listing becomes the pick, its product page (model number, details table) is checked by code; the AI is asked only when the code is unsure. Each decision is saved per listing and reused.
Result: in a test of 334 picks in 9 EU countries, no clearly wrong pick (the earlier version picked a wrong product in about 7% of cases).

**New and used kept apart.**
Each shop gives up to two prices: the cheapest new and the cheapest used offer. Plain rules decide (second-hand marketplaces, the shop's own condition field, words like "refurbished" in 12 languages), no AI.

**Background jobs.**
Problem: Cloudflare cuts every request after 100 s, and some shop searches wait longer in the queue.
Decision: the server answers at once with a ticket; the page asks for the result every 2 s. Each shop has its own queue, and a search checks the cache again when its turn comes.
Result: no cut-off searches; several people searching the same new product cause only one live search per shop.

**A weekly price dataset built for research.**
Decision: a collector searches each product in each country once a week, spread over the week, and waits while visitors are searching, so they always come first. Each record keeps week, country, shop, new/used, price, currency, price in euros (ECB rate of the day) and the listing. eBay counts only sellers located in the country (otherwise one Italian seller's offer would appear as "the price" in five countries). A price far from the shop's last price is held for a manual check instead of being saved. The database is backed up every night.

**Self-test and alerts.**
Every shop gets a live test search twice a month; problems, unusual AI spending and failed paid services send an email.

**Privacy by design.**
No account, no cookies, no tracking. Fonts and icons are served by the site itself. Server logs are deleted after 30 days at the latest.

## Testing

Matching changes are tested before they go live, on saved shop results with a labeled answer for each listing:
- 2,124 listings from 21 shops in 7 countries (6 searches): the AI judged 97.7% of the titles it saw correctly; 76 of 78 shops got a right "new" pick (1 wrong, 1 missed).
- Amazon, 9 EU countries, 36 products: 334 picks, no clearly wrong one, 1 debatable.

Honest note: the labels were made with AI help. The first test set was checked by hand on a random sample of 200 listings; the Amazon test was not checked independently.

## Limitations

- **Blocking.** Some shops block automated access, now and then or for weeks. A blocked shop is shown as "failed", never as "not sold", and is tried again later.
- **Matching is very good, not perfect.** Outside Amazon, a few percent of picks are wrong (e.g. a kids' version of a sneaker, a listing without a generation number).
- **Cheapest offer, not list price.** On marketplaces the cheapest offer can come from a reseller; delivery fees are not included (only stored for Amazon).
- **Taxes.** US prices are shown without sales tax, EU prices include VAT.
- **Short history.** Weekly collection started in December 2026, so the trends are only beginning.

## What I learned

- Measure before changing: every matching idea was tested on labeled data first, and several "good ideas" were dropped because the numbers said no.
- Most of the work in price comparison is deciding whether two listings are the same product, not fetching the prices.
- Cheap rules before expensive AI: the biggest cost and speed gains came from not asking the AI at all.
- Data collection needs to be designed for research from the start: failed is not the same as not sold, wrong prices need a check, and missing weeks can never be collected again.

## Tech stack

Python, FastAPI, SQLite, OpenAI API, Apify, nginx, Cloudflare, Hetzner (Ubuntu), systemd timers.

## Code access

The source code is private. It is available on request:
[LinkedIn](https://www.linkedin.com/in/sinafakhour) · fakhour.sina@gmail.com
