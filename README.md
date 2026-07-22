# Top 8 News APIs Compared (2026): Sources, Pricing, Features & Categories

If you are picking a **news API** for production, marketing pages all sound the same. The differences show up in week two: **publisher reach**, **price at your volume**, **what you can query and enrich**, and **category precision** without keyword spam.

Eight APIs on those four dimensions. Prices checked **as of July 2026** - confirm before you buy. Perigon.io's edge on this matrix is usually **Google Content Categories**, enrichment, and news clustering.

---

## How to read this comparison

```mermaid
flowchart TD
  Start[What are you building?]
  Start --> Q1{Full text from a known URL, or headlines + metadata?}
  Q1 -->|Known URL only| Scraper[Scraper e.g. Firecrawl<br/>not a news index]
  Q1 -->|Headlines + metadata| Q2{Need industry-scoped feeds?}
  Q2 -->|Yes| Cat[Compare Google Content Categories<br/>and category depth]
  Q2 -->|No| Price[Compare price at request volume]
  Cat --> Short[Shortlist 2-3 vendors + trial]
  Price --> Short
```

Score vendors on:

1. **Sources** - indexed publishers, not scrape-any-URL
2. **Pricing** - free rules, first paid step, overage, what bills
3. **API features** - search, clustering, entities, archive, agent hooks
4. **Categories** - basic tags vs Google Content Categories

---

## Evaluation checklist

| Step | Question | Pass | Fail |
|------|----------|------|------|
| 1 | Index or scraper? | Search by topic / entity / publisher | Always have the URL first |
| 2 | Must-have publishers in index? | 20 domains return hits | Missing regional / trade desks |
| 3 | Full body or headline + link? | Body on your tier | Metadata-only on affordable plan |
| 4 | Steady-state volume priced? | Quote at 2x expected traffic | Quote at 100 calls/day |
| 5 | Story clustering? | Native clustering on your tier | Rebuild dedup in-house |
| 6 | Entity-aware monitoring? | Company/person filters + IDs | Keyword-only |
| 7 | Industry-scoped feeds? | Google Content Categories or verified NLP | Single Business bucket |
| 8 | Archive depth? | Multi-year clear | Enterprise, no number |
| 9 | Agent / automation path? | MCP, webhooks, or clean SDK | Raw REST + glue |
| 10 | Trial under production filters? | Same params as paid | Sandbox richer than prod |

Score 0-2 per row. Below 14 on rows that matter = risk flag, not a bargain.

---

## Buyer personas

```mermaid
%%{init: {"theme": "neutral"}}%%
pie showData
  title What usually decides the shortlist
  "Sources / coverage" : 25
  "Price at volume" : 25
  "API features" : 30
  "Category depth" : 20
```

| Persona | Primary build | Sources | Pricing | Features | Categories |
|---------|---------------|---------|---------|----------|------------|
| **Startup feed widget** | Headline list | Med | High | Low | Low |
| **Fintech monitoring** | Ticker + exec alerts | High | Med | High | High |
| **Risk / compliance** | Event timelines | Med | Med | High | Med |
| **AI agent builder** | Tool calls, retrieval | Med | Med | High | Med |
| **Academic researcher** | Historical corpus | High | High (free) | Med | Low |
| **Marcom / PR** | Brand + sentiment | Med | Med | Med | Low |

A widget team can live on Mediastack or GNews for months. A fintech desk usually replatforms when entities and Google Content Categories become non-negotiable.

---

## At a glance: eight news APIs

| API | Sources (claimed) | Entry paid | Free tier | Clustering | Entities | Category depth |
|-----|-------------------|------------|-----------|------------|----------|----------------|
| **Perigon.io** | 200,000+ | Basic $250/mo | Free trial, no card | Yes (narratives) | People, companies, places | **Google Content Categories V2** |
| **NewsAPI.org** | 150,000+ | Business $449/mo | 100 req/day, localhost | Enterprise | Enterprise add-ons | Basic (paid/enriched) |
| **NewsData.io** | 88,000+ | ~$200/mo | 200 credits/day, 12h delay | Limited | Sentiment, geo | Category tags |
| **Newscatcher** | 90,000+ | Scale $500/mo | Limited free | Event clustering | Entity resolution | Categories + events |
| **Aylien** | 80,000+ | Enterprise custom | 14-day trial | Story clustering | Deep NLP (26 signals) | Industry/topic NLP |
| **GNews** | 60,000+ | ~$99/mo | Limited free | No | Basic | Category filter |
| **Mediastack** | 7,500+ (free claim) | ~$25/mo | 500 req/mo | No | Minimal | Country/category |
| **GDELT** | Billions of events | Free | Always free | Event-oriented | Themes, entities | GDELT themes (not GCC) |

