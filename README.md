[Citybikes Scraper](https://apify.com/parseforge/citybikes-scraper?fpr=data)

![ParseForge Banner](https://images.apifyusercontent.com/RHzPvdHJ2joNXJHSWjeziGDTOTaycOsfmbNq9q8ZVRM/w:1800/cb:1/aHR0cHM6Ly9yYXcuZ2l0aHVidXNlcmNvbnRlbnQuY29tL1BhcnNlRm9yZ2UvYXBpZnktYXNzZXRzL21haW4vYmFubmVyLmpwZw.webp)

# 🚲 CityBikes Bike-Sharing Networks Scraper

> 🚀 Pull live station data, bike counts, and e-bike availability from 700+ bike-sharing networks across 60+ countries in one unified format.

> 🕒 Last updated: 2026-04-23

CityBikes Scraper collects real-time bike-sharing data from over 700 networks worldwide. Each station record includes the network name, operator company, city, country, GPS coordinates, street address, free bikes, empty slots, e-bike counts, and timestamp of the last update. You can filter by a specific network ID, country code, or city name to get exactly the data you need.

Urban planners use this to study station utilization patterns. Mobility startups pull it to research existing networks before launching in a new city. App developers feed the data into availability features. Researchers snapshot it hourly to build time-series datasets on micro-mobility trends. If you need structured bike-sharing data from Citi Bike, Velib, Santander Cycles, or any other system, this actor delivers it in seconds.

| Target | CityBikes (700+ bike-sharing networks) |
| --- | --- |
| Use Cases | Urban planning analysis, mobility startup research, station availability monitoring, micro-mobility trend studies |

---

## 📋 What it does

- 🌍 **Global coverage.** Access data from over 700 bike-sharing systems across 60+ countries on every continent.
- 📍 **GPS station locations.** Get latitude, longitude, and street address for every docking station.
- 🚴 **Live availability.** Real-time counts of free bikes, empty slots, and total capacity per station.
- ⚡ **E-bike breakdown.** Separate tallies for electric and standard bikes where the network publishes them.
- 🔍 **Flexible filtering.** Query by network ID, country code, or city name to narrow your results.

Each record gives you a complete snapshot of one station: which network it belongs to, who operates it, where it sits on the map, and how many bikes and slots are available right now.

> 💡 **Why it matters:** Checking bike availability across multiple cities means visiting dozens of separate dashboards. This actor pulls everything into one dataset with a consistent schema, saving hours of manual collection.

---

## 🎬 Full Demo

*🚧 Coming soon: a 3-minute walkthrough showing how to go from sign-up to a downloaded dataset.*

---

## ⚙️ Input

| Input | Type | Default | Behavior |
| --- | --- | --- | --- |
| `maxItems` | integer | `10` | Maximum records to return. Free users are limited to 10. Paid users can set up to 1,000,000. |
| `networkId` | string | - | Fetch all stations from a specific network (e.g. "citi-bike-nyc", "velib"). Overrides country/city filters. |
| `country` | string | - | Filter networks by 2-letter country code (e.g. US, FR, DE). |
| `city` | string | - | Filter networks by city name (partial match). |
| `includeStations` | boolean | `false` | When listing networks, also fetch station-level details (slower but more granular). |

**Example: get all stations from Citi Bike NYC.**

```
{
  "networkId": "citi-bike-nyc",
  "maxItems": 500
}
```

**Example: list all bike-sharing networks in France.**

```
{
  "country": "FR",
  "includeStations": false,
  "maxItems": 100
}
```

> ⚠️ **Good to Know:** Station availability data is refreshed every 1 to 5 minutes by each network operator. For historical analysis, schedule hourly runs and compare snapshots over time.

---

## 📊 Output

Each record contains **15+ fields**. Download as CSV, Excel, JSON, or XML.

### 🧾 Schema

| Field | Type | Example |
| --- | --- | --- |
| 🏷️ `networkId` | string | `"citi-bike-nyc"` |
| 🏙️ `networkName` | string | `"Citi Bike"` |
| 🏢 `company` | string | `"Motivate International, Inc."` |
| 🌆 `networkCity` | string | `"New York, NY"` |
| 🌍 `networkCountry` | string | `"US"` |
| 📍 `latitude` | number | `40.767272` |
| 📍 `longitude` | number | `-73.993929` |
| 🚲 `freeBikes` | integer | `12` |
| 🅿️ `emptySlots` | integer | `27` |
| ⚡ `ebikes` | integer | `3` |
| 🏠 `address` | string | `"W 52 St & 11 Ave"` |
| ⏱️ `scrapedAt` | string | `"2026-04-17T12:00:00.000Z"` |

### 📦 Sample records

 
 
 

---

## ✨ Why choose this Actor

|  | Capability |
| --- | --- |
| 🌍 | **700+ networks.** One tool covers bike-sharing systems on every continent. |
| 📍 | **Station-level GPS.** Latitude, longitude, and address for mapping and spatial analysis. |
| ⚡ | **E-bike separation.** Distinct counts for electric and standard bikes where available. |
| 🔍 | **Country and city filters.** Narrow results without downloading the entire global dataset. |
| 🔄 | **Real-time snapshots.** Station counts reflect operator updates within the last 5 minutes. |
| 📊 | **Unified schema.** Every network outputs the same field structure for easy comparison. |
| 📅 | **Schedulable.** Run hourly to build time-series datasets for trend analysis. |

> Bike-sharing is active in over 60 countries with more than 700 networks. Each operator publishes data in a different format. CityBikes normalizes all of it, and this actor makes it downloadable in one click.

---

## 📈 How it compares to alternatives

| Approach | Cost | Coverage | Refresh | Setup |
| --- | --- | --- | --- | --- |
| **⭐ CityBikes Scraper** *(this Actor)* | $5 free credit, then pay-per-use | 700+ networks, 60+ countries | **Live per run** | ⚡ 2 min |
| Official city dashboards | Free | One city at a time | Real-time | Slow (per city) |
| Manual data collection | Free (your time) | Limited by patience | Manual | Hours |
| Third-party data providers | $200+/month | Varies | Daily or weekly | Days |

Choose this actor when you need station-level data from multiple cities in a single, consistent format without writing custom API integrations for each network.

---

## 🚀 How to use

1. 📝 **Sign up.** [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=vmoqkp) (takes 2 minutes).
2. 🌐 **Open the Actor.** Go to the CityBikes Scraper page on the Apify Store.
3. 🎯 **Set input.** Enter a network ID, country code, or city name. Set your max items.
4. 🚀 **Run it.** Click **Start** and let the Actor collect your data.
5. 📥 **Download.** Grab your results in the **Dataset** tab as CSV, Excel, JSON, or XML.

> ⏱️ Total time from signup to downloaded dataset: **3-5 minutes.** No coding required.

---

## 💼 Business use cases

| ### 🏙️ Urban Planning     - Analyze station density to identify underserved neighborhoods - Compare utilization rates across districts - Measure bike availability during peak commute hours - Track network expansion over time | ### 🚀 Mobility Startups     - Research existing operators before entering a new market - Benchmark station counts and fleet sizes by city - Identify gaps in coverage for competitive positioning - Monitor operator changes and network consolidation |
| --- | --- |
| ### 📊 Academic Research     - Build time-series datasets from hourly snapshots - Study commute patterns using station availability deltas - Compare micro-mobility adoption rates across countries - Correlate bike usage with weather, events, or transit data | ### 📱 App Development     - Power real-time bike-availability features in your app - Build dashboards showing station status on a map - Create alerts when a favorite station runs low on bikes - Aggregate data for cross-city travel planning tools |

---

---

## 🌟 Beyond business use cases

Data like this powers more than commercial workflows. The same structured records support research, education, civic projects, and personal initiatives.

| ### 🎓 Research and academia     - Empirical datasets for papers, thesis work, and coursework - Longitudinal studies tracking changes across snapshots - Reproducible research with cited, versioned data pulls - Classroom exercises on data analysis and ethical scraping | ### 🎨 Personal and creative     - Side projects, portfolio demos, and indie app launches - Data visualizations, dashboards, and infographics - Content research for bloggers, YouTubers, and podcasters - Hobbyist collections and personal trackers |
| --- | --- |
| ### 🤝 Non-profit and civic     - Transparency reporting and accountability projects - Advocacy campaigns backed by public-interest data - Community-run databases for local issues - Investigative journalism on public records | ### 🧪 Experimentation     - Prototype AI and machine-learning pipelines with real data - Validate product-market hypotheses before engineering spend - Train small domain-specific models on niche corpora - Test dashboard concepts with live input |

## 🤖 Ask an AI assistant about this scraper

Open a ready-to-send prompt about this ParseForge actor in the AI of your choice:

- 💬 [**ChatGPT**](https://chat.openai.com/?q=How%20do%20I%20use%20the%20CityBikes%20Bike%20Share%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🧠 [**Claude**](https://claude.ai/new?q=How%20do%20I%20use%20the%20CityBikes%20Bike%20Share%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🔍 [**Perplexity**](https://perplexity.ai/search?q=How%20do%20I%20use%20the%20CityBikes%20Bike%20Share%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🅒 [**Copilot**](https://copilot.microsoft.com/?q=How%20do%20I%20use%20the%20CityBikes%20Bike%20Share%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)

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

## 🔌 Automating CityBikes Scraper

Control the scraper programmatically for scheduled runs and pipeline integrations:

- 🟢 **Node.js.** Install the `apify-client` NPM package.
- 🐍 **Python.** Use the `apify-client` PyPI package.
- 📚 See the [Apify API documentation](https://docs.apify.com/api/v2) for full details.

The [Apify Schedules feature](https://docs.apify.com/platform/schedules) lets you trigger this Actor on any cron interval. Set up hourly snapshots to build a historical availability dataset for trend analysis.

## 🔌 Integrate with any app

CityBikes Scraper connects to any cloud service via [Apify integrations](https://apify.com/integrations):

- [**Make**](https://docs.apify.com/platform/integrations/make) - Automate multi-step workflows
- [**Zapier**](https://docs.apify.com/platform/integrations/zapier) - Connect with 5,000+ apps
- [**Slack**](https://docs.apify.com/platform/integrations/slack) - Get run notifications
- [**Airbyte**](https://docs.apify.com/platform/integrations/airbyte) - Pipe data into your warehouse
- [**GitHub**](https://docs.apify.com/platform/integrations/github) - Trigger runs from commits
- [**Google Drive**](https://docs.apify.com/platform/integrations/drive) - Export datasets straight to Sheets

You can also use webhooks to trigger downstream actions when a run finishes.

---

## 🔗 Recommended Actors

- [**✈️ FAA Aircraft Registry Scraper**](https://apify.com/parseforge/faa-aircraft-registry-scraper) - Look up aircraft registration data by N-number
- [**🏫 GreatSchools Scraper**](https://apify.com/parseforge/greatschools-scraper) - Collect school ratings and district information
- [**🏠 REMAX Real Estate Scraper**](https://apify.com/parseforge/remax-scraper) - Scrape property listings from REMAX
- [**🚗 Autotrader Scraper**](https://apify.com/parseforge/autotrader-scraper) - Extract used vehicle listings and prices
- [**📊 Smart Apify Actor Scraper**](https://apify.com/parseforge/smart-apify-actor-scraper) - Scrape actor metadata and quality metrics

> 💡 **Pro Tip:** browse the complete [ParseForge collection](https://apify.com/parseforge) for more data scrapers and tools.

---

**🆘 Need Help?** [**Open our contact form**](https://tally.so/r/BzdKgA) to request a new scraper, propose a custom data project, or report an issue.

---

> **⚠️ Disclaimer:** this Actor is an independent tool and is not affiliated with, endorsed by, or sponsored by CityBikes or any bike-sharing operator. All trademarks mentioned are the property of their respective owners. Only publicly available data is collected.