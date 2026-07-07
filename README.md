[Auctiontime Scraper](https://apify.com/parseforge/auctiontime-scraper?fpr=data)

![ParseForge Banner](https://images.apifyusercontent.com/wTxwbnRh8X878EoDysptDr1AzClsoPHSsuMaYGmWENw/w:1800/cb:1/aHR0cHM6Ly9naXRodWIuY29tL1BhcnNlRm9yZ2UvYXBpZnktYXNzZXRzL2Jsb2IvYWQzNWNjYzEzZGRkMDY4YjlkNmNiYTMzZjMyMzk2MmUzOWFlZDViMi9iYW5uZXIuanBnP3Jhdz10cnVl.webp)

# 🔨 AuctionTime Scraper

> 🕒 **Last updated:** 2026-05-05

Collect equipment auction listings from AuctionTime.com including excavators, tractors, trucks, trailers, and farm machinery. Perfect for equipment dealers monitoring prices, procurement teams sourcing inventory, and market analysts tracking equipment values. Get an auctiontime scraper without coding, download auction data as CSV or Excel, and monitor competitor equipment listings with bid prices and auction dates all included.

> **The AuctionTime Scraper collects heavy equipment auction listings with complete bid information and equipment specifications, up to 12 data fields per item, with no authentication required.**

## ✨ What Does It Do

- 🖼️ **Image URL** - Browse equipment photos directly from your data without visiting the site
- 📝 **Title** - Full equipment description including year, manufacturer, and model for quick identification
- 🏭 **Manufacturer** - Equipment brand such as Caterpillar, John Deere, or Komatsu to filter by preferred brands
- 🔧 **Model** - Specific equipment model for inventory matching and comparison
- 📅 **Year** - Manufacturing year to assess equipment age and depreciation
- 💰 **Current Bid** - Live bid amount to track price trends across auctions
- 📊 **Bid Count** - Number of bids placed to gauge auction competitiveness
- 🕐 **Auction End Date** - When the auction closes to plan your bidding strategy
- 🌍 **Location** - City and state formatted for regional equipment sourcing
- 🔗 **Listing URL** - Direct link to the auction page for detailed inspection and bidding
- 📍 **Scraped At** - Timestamp of data collection for tracking freshness
- ⚠️ **Error** - Any collection issues for troubleshooting failed listings

## 🔧 Input

- **Start URL** - Direct URL from an AuctionTime.com search page, or use search filters below to build your own
- **Search Query** - Search term for equipment such as "excavator", "tractor", or "dump truck"
- **Category** - Equipment category ID to narrow by type (61 for Excavators, 4 for Tractors, 135 for Dump Trucks)
- **Manufacturer** - Filter by brand such as CATERPILLAR, JOHN DEERE, or KOMATSU
- **Year Min/Max** - Equipment age range to find recent or vintage machinery
- **Price Min/Max** - Budget range in USD to stay within your procurement limits
- **State** - US state code such as TX, CA, or FL to source from specific regions
- **Max Items** - How many listings to collect (free users up to 100 per run, paid users up to 1,000,000)

```
{
  "startUrl": "https://www.auctiontime.com/listings/search?ListingType=Auction&Category=61",
  "maxItems": 10,
  "searchQuery": "excavator",
  "category": "61",
  "manufacturer": "CATERPILLAR",
  "yearMin": 2010,
  "yearMax": 2023,
  "priceMin": 50000,
  "priceMax": 500000,
  "state": "TX"
}
```

## 📊 Output

Each auction listing includes up to 12 data fields. Download as JSON, CSV, or Excel.

| 🖼️ Image URL | 📝 Title | 🏭 Manufacturer |
| --- | --- | --- |
| 🔧 Model | 📅 Year | 💰 Current Bid |
| 📊 Bid Count | 🕐 Auction End | 🌍 Location |
| 🔗 Listing URL | 📍 Scraped At | ⚠️ Error |

## 💎 Why Choose the AuctionTime Scraper?

| Feature | Our Actor | Similar Scrapers |
| --- | --- | --- |
| Filter by price range | ✔️ | ❌ |
| Filter by year range | ✔️ | ❌ |
| Filter by manufacturer | ✔️ | ❌ |
| Filter by state location | ✔️ | ❌ |
| Current bid prices included | ✔️ | ❌ |
| Bid count tracked | ✔️ | ❌ |
| Auction end dates | ✔️ | ❌ |
| Category filtering | ✔️ | ❌ |
| No login required | ✔️ | Partial |
| Real-time data collection | ✔️ | ❌ |
| Up to 1M results per run | ✔️ | ❌ |
| CSV and Excel export | ✔️ | ✔️ |

## 📋 How to Use

No technical skills required. Follow these simple steps:

1. **Sign Up** - [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=vmoqkp)
2. **Find the Tool** - Search for "AuctionTime Scraper" in the Apify Store and configure your input
3. **Run It** - Click "Start" and watch your results appear

That's it. No coding, no setup, no complicated configuration. Now you can export your data in CSV, Excel, or JSON format.

## 🎯 Business Use Cases

- 📊 **Equipment Dealers** - Monitor competitor listings during peak auction seasons to adjust your inventory offers before rushing to match prices
- 💼 **Procurement Managers** - Find deals by tracking multiple auctions weekly across regions to compare bids and identify the best equipment values
- 🔬 **Market Analysts** - Build historical datasets to forecast equipment depreciation and track buyer demand patterns by category and location

---

---

## ✨ Why choose this Actor

|  | Capability |
| --- | --- |
| 🎯 | **Built for the job.** Scoped specifically to this data source so you skip the parser engineering entirely. |
| 🔖 | **Structured output.** Clean, typed fields ready for analysis, dashboards, or downstream pipelines. |
| ⚡ | **Fast.** Optimized request patterns return results in seconds, not minutes. |
| 🔁 | **Always fresh.** Every run pulls live data, so the dataset reflects the source as of run time. |
| 🌐 | **No infra to manage.** Apify handles proxies, retries, scaling, scheduling, and storage. |
| 🛡️ | **Reliable.** Battle-tested across many runs and edge cases, with graceful error handling. |
| 🚫 | **No code required.** Configure in the UI, run from CLI, schedule via cron, or call from any language with the Apify SDK. |

> 📊 Production-grade structured data without the engineering overhead of building and maintaining your own scraper.

---

## 📈 How it compares to alternatives

| Approach | Cost | Coverage | Refresh | Filters | Setup |
| --- | --- | --- | --- | --- | --- |
| **⭐ AuctionTime Scraper** *(this Actor)* | $5 free credit, then pay-per-use | Full source coverage | **Live per run** | Source-native filters supported | ⚡ 2 min |
| Build your own scraper | Engineering hours | Full once built | Whenever you maintain it | Custom code | 🐢 Days to weeks |
| Paid managed APIs | $$$ monthly | Vendor-defined | Live | Vendor-defined | ⏳ Hours |
| Third-party data dumps | Varies | Subset, often stale | Periodic | None | 🕒 Variable |

Pick this Actor when you want broad coverage, server-side filtering, and no pipeline maintenance.

---

## 🚀 How to use

1. 📝 **Sign up.** [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=vmoqkp) (takes 2 minutes).
2. 🌐 **Open the Actor.** Go to the AuctionTime Scraper page on the Apify Store.
3. 🎯 **Set input.** Configure the input fields in the form (or paste a JSON), then set `maxItems`.
4. 🚀 **Run it.** Click **Start** and let the Actor collect your data.
5. 📥 **Download.** Grab your results in the **Dataset** tab as CSV, Excel, JSON, or XML.

> ⏱️ Total time from signup to downloaded dataset: **3-5 minutes.** No coding required.

---

## 💼 Business use cases

| ### 📊 Data & Analytics     - Build trend reports and dashboards from live source data - Feed BI tools, warehouses, and ML pipelines with structured records - Run periodic snapshots to track changes over time - Compare segments, regions, or categories with consistent fields | ### 🏢 Operations & Strategy     - Monitor competitor moves, pricing, and inventory shifts - Build internal directories and lookup tools backed by current data - Power workflows that depend on fresh source records - Cut manual data-gathering time from hours to minutes |
| --- | --- |
| ### 🎯 Marketing & Growth     - Identify market opportunities and trending topics - Research target audiences and customer personas at scale - Power lead-generation pipelines with verified records - Track sentiment, reviews, or social signals over time | ### 🛠️ Engineering & Product     - Prototype features that need real-world data without owning a crawler - Replace fragile in-house scrapers with a managed Actor - Wire datasets into your apps via the Apify API or webhooks - Skip the proxy, retry, and parsing maintenance entirely |

---

## 🌟 Beyond business use cases

Data like this powers more than commercial workflows. The same structured records support research, education, civic projects, and personal initiatives.

| ### 🎓 Research and academia     - Empirical datasets for papers, thesis work, and coursework - Longitudinal studies tracking changes across snapshots - Reproducible research with cited, versioned data pulls - Classroom exercises on data analysis and ethical scraping | ### 🎨 Personal and creative     - Side projects, portfolio demos, and indie app launches - Data visualizations, dashboards, and infographics - Content research for bloggers, YouTubers, and podcasters - Hobbyist collections and personal trackers |
| --- | --- |
| ### 🤝 Non-profit and civic     - Transparency reporting and accountability projects - Advocacy campaigns backed by public-interest data - Community-run databases for local issues - Investigative journalism on public records | ### 🧪 Experimentation     - Prototype AI and machine-learning pipelines with real data - Validate product-market hypotheses before engineering spend - Train small domain-specific models on niche corpora - Test dashboard concepts with live input |

## 🤖 Ask an AI assistant about this scraper

Open a ready-to-send prompt about this ParseForge actor in the AI of your choice:

- 💬 [**ChatGPT**](https://chat.openai.com/?q=How%20do%20I%20use%20the%20Auctiontime%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🧠 [**Claude**](https://claude.ai/new?q=How%20do%20I%20use%20the%20Auctiontime%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🔍 [**Perplexity**](https://perplexity.ai/search?q=How%20do%20I%20use%20the%20Auctiontime%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🅒 [**Copilot**](https://copilot.microsoft.com/?q=How%20do%20I%20use%20the%20Auctiontime%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)

## ❓ Frequently Asked Questions

### 💳 Do I need a paid Apify plan to run this actor?

No. You can start right now on the free Apify plan, which includes **$5 in free monthly credit**. That is enough to run this actor several times and explore the output before committing to anything. Paid plans unlock higher limits, more concurrent runs, and larger datasets. [Create a free Apify account here](https://console.apify.com/sign-up?fpr=vmoqkp) to get started.

### 🚨 What happens if my run fails or returns no results?

Failed runs are not charged. If the source site changes, proxies get rate-limited, or a specific input matches nothing, re-run the actor or open our [contact form](https://tally.so/r/BzdKgA) and we will investigate. You can also check the run log in the Apify console to see why the run stopped.

### 📏 How many items can I scrape per run?

Free users are limited to **10 items per run** so you can preview the output and confirm the actor works for your use case. Paid users can raise `maxItems` up to **1,000,000** per run. [Upgrade here](https://console.apify.com/sign-up?fpr=vmoqkp) if you need full scale.

### 🕒 How fresh is the data?

Every run fetches live data at the moment of execution. There is no cache or delay: the records you get reflect what the source returned at that moment. Schedule the actor to maintain a rolling snapshot of the data you need.

### 🧑‍💻 Can I call this actor from my own code?

Yes. Apify exposes every actor as a REST endpoint and ships first-class SDKs for [Node.js](https://docs.apify.com/sdk/js) and [Python](https://docs.apify.com/sdk/python). You can start a run, read the dataset, and handle webhooks from your own app in a few lines. All you need is your Apify API token.

### 📤 How do I export the data?

Every Apify dataset can be downloaded in one click from the console as CSV, JSON, JSONL, Excel, HTML, XML, or RSS. You can also pull results programmatically via the [Apify API](https://docs.apify.com/api/v2) or stream them into BigQuery, S3, and other destinations through built-in integrations.

### 📅 Can I schedule the actor to run automatically?

Yes. Use the Apify scheduler to run the actor on any cadence, from hourly to monthly. Results are saved to your dataset and can be delivered to webhooks, email, Slack, cloud storage, or automation tools such as Zapier and Make.

---

## 🔌 Integrate with any app

AuctionTime Scraper connects to any cloud service via [Apify integrations](https://apify.com/integrations):

- [**Make**](https://docs.apify.com/platform/integrations/make) - Automate multi-step workflows
- [**Zapier**](https://docs.apify.com/platform/integrations/zapier) - Connect with 5,000+ apps
- [**Slack**](https://docs.apify.com/platform/integrations/slack) - Get run notifications in your channels
- [**Airbyte**](https://docs.apify.com/platform/integrations/airbyte) - Pipe results into your warehouse
- [**GitHub**](https://docs.apify.com/platform/integrations/github) - Trigger runs from commits and releases
- [**Google Drive**](https://docs.apify.com/platform/integrations/drive) - Export datasets straight to Sheets

You can also use webhooks to trigger downstream actions when a run finishes. Push fresh data into your product backend, or alert your team in Slack.

---

## 💡 More ParseForge Actors

- [Auction.com Property Scraper](https://apify.com/parseforge/auction-com-property-scraper) - Scrape residential and commercial property listings with auction details
- [Etsy Scraper](https://apify.com/parseforge/etsy-scraper) - Collect product listings, prices, and seller information from Etsy
- [Crunchbase Scraper](https://apify.com/parseforge/crunchbase-scraper) - Extract company data, funding information, and investor details

Browse our complete collection of [data extraction tools](https://apify.com/parseforge) for more.

## 🚀 Ready to Start?

[Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=vmoqkp) and collect your first 100 results for free. No coding, no setup.

## 🆘 Need Help?

- Check the FAQ section above for common questions
- Visit the [Apify support page](https://docs.apify.com) for documentation and tutorials
- Contact us to request a new scraper, propose a custom project, or report an issue at [Tally contact form](https://tally.so/r/BzdKgA)

## ⚠️ Disclaimer

> This Actor is an independent tool and is not affiliated with, endorsed by, or sponsored by AuctionTime.com or any of its subsidiaries. All trademarks mentioned are the property of their respective owners.

---

## 🔗 Recommended Actors

- [**🔍 Google Search Scraper**](https://apify.com/parseforge/google-search-scraper) - Multi-engine SERP results with country and language targeting
- [**🗺️ Nominatim OSM Scraper**](https://apify.com/parseforge/nominatim-osm-scraper) - Geocode addresses via OpenStreetMap
- [**📊 Indexmundi Scraper**](https://apify.com/parseforge/indexmundi-scraper) - Global demographic and economic indicators
- [**📰 RAG Web Browser**](https://apify.com/parseforge/rag-web-browser) - Crawl and extract clean text from any URL for AI retrieval
- [**🌐 Website Content Crawler**](https://apify.com/parseforge/website-content-crawler) - Crawl entire sites and export structured content

> 💡 **Pro Tip:** browse the complete [ParseForge collection](https://apify.com/parseforge) for more reference-data scrapers.