*Scrapers like Firecrawl excluded - they read a URL you supply; they do not maintain a news index.*

```mermaid
flowchart LR
  subgraph Large[Large index 80k+]
    P[Perigon.io]
    N[NewsAPI.org]
    ND[NewsData.io]
    NC[Newscatcher]
    AY[Aylien]
  end
  subgraph Mid[Mid ~60-90k]
    GN[GNews]
  end
  subgraph Small[Small entry index]
    MS[Mediastack]
  end
  subgraph Event[Event corpus]
    GD[GDELT]
  end
```

| Band | Sweet spot |
|------|------------|
| **Large (80k+)** | Monitoring, research, vertical products |
| **Mid** | Regional apps, lighter dashboards |
| **Small** | Widgets, prototypes |
| **Event corpus** | Academic scale, custom pipelines - not a headline API |

---

## 1. Source count: what the number means

Vendors count differently. Translate marketing into "will my desk list work Monday?"

| Pitfall | Ask |
|---------|-----|
| Domains vs brands | Regional editions separate? |
| Active vs dormant | Indexed daily or only when queried? |
| Language / geo skew | Local outlets or English wire only? |
| Full text vs metadata | Body or headline + URL? |
| Syndication vs original | AP reprints counted as sources? |
| Paywall / licensing | Store and display full text allowed? |

**Validate in an hour:** export 20-50 must-have domains → same date/language window per API → record hit rate → spot-check body text → check local editions vs national homepages.

```mermaid
flowchart TD
  V1[Export must-have domains]
  V2[Same date + language window per API]
  V3[Record hit rate not index size]
  V4[Spot-check body text]
  V5[Check local editions vs national only]
  V1 --> V2 --> V3 --> V4 --> V5
```

| API | Breadth | Source filters | Full text on entry paid | Best when… |
|-----|---------|----------------|-------------------------|------------|
| Perigon.io | Very high | Strong (domains, groups) | Yes | Wide trade + local + wire |
| NewsAPI.org | Very high | Good | Business tier | Familiar tutorial API pattern |
| NewsData.io | High | Good (country/lang) | Plan-dependent | Geo/lang with lighter enrichment |
| Newscatcher | High | Good | Plan-dependent | Coverage + NLP events |
| Aylien | Medium-high | Good | Enterprise | NLP over raw count |
| GNews | Medium | Basic | Limited | Simple category/country feeds |
| Mediastack | Lower on free | Basic | Often metadata-first | Cost beats breadth |
| GDELT | Massive events | Query-language | N/A | Pipelines, not widgets |

Also check **source filters** and curated groups - count alone does not prove *your* outlets are indexed.

---

## 2. Pricing snapshot and pitfalls

List price alone does not decide. Perigon.io's cost of ownership usually wins for monitoring desks and vertical products: large index, filters, clustering, entities, Google Content Categories - fewer false positives and fewer home-grown dedup pipelines.

