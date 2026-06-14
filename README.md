[Doximity Scraper](https://apify.com/parseforge/doximity-scraper?fpr=data)

![ParseForge Banner](https://images.apifyusercontent.com/RHzPvdHJ2joNXJHSWjeziGDTOTaycOsfmbNq9q8ZVRM/w:1800/cb:1/aHR0cHM6Ly9yYXcuZ2l0aHVidXNlcmNvbnRlbnQuY29tL1BhcnNlRm9yZ2UvYXBpZnktYXNzZXRzL21haW4vYmFubmVyLmpwZw.webp)

# 👨‍⚕️ Doximity Physician Directory Scraper

🚀 Extract comprehensive US physician profiles from Doximity's public directory. Get names, specialties, credentials, hospital affiliations, education, certifications, and publications for thousands of healthcare providers.

🕒 Last updated: 2026-04-23

Finding and organizing physician data is critical for healthcare sales teams, medical recruiters, and clinical researchers. Manually browsing Doximity profiles one by one does not scale when you need hundreds or thousands of provider records.

The Doximity Physician Directory Scraper automates this process, pulling structured physician profiles with advanced filtering by specialty and state. Whether you are building a provider database, identifying specialists for outreach, or studying physician distributions, this tool delivers clean data ready for analysis.

|  |  |
| --- | --- |
| **Target Audience** | Healthcare sales teams, medical recruiters, clinical researchers, market analysts |
| **Primary Use Cases** | Provider database building, specialist outreach, credential verification, market analysis |

---

## 📋 What Does It Do

This tool collects physician profiles from Doximity's public directory, returning structured records with credentials, affiliations, and professional details. It delivers:

- 👤 **Physician name and credentials** - identify healthcare providers and their medical qualifications
- 🏥 **Hospital affiliation** - track hospitals and health systems physicians practice at
- 📚 **Education history** - capture medical schools, residency programs, and fellowship training
- ✅ **Professional certifications** - extract board certifications and specialty credentials
- 📖 **Publications and research** - collect academic publications and citation counts
- 🤝 **Professional memberships** - gather memberships in medical associations

---

## 🎬 How to Use the Doximity Scraper - Full Demo

🚧 Demo video coming soon. Follow the step-by-step instructions below to get started in under 2 minutes.

---

## ⚙️ Input

Configure your search with specialty, state, and detail preferences.

| Field | Type | Description |
| --- | --- | --- |
| **Start URL** | String | Direct link to a Doximity directory page (overrides specialty/state filters) |
| **Max Items** | Integer | Free users: Limited to 10 items. Paid users: up to 1,000,000 |
| **Specialty** | Select | Filter by medical specialty (40+ options including cardiology, dermatology, neurology) |
| **State** | Select | Filter by US state (all 50 states plus DC) |
| **Include Full Profile Details** | Boolean | Fetch education, certifications, awards, publications, and memberships |
| **Max Concurrency** | Integer | Parallel requests (1-20), lower if rate-limited |
| **Request Delay (ms)** | Integer | Milliseconds between requests to prevent rate limiting |

**Example 1 - California cardiologists with full details:**

```
{
    "specialty": "cardiology",
    "state": "california",
    "maxItems": 100,
    "includeDetails": true
}
```

**Example 2 - Dermatologists in New York:**

```
{
    "specialty": "dermatology",
    "state": "new-york",
    "maxItems": 50
}
```

> ⚠️ Free users are limited to 10 items per run. [Sign up for a paid plan](https://console.apify.com/sign-up?fpr=vmoqkp) to unlock up to 1,000,000 records.

---

## 📊 Output

### 🧾 Output Schema

| Field | Type | Description |
| --- | --- | --- |
| imageUrl | string | Profile photo URL |
| name | string | Physician full name |
| credentials | string | Medical credentials (MD, DO, etc.) |
| specialty | string | Medical specialty |
| city | string | Practice city |
| state | string | Practice state |
| phone | string | Phone number |
| fax | string | Fax number |
| hospitalAffiliation | string | Primary hospital |
| education | array | Education history |
| certifications | array | Board certifications |
| awards | array | Awards and honors |
| publications | array | Published research |
| memberships | array | Professional memberships |
| profileUrl | string | Doximity profile URL |
| scrapedAt | string | Timestamp of data collection |

### 📦 Sample Output

**Sample 1 - Cardiologist with full profile:**

```
{
    "imageUrl": "https://img.doximity.com/photo-123.jpg",
    "name": "Dr. Sarah Johnson",
    "credentials": "MD, FACC",
    "specialty": "Cardiology",
    "city": "Los Angeles",
    "state": "CA",
    "phone": "(310) 555-0142",
    "hospitalAffiliation": "Cedars-Sinai Medical Center",
    "education": ["Harvard Medical School", "UCLA Residency"],
    "certifications": ["Internal Medicine", "Cardiovascular Disease"],
    "publications": ["J Am Coll Cardiol 2023"],
    "memberships": ["American College of Cardiology"],
    "profileUrl": "https://www.doximity.com/pub/sarah-johnson-md",
    "scrapedAt": "2026-04-10T12:00:00.000Z"
}
```

**Sample 2 - Dermatologist:**

```
{
    "imageUrl": "https://img.doximity.com/photo-456.jpg",
    "name": "Dr. Michael Chen",
    "credentials": "MD",
    "specialty": "Dermatology",
    "city": "New York",
    "state": "NY",
    "phone": "(212) 555-0198",
    "hospitalAffiliation": "NYU Langone Health",
    "education": ["Columbia University"],
    "certifications": ["Dermatology"],
    "publications": [],
    "memberships": ["American Academy of Dermatology"],
    "profileUrl": "https://www.doximity.com/pub/michael-chen-md",
    "scrapedAt": "2026-04-10T12:00:00.000Z"
}
```

**Sample 3 - Neurosurgeon:**

```
{
    "imageUrl": "https://img.doximity.com/photo-789.jpg",
    "name": "Dr. Emily Rodriguez",
    "credentials": "MD, PhD",
    "specialty": "Neurosurgery",
    "city": "Houston",
    "state": "TX",
    "phone": "(713) 555-0256",
    "hospitalAffiliation": "MD Anderson Cancer Center",
    "education": ["Johns Hopkins School of Medicine"],
    "certifications": ["Neurological Surgery"],
    "publications": ["Neurosurgery 2024", "J Neurooncol 2023"],
    "memberships": ["AANS", "Congress of Neurological Surgeons"],
    "profileUrl": "https://www.doximity.com/pub/emily-rodriguez-md",
    "scrapedAt": "2026-04-10T12:00:00.000Z"
}
```

---

## ✨ Why Choose the Doximity Physician Directory Scraper?

| Advantage | Details |
| --- | --- |
| 👤 **Comprehensive profiles** | Names, credentials, specialties, and full contact info |
| 🏥 **Hospital affiliations** | Track which providers practice at which facilities |
| 📚 **Education and certifications** | Full training history and board certification data |
| 📖 **Publication records** | Identify thought leaders and prolific researchers |
| 🔍 **40+ specialty filters** | Narrow results to any medical specialty |
| 🗺️ **All 50 states** | Target any US geographic region |
| 🚀 **No coding required** | Point-and-click interface for non-technical users |

---

## 📈 How Does It Compare?

| Feature | Our Tool | Manual Browsing |
| --- | --- | --- |
| Bulk profile collection | Up to 1M providers | One at a time |
| Specialty + state filtering | Combined | Limited UI |
| Full profile details | Education, certs, pubs | Click each profile |
| Structured output | JSON, CSV, Excel | Web pages only |
| Automated scheduling | Daily/weekly | Not possible |
| Contact information | Structured | Copy-paste |

---

## 🚀 How to Use

1. **Sign Up** - [Create a free account w/ $5 credit](https://console.apify.com/sign-up?fpr=vmoqkp) (takes 2 minutes)
2. **Find the Tool** - Search for "Doximity Physician Directory Scraper" in the Apify Store
3. **Set Input** - Choose your specialty, state, and toggle full details
4. **Run It** - Click "Start" and watch your results appear
5. **Download Data** - Export results as CSV, Excel, or JSON from the Dataset tab

---

## 💼 Business Use Cases

**Healthcare Sales Teams:**

- Build targeted outreach lists by specialty and region
- Identify physicians at specific hospital networks

**Medical Recruiters:**

- Find specialists for open positions by credentials and location
- Track physician career moves and affiliations

**Clinical Researchers:**

- Identify collaborators and peer reviewers by expertise
- Build databases of specialists with publication records

**Market Analysts:**

- Study physician distribution across states and specialties
- Analyze hospital affiliation patterns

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
| **⭐ Doximity Physician Directory Scraper** *(this Actor)* | $5 free credit, then pay-per-use | Full source coverage | **Live per run** | Source-native filters supported | ⚡ 2 min |
| Build your own scraper | Engineering hours | Full once built | Whenever you maintain it | Custom code | 🐢 Days to weeks |
| Paid managed APIs | $$$ monthly | Vendor-defined | Live | Vendor-defined | ⏳ Hours |
| Third-party data dumps | Varies | Subset, often stale | Periodic | None | 🕒 Variable |

Pick this Actor when you want broad coverage, server-side filtering, and no pipeline maintenance.

---

## 🚀 How to use

1. 📝 **Sign up.** [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=vmoqkp) (takes 2 minutes).
2. 🌐 **Open the Actor.** Go to the Doximity Physician Directory Scraper page on the Apify Store.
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

- 💬 [**ChatGPT**](https://chat.openai.com/?q=How%20do%20I%20use%20the%20Doximity%20Physician%20Directory%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🧠 [**Claude**](https://claude.ai/new?q=How%20do%20I%20use%20the%20Doximity%20Physician%20Directory%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🔍 [**Perplexity**](https://perplexity.ai/search?q=How%20do%20I%20use%20the%20Doximity%20Physician%20Directory%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🅒 [**Copilot**](https://copilot.microsoft.com/?q=How%20do%20I%20use%20the%20Doximity%20Physician%20Directory%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)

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

## 🔌 Automating Your Physician Data Collection

Schedule runs to keep your provider database current. Use the Apify scheduler for monthly updates and push results to your CRM, spreadsheet, or analytics platform via integrations.

## 🔌 Integrate Doximity Scraper with Any App

Connect your physician data to thousands of apps using these integrations:

- [Make](https://docs.apify.com/platform/integrations/make) - Automate healthcare data workflows
- [Zapier](https://docs.apify.com/platform/integrations/zapier) - Connect to your CRM and 5000+ apps
- [Slack](https://docs.apify.com/platform/integrations/slack) - Get notifications about new data
- [Google Drive](https://docs.apify.com/platform/integrations/drive) - Export to spreadsheets
- [Airbyte](https://docs.apify.com/platform/integrations/airbyte) - Data pipeline integration
- [Webhooks](https://docs.apify.com/platform/integrations/webhooks) - Trigger actions when runs complete

---

## 🔌 Integrate with any app

Doximity Physician Directory Scraper connects to any cloud service via [Apify integrations](https://apify.com/integrations):

- [**Make**](https://docs.apify.com/platform/integrations/make) - Automate multi-step workflows
- [**Zapier**](https://docs.apify.com/platform/integrations/zapier) - Connect with 5,000+ apps
- [**Slack**](https://docs.apify.com/platform/integrations/slack) - Get run notifications in your channels
- [**Airbyte**](https://docs.apify.com/platform/integrations/airbyte) - Pipe results into your warehouse
- [**GitHub**](https://docs.apify.com/platform/integrations/github) - Trigger runs from commits and releases
- [**Google Drive**](https://docs.apify.com/platform/integrations/drive) - Export datasets straight to Sheets

You can also use webhooks to trigger downstream actions when a run finishes. Push fresh data into your product backend, or alert your team in Slack.

---

## 🔗 Recommended Actors

Looking for more data collection tools? Check out these related actors:

| Actor | Description | Link |
| --- | --- | --- |
| FINRA BrokerCheck Scraper | Broker and advisor registration data | [Link](https://apify.com/parseforge/finra-brokercheck-scraper) |
| GSA eLibrary Scraper | Government contract data | [Link](https://apify.com/parseforge/gsa-elibrary-scraper) |
| GreatSchools Scraper | School ratings and district data | [Link](https://apify.com/parseforge/greatschools-scraper) |
| PR Newswire Scraper | Press releases and news data | [Link](https://apify.com/parseforge/pr-newswire-scraper) |
| Pitchbook Investors Scraper | Investor profiles and portfolios | [Link](https://apify.com/parseforge/pitchbook-investors-scraper) |

**Pro Tip:** 💡 Browse the full [ParseForge catalog](https://apify.com/parseforge) to find more data tools.

---

## 🆘 Need Help?

- Check the FAQ section above for common questions
- Visit the [Apify documentation](https://docs.apify.com) for platform guides
- Contact us at [Tally contact form](https://tally.so/r/BzdKgA)

---

> **⚠️ Disclaimer:** This Actor is an independent tool and is not affiliated with, endorsed by, or sponsored by Doximity, Inc. or any of its subsidiaries. All trademarks mentioned are the property of their respective owners.