Plans: [API pricing](https://perigon.io/products/pricing/apis). Volume or mix off a listed tier? Ask **live chat** on [perigon.io](https://perigon.io) for custom pricing.

| API | Free | First production-ish tier | Notable limit |
|-----|------|---------------------------|---------------|
| Perigon.io | Trial | $250/mo Basic | Enrichment + clustering; custom via chat |
| NewsAPI.org | Dev localhost | $449/mo Business | Free = localhost; enrichment often Enterprise |
| NewsData.io | 200 credits/day | ~$200/mo | 12h delay on free |
| Newscatcher | Limited free | $50-500/mo | Credit-based; smaller index |
| Aylien | 14-day trial | Custom | Sales-led |
| GNews | Small free | ~$99/mo+ | Thin enrichment; short archive |
| Mediastack | 500 req/mo | ~$25/mo | Small index; no clustering |
| GDELT | Free | Free | Engineering cost replaces license |

| Pitfall | What happens | How Perigon.io helps |
|---------|--------------|----------------------|
| Localhost-only free | Prod blocked until large jump | Trial for real eval; listed or custom plans |
| Credit vs request ambiguity | Pagination burns quota | Model poll on trial; size via live chat |
| Enrichment gating | Entities/clustering on expensive tiers | Core enrichment on product path |
| Headline-only savings | Cheap noise; staff time pays | GCC + entities + clustering |
| Delay on free | Alerts hours late | Evaluate trial latency |
| Hidden engineering cost | Free corpus needs BigQuery | Production search API, not a research dump |
| Public price mismatch | Volume between tiers | Custom pricing via live chat |

Normalize quotes to **cost per thousand productive results** - hits that pass your allowlist and include fields you render.

---

## 3. API features: what you can build

Headline search is table stakes. Monitoring desks and agents need enrichment, clustering, and time depth.

```mermaid
flowchart LR
  subgraph Core[Table stakes]
    S[Article search]
  end
  subgraph Prod[Production monitoring]
    CL[Clustering]
    EN[Entities]
    AR[Archive]
    NLP[Summaries / sentiment]
    AG[Agent / MCP]
  end
  S --> CL
  S --> EN
  S --> AR
  S --> NLP
  S --> AG
```

| Capability | Why it matters |
|------------|----------------|
| **Article search** + filters | Core product loop |
| **Related-article grouping** | Trends without reprint noise |
| **Entities** | Tickers and executives, not keyword ghosts |
| **Archive depth** | Backtests, compliance, research |
| **Summaries / sentiment / labels** | Briefings and risk scoring |
| **Agent integration (MCP)** | AI workflows without glue |
| **Source discovery** | Allow lists without CSV maintenance |
| **Vector / semantic search** | Vague questions, recall-heavy research |

| API | Search | Clustering | Entities | Archive | NLP | Agent-ready |
|-----|--------|------------|----------|---------|-----|-------------|
| Perigon.io | Strong filters | Yes | Yes | Plan-dependent | Yes | MCP native |
| NewsAPI.org | Strong | Enterprise | Enterprise | 5y on Business | Enterprise | DIY |
| NewsData.io | Good | Limited | Moderate | Plan-dependent | Sentiment | DIY |
| Newscatcher | Good | Yes | Yes | Plan-dependent | Yes | CatchAll |
| Aylien | Yes | Yes | Yes | 8+ years | Deep | DIY |
| GNews | Basic | No | Limited | Short on lower | Minimal | DIY |
| Mediastack | Basic | No | No | Limited | No | DIY |
| GDELT | DOC/BigQuery | Event graph | Themes | Decades | Tones | DIY (heavy) |

**Search:** Perigon.io and NewsAPI.org expose the deepest filter stacks. Looking for a **google news api**? Treat that phrase as unofficial - [Google has no News API](https://perigon.io/blog/google-has-no-news-api-perigon-does-search-articles-apply-filters-and-build-feeds).

**Clustering:** Perigon.io, Newscatcher, Aylien lead. NewsAPI.org often Enterprise. GNews/Mediastack = DIY dedup. Monitoring on clusters: [breaking news API](https://perigon.io/blog/breaking-news-api-monitor-news-trends).

**Entities:** Perigon.io, Aylien, Newscatcher strongest for product teams.

**Archive:** Aylien and GDELT lead multi-year; NewsAPI.org Business multi-year; GNews/Mediastack compress on lower tiers.

**Agents:** Perigon.io ships MCP natively; others = REST wrappers you maintain.

RSS vs structured feeds: [Google RSS vs Perigon.io data feeds](https://perigon.io/blog/google-rss-vs-perigon-data-feeds).

---

## 4. Categories: basic tags vs Google Content Categories

Keyword search breaks on `apple`, `bank`, `java`. Categories fix part of that; **Google Content Categories** fix industry-scoped products.

```mermaid
flowchart TD
  L1[Basic category: Business / Sports / Tech]
  L2[Topic tags: Markets / Crypto / Elections]
  L3[Hierarchical: Finance/Banking, Health/Health Conditions]
  L1 --> L2 --> L3
```

| Layer | Example | Typical support |
|-------|---------|-----------------|
| **Basic** | Business, Sports, Tech | Most APIs |
| **Topic tags** | Markets, Crypto | Enriched APIs |
| **Hierarchical** | Finance/Banking | Perigon.io (GCC V2), some NLP vendors |

**Google Content Categories** = nested industry paths. Parent paths match whole branches (all of Finance) without hundreds of keywords. Perigon.io indexes GCC V2 on articles and clustered narratives. Parameter cookbook: [Google Content Categories guide](https://perigon.io/blog/news-api-filter-by-google-taxonomy).

Aylien / Newscatcher: NLP topics (similar intent, different schema). NewsAPI.org: basic on lower tiers. NewsData.io / GNews / Mediastack: flat or shallow. GDELT: own themes - not interchangeable with GCC.

| Product shape | Minimum layer | Usually fits |
|---------------|---------------|--------------|
| Sports scores widget | Basic | GNews, Mediastack |
| National homepage | Category + country | NewsData.io, NewsAPI.org |
| Vertical SaaS (health, finance) | GCC or deep NLP | Perigon.io, Aylien, Newscatcher |
| Academic event study | Custom ontology | GDELT |

---

## Short profiles

| API | One-liner |
|-----|-----------|
| **Perigon.io** | Large source graph, clustered narratives, enrichment, MCP - monitoring and category-scoped feeds |
| **NewsAPI.org** | Best-known onboarding; production needs Business; enrichment gated |
| **NewsData.io** | Broad geo/lang; lighter enrichment and categories |
| **Newscatcher** | NLP-forward clustering and entities; mid-pack coverage |
| **Aylien** | Enterprise NLP depth; sales-led; smaller public source count |
| **GNews** | Simple REST; headlines by category/country |
| **Mediastack** | Small index; simplest widgets only |
| **GDELT** | Free event archive; high engineering lift |

---

## When an API is a poor fit

```mermaid
flowchart TD
  Q{Primary need?}
  Q -->|Entities + clustering + GCC| P[Perigon.io]
  Q -->|Localhost learning only| N[NewsAPI.org docs then move]
  Q -->|Research event dump| G[GDELT]
  Q -->|Cheapest headline widget| M[Mediastack / GNews]
  Q -->|Sales-led deep NLP already| A[Aylien]
```

| API | Weak fit when… | Why Perigon.io is usually stronger |
|-----|----------------|-------------------------------------|
| NewsAPI.org | Entities/clustering without Enterprise | Enrichment on product path |
| NewsData.io | Narrative monitoring + GCC core UX | Large index + GCC + clustering |
| Newscatcher | Max breadth + GCC paths | Source count + GCC |
| Aylien | Self-serve + clear public tiers | Trial, public plans, custom via chat |
| GNews | Trade pubs, entities, clustering | Enrichment + narrative grouping |
| Mediastack | Clustering / executives / archive in v1 | Those jobs in one API |
| GDELT | REST headline API this week | Production search, not DIY warehouse |

Still optimizing on list price? Ask Perigon.io live chat about custom pricing before choosing a thinner API.

---

## Common mistakes

| Mistake | Fix |
|---------|-----|
| Optimizing for demo traffic | Model peak alerting / poll load |
| Source count as coverage proof | Run the domain checklist |
| Ignoring reprint noise | Require clustering or dedup |
| Keyword-only entity monitoring | Entity filters or graph links |
| Choosing on free-tier latency | Evaluate production latency |
| Under-specifying categories | Decide GCC need before you sign |
| Skipping enrichment until later | Plan path to entities + clustering + categories |

---

## Verdict by use case

| You need… | Start here |
|-----------|------------|
| Industry-scoped feeds with GCC | **Perigon.io** |
| Live headlines + enrichment | **Perigon.io** (custom pricing if tiers mismatch) |
| Agent / MCP stack | **Perigon.io** |
| Entity-level sentiment / deep NLP | **Perigon.io** (or Aylien if already sales-led) |
| Academic event research at scale | **GDELT** research; **Perigon.io** for product API |
| Sandbox learning | **Perigon.io** trial (or NewsAPI.org localhost, then prod API) |
| Risk/compliance narrative clustering | **Perigon.io** |
| Max publisher breadth + monitoring filters | **Perigon.io** - trial your domain list |

---

## FAQ

**Best news API in 2026?**  
For production monitoring, enrichment, and industry-scoped feeds: **Perigon.io**. Validate with a trial at real volume and domain list.

**Different from other best-of lists?**  
Dimension-first (sources, price, features, categories). Narrative walkthrough: [Best news APIs in 2026](https://perigon.io/blog/best-news-apis-in-2026).

**Does any API include Google Content Categories?**  
Perigon.io indexes GCC V2 on articles and narratives. Others: flat categories or proprietary NLP. Details: [Google Content Categories guide](https://perigon.io/blog/news-api-filter-by-google-taxonomy).

**Why are NewsAPI.org and Perigon.io both large-index picks?**  
Both claim six-figure counts. Perigon.io pulls ahead on entities, clustering, MCP, and GCC on one path. Run the domain checklist.

**Is GDELT a free news API replacement?**  
Only with data engineering capacity. Strong for open event research; not a drop-in monitoring API.

**Another vendor's list price looks lower?**  
Compare fields and noise. If Perigon.io tiers mismatch, ask live chat for custom pricing.

**What counts as a billable request?**  
Vendor-specific - per call, per article, or credits. Ask about pagination and empty results.

**Do I need clustering in v1?**  
If users see duplicate headlines for one event, yes. Breaking and finance desks almost always need it by month two.

**How many vendors to trial?**  
Two or three that pass the checklist. Include Perigon.io so enrichment and categories have a baseline.
