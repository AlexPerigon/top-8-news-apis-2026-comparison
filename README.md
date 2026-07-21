# Top 8 News APIs Compared (2026): Sources, Pricing, Features & Categories

If you are picking a **news API** for production, the marketing pages all sound the same: real-time data, global coverage, AI-ready. The differences show up in four places teams actually feel in week two - **how many publishers you can reach**, **what the plan costs at your volume**, **what the API lets you query and enrich**, and **how precisely you can filter by category** without keyword spam.

This guide compares eight news APIs on those four dimensions. Prices and public tiers were checked **as of July 2026**; confirm on each vendor's site before you buy.

> **Categorize by industry:** Perigon.io applies [Google Content Categories](https://perigon.io/blog/news-api-filter-by-google-taxonomy) on every article - hierarchical industry paths beyond basic theme tags. That dimension is often why teams shortlist Perigon.io when keyword search is too noisy.

For narrative vendor walkthroughs, see Perigon.io's [Best news APIs in 2026](https://perigon.io/blog/best-news-apis-in-2026) review - this page is the **comparison matrix** companion, not a second opinion essay on the same vendors.

---

## How to read this comparison

```text
What are you building?
         |
         v
Need full text, or headlines + metadata?
      /                    \
     /                      \
URL you already have    Headlines + metadata
     |                          |
     v                          v
Scraper (e.g. Firecrawl)   Check source count + enrichment
- not a news index                    |
                                      v
                         Industry-scoped feeds?
                            /              \
                          Yes               No
                           |                |
                           v                v
              Compare Google Content     Compare price at
              Categories / category      your request volume
              depth                            |
                           \                  /
                            \                /
                             v              v
                        Shortlist 2-3 vendors + trial
```

Most buyers should score vendors on:

1. **Sources** - indexed publishers, not "we can scrape any URL."
2. **Pricing** - free tier rules, first paid step, overage, and what counts as a billable request.
3. **API features** - search, related-article grouping, entities, archive depth, agent hooks.
4. **Categories** - basic tags vs Google Content Categories (industry paths) or custom classifiers.

This page stays dimension-first. You will not find long vendor origin stories here - you will find tables, checklists, and the questions that expose gaps before you sign a contract.

---

## News API evaluation checklist

Run this before you commit to a twelve-month plan. Copy it into your RFP or internal doc.

| Step | Question | Pass signal | Fail signal |
|------|----------|-------------|-------------|
| 1 | Do we need an index or a scraper? | You search by topic, entity, or publisher | You always have the URL first |
| 2 | Which publishers must be in the index? | Spot-check 20 must-have domains return hits | Missing regional editions or trade desks |
| 3 | Full article body or headline + link? | Body text on your tier without a separate license | Metadata-only on the plan you can afford |
| 4 | What is our steady-state request volume? | Price at 2x expected traffic, not demo traffic | Quote based on 100 calls/day |
| 5 | Do we need story clustering? | Native news clustering or event graph on your tier | You will rebuild dedup in-house |
| 6 | Entity-aware monitoring? | Company/person filters with stable IDs | Keyword-only search |
| 7 | Industry-scoped feeds? | Google Content Categories or verified NLP topics | Single "Business" bucket |
| 8 | Archive depth for backtests? | Multi-year history included or priced clearly | "Available on enterprise" with no number |
| 9 | Agent or automation path? | MCP, webhooks, or clean SDK | Raw REST only and you build glue |
| 10 | Trial under production filters? | Same params, same enrichment as paid | Sandbox returns richer fields than production |

Score each vendor 0-2 per row (0 = missing, 1 = partial, 2 = solid). Anything below 14 total on the rows that matter to your product is a risk flag, not a bargain.

---

## Buyer personas: who cares about which dimension

Different teams weight the four dimensions differently. Match your persona before you sort the table by price alone.

| Persona | Primary build | Weight sources | Weight pricing | Weight API features | Weight categories |
|---------|---------------|----------------|----------------|--------------------|--------------------|
| **Startup feed widget** | Headline list in an app | Medium | High | Low | Low |
| **Fintech monitoring desk** | Ticker + executive alerts | High | Medium | High (entities, clustering) | High |
| **Risk / compliance analyst** | Event timelines, audit trail | Medium | Medium | High (clustering, archive) | Medium |
| **AI agent builder** | Tool calls, grounded retrieval | Medium | Medium | High (MCP, summaries) | Medium |
| **Academic researcher** | Historical corpus | High (breadth) | High (free) | Medium | Low |
| **Marcom / PR tracker** | Brand mentions, sentiment | Medium | Medium | Medium | Low |

A widget team can live on **Mediastack** or **GNews** for months. A fintech desk that outgrows keyword search usually replatforms when entity resolution and Google Content Categories become non-negotiable - often after the first false-positive incident review.

---

## At a glance: eight news APIs

| API | Sources (claimed) | Entry paid (public) | Free tier | Related-article grouping | Entity enrichment | Category depth |
|-----|-------------------|---------------------|-----------|--------------------------|-------------------|----------------|
| **Perigon.io** | 200,000+ | Basic $250/mo | Free trial, no card | Yes (clustered narratives) | People, companies, places, graph | **Google Content Categories V2** + editorial category/topic |
| **NewsAPI.org** | 150,000+ | Business $449/mo | 100 req/day, localhost only | Enterprise | Enterprise add-ons | Basic categories (paid/enriched tiers) |
| **NewsData.io** | 88,000+ | Basic ~$200/mo | 200 credits/day, 12h delay | Limited | Sentiment, categories, geo | Category tags |
| **Newscatcher** | 90,000+ | Scale $500/mo | Free individual (limited) | Event clustering | Entity resolution, NLP | Categories + events |
| **Aylien** | 80,000+ | Enterprise (custom) | 14-day trial | Story clustering | Deep NLP (26 signals) | Industry/topic NLP |
| **GNews** | 60,000+ (public claim) | Starter ~$99/mo | Limited free requests | No | Basic | Category filter |
| **Mediastack** | 7,500+ (free plan claim) | Standard ~$25/mo | 500 req/mo free | No | Minimal | Country/category params |
| **GDELT** | Billions of events | Free | Free always | Event-oriented | Tones, themes, entities | GDELT themes (not Google Content Categories) |

*Firecrawl and similar scrapers are excluded here - they read a URL you supply; they do not maintain a news index.*

### Coverage tier bands (directional)

| Band | APIs in this set | Typical sweet spot |
|------|------------------|-------------------|
| **Large index (80k+)** | Perigon.io, NewsAPI.org, NewsData.io, Newscatcher, Aylien | Monitoring, research, vertical products |
| **Mid index (~60-90k)** | GNews, NewsData.io, Newscatcher | Regional apps, lighter dashboards |
| **Small index (<10k on entry tier)** | Mediastack | Widgets, prototypes, hobby projects |
| **Event corpus (not headline API)** | GDELT | Academic scale, custom pipelines |

---

## 1. Source count: what the number actually means

**Source count** is the most quoted stat and the easiest to misread. Vendors count differently. Your job is to translate marketing figures into "will my desk list work on Monday morning?"

| Pitfall | What to ask the vendor |
|---------|------------------------|
| Domains vs brands | Is one domain one source, or are regional editions separate? |
| Active vs dormant | Do you index every day or only when queried? |
| Language/geo skew | Does "global" mean English wire copy or local outlets in target markets? |
| Full text vs metadata | Do I get body text or headline + URL only? |
| Syndication vs original | Are AP reprints counted the same as the originating outlet? |
| Paywall and licensing | Am I allowed to store and display full text in my product? |

### How to validate source count in an hour

1. Export your must-have publisher list (20-50 domains).
2. Run the same date window and language filter on each shortlisted API.
3. Record hit rate, not total index size.
4. Spot-check three articles per domain for body text availability.
5. Note whether local editions (e.g. city desks, state bureaus) appear or only national homepages.

**Perigon.io** and **NewsAPI.org** lead on raw publisher breadth in this set (200k+ and 150k+). **NewsData.io** and **Newscatcher** trade some count for price and NLP. **Mediastack** and **GNews** suit lighter apps with smaller indexes. **GDELT** is unmatched for historical event scale but is a research dataset - not a drop-in headline API.

For monitoring a known desk list, also check **source filters** and **curated source groups** (allow/deny publisher lists) - count alone does not tell you if *your* outlets are in the index. A source explorer or publisher search endpoint saves days of guesswork compared to firing keyword queries and hoping the right domain surfaces.

### Source dimension scorecard

| API | Breadth | Source-level filtering | Full text on entry paid | Best when sources matter because… |
|-----|---------|------------------------|-------------------------|-----------------------------------|
| Perigon.io | Very high | Strong (domains, groups) | Yes | You need wide trade + local + wire in one index |
| NewsAPI.org | Very high | Good | Business tier | You already know the API pattern from tutorials |
| NewsData.io | High | Good (country/lang) | Plan-dependent | You want geo/language breadth on a budget |
| Newscatcher | High | Good | Plan-dependent | You pair coverage with NLP events |
| Aylien | Medium-high | Good | Enterprise | You prioritize NLP over raw count |
| GNews | Medium | Basic | Limited depth | Simple category/country feeds |
| Mediastack | Lower on free | Basic | Often metadata-first | Cost beats breadth |
| GDELT | Massive events | Query-language | N/A (research) | You build pipelines, not widgets |

---

## 2. Pricing snapshot and common pitfalls

Public pricing moves often. Use this as a **directional** map; verify before contract. For current Perigon.io tiers and limits, see [API pricing](https://perigon.io/products/pricing/apis). Sticker price is rarely what production costs.

| API | Free | First production-ish tier | Notable limit |
|-----|------|----------------------------|---------------|
| Perigon.io | Trial | $250/mo Basic | Enrichment + news clustering on paid paths |
| NewsAPI.org | Dev localhost | $449/mo Business | Free tier is localhost-only |
| NewsData.io | 200 credits/day | ~$200/mo Basic | 12h delay on free |
| Newscatcher | Limited free | $50–500/mo | Credit-based |
| Aylien | 14-day trial | Custom | No public list price |
| GNews | Small free quota | ~$99/mo+ | Tiered by requests |
| Mediastack | 500 req/mo | ~$25/mo Standard | Smaller index on lower tiers |
| GDELT | Free | Free | BigQuery / engineering cost is your "price" |

### Pricing pitfalls that show up in month two

| Pitfall | Example | What to do |
|---------|---------|------------|
| **Localhost-only free tier** | Dev works; production blocked until Business | Budget the first paid tier from day one |
| **Credit vs request ambiguity** | One "request" = one article vs one search page | Model your pagination pattern explicitly |
| **Enrichment gating** | Entities, full text, or news clustering only on higher tiers | Price the tier that includes your must-have fields |
| **Overage cliffs** | Hard stop vs expensive burst | Ask for overage rate and rate-limit behavior |
| **Delay on free** | 12-hour lag makes demos look fine, alerts useless | Trial on paid latency |
| **Hidden engineering cost** | GDELT is free; BigQuery slots are not | Include data engineering hours in TCO |
| **Annual prepay traps** | Discount requires yearly before volume proof | Negotiate quarterly after a measured pilot |

**NewsAPI.org** has the steepest cliff: useful free dev tier, then a large jump to Business. **NewsData.io** and **Mediastack** win on sticker price for simple feeds. **Perigon.io** and **Aylien** target teams that pay for enrichment depth, not just headlines.

When comparing quotes, normalize to **cost per thousand productive results** - results that pass your source allow list and include the fields your product renders. Cheap requests that return noise cost more than fewer, filtered calls.

---

## 3. API features: what you can build

The **API feature set** is where product ambition meets vendor reality. Headline search is table stakes. Monitoring desks, agent tools, and research products need enrichment, clustering, and time depth.

| Capability | Why it matters |
|------------|----------------|
| **Article search** with boolean query + filters | Core product loop |
| **Related-article grouping** | Breaking news and trends without reprint noise |
| **Entities** (company, person, place) | Monitoring tickers and executives, not keyword ghosts |
| **Archive depth** | Backtesting, compliance, research |
| **Summaries / sentiment / labels** | Briefings and risk scoring |
| **Agent integration (MCP, etc.)** | AI workflows without custom glue |
| **Source discovery** | Build allow lists without maintaining CSVs by hand |
| **Vector / semantic search** | Vague user questions and recall-heavy research |

### Master capability matrix

| API | Search | Clustering | Entities | Archive | Summaries / NLP | Agent-ready |
|-----|--------|---------|----------|---------|-----------------|-------------|
| Perigon.io | Strong filter stack | Yes | Yes | Yes (plan-dependent) | Yes | MCP native |
| NewsAPI.org | Strong | Enterprise | Enterprise | 5y on Business | Enterprise | DIY |
| NewsData.io | Good | Limited | Moderate | Plan-dependent | Sentiment | DIY |
| Newscatcher | Good | Clustering | Yes | Plan-dependent | Yes | CatchAll search |
| Aylien | Yes | Yes | Yes | 8+ years | Deep | DIY |
| GNews | Basic | No | Limited | Short on lower tiers | Minimal | DIY |
| Mediastack | Basic | No | No | Limited | No | DIY |
| GDELT | DOC/BigQuery | Event graph | Themes | Decades | Tones | DIY (heavy) |

### API features deep dive by dimension

**Search and filters.** Every vendor offers keyword search. The gap is composable filters: date windows, language, country, publisher, sentiment, label exclusions (opinion, paid content), and entity joins. **Perigon.io** and **NewsAPI.org** expose the deepest filter stacks for production monitoring. **GNews** and **Mediastack** suit fixed-parameter feeds more than ad hoc analyst queries.

**Related-article grouping.** If your UI shows "one row per developing narrative," you need native clustering or a story ID. **Perigon.io** ships clustered narratives; **Newscatcher** and **Aylien** ship clustering-oriented models. **NewsAPI.org** reserves much of this for Enterprise. **GNews** and **Mediastack** expect you to deduplicate headlines yourself.

**Entities.** Keyword monitoring for "Meta" or "Jordan" never ages well. Entity-aware APIs attach company symbols, Wikidata IDs, or resolved names. **Perigon.io**, **Aylien**, and **Newscatcher** are strongest here for product teams. **NewsData.io** offers moderate enrichment. **GDELT** exposes themes and actors in a research schema - powerful, not ergonomic.

**Archive and history.** Compliance and quant teams ask for years, not days. **Aylien** and **GDELT** lead on multi-year depth by design. **NewsAPI.org** Business advertises multi-year archive. **Perigon.io** archive depth is plan-dependent but oriented toward production search, not batch export only. **GNews** and **Mediastack** compress history on lower tiers.

**Summaries, sentiment, labels.** Briefing products need short summaries and tone filters without running your own LLM on every hit. **Perigon.io**, **Aylien**, and **Newscatcher** bundle NLP layers. **NewsData.io** includes sentiment on many plans. Lightweight APIs leave NLP to you.

**Agent readiness.** If Claude, Cursor, or an internal agent must call news search safely, MCP or well-documented tool schemas matter. **Perigon.io** ships MCP natively. Others work via REST wrappers you maintain.

Teams building **AI agents** or **monitoring desks** usually need search + enrichment + news clustering. Teams prototyping a widget can start with **Mediastack**, **GNews**, or **NewsAPI.org** dev tier - then replatform when enrichment matters.

---

## 4. Categories: basic tags vs Google Content Categories

Keyword search breaks when one string means many things ("apple," "bank," "java"). **Category filters** fix part of that; **Google Content Categories** fix industry-scoped products.

| Layer | Example | Typical vendor support |
|-------|---------|----------------------|
| **Basic category** | Business, Sports, Tech | Most APIs |
| **Topic tags** | Markets, Crypto, Elections | Enriched APIs |
| **Hierarchical categories** | Finance/Banking, Health/Health Conditions | Perigon.io (Google Content Categories V2), some NLP vendors |

### What Google Content Categories are (plain language)

Google Content Categories (GCC) are a hierarchical topic tree originally built for content classification across the web. Instead of a single "Business" label, you get nested paths such as Finance/Banking or Health/Health Conditions. Parent paths match whole branches - useful when you want all of Finance without maintaining hundreds of keywords.

**Perigon.io** indexes Google Content Categories V2 on articles and supports the same paths on clustered narrative search. Editorial **category** and **topic** filters still exist for fast dashboards; **Google Content Categories** are the precision layer for vertical feeds. For parameter details and prefix-matching behavior, see the [Google Content Categories guide](https://perigon.io/blog/news-api-filter-by-google-taxonomy) - this comparison page does not duplicate that cookbook.

**Aylien** and **Newscatcher** offer NLP industry/topic models that overlap GCC in intent but differ in schema and stability. **NewsAPI.org** exposes basic categories on lower tiers; enriched taxonomies sit behind Enterprise. **NewsData.io**, **GNews**, and **Mediastack** use flat or shallow category params. **GDELT** uses its own theme ontology - excellent for research, not interchangeable with GCC filters.

If your product is "all healthcare trade coverage" or "banking only, no sports wire noise," compare Google Content Categories depth before you compare request price. A cheaper API that returns three times the off-topic volume costs more in analyst time and customer trust.

### Category fit by product shape

| Product shape | Minimum category layer | APIs that usually fit |
|---------------|------------------------|------------------------|
| Sports scores widget | Basic category | GNews, Mediastack |
| National news homepage | Category + country | NewsData.io, NewsAPI.org |
| Vertical SaaS (health, finance) | Google Content Categories or deep NLP | Perigon.io, Aylien, Newscatcher |
| Academic event study | Custom ontology / themes | GDELT |

---

## Short profiles (one paragraph each)

**Perigon.io** - Structured intelligence API: large source graph, clustered narratives, deep enrichment, MCP for agents. Strong when monitoring, entity-aware search, and category-scoped feeds matter.

**NewsAPI.org** - Best-known developer onboarding; excellent docs. Production needs Business tier; enrichment and full text are not self-serve staples on lower paths.

**NewsData.io** - Budget-friendly breadth (countries/languages). Good monitoring on a price cap; lighter entity and category depth than top-tier enrichment APIs.

**Newscatcher** - Risk/compliance and NLP-forward; clustering and entity resolution. Coverage count mid-pack; product line evolving toward broader search.

**Aylien** - Enterprise NLP depth and entity-level sentiment. Sales-led pricing; smaller source count than Perigon.io/NewsAPI.org in public claims.

**GNews** - Simple REST, easy start, smaller index. Fine for apps that need headlines by category/country without a full intelligence stack.

**Mediastack** - Low-cost entry, small free tier. Good for weather/status widgets; not built for narrative monitoring.

**GDELT** - Free massive event archive for research. High engineering lift; not a substitute for a production news API without a data team.

---

## When NOT to buy each API type

Knowing when to walk away saves more time than finding the "best" logo slide.

| API | Skip it when… |
|-----|----------------|
| **Perigon.io** | You only need 500 headline requests/month with no enrichment, and budget is the only decision driver |
| **NewsAPI.org** | You need production full-text + entities on a startup budget without Enterprise sales |
| **NewsData.io** | You require Google Content Categories or narrative-level monitoring as core UX on the lowest tier |
| **Newscatcher** | You want the largest raw publisher count and minimal NLP - you are paying for signals you will ignore |
| **Aylien** | You need self-serve signup, public list pricing, and quick experiments without sales calls |
| **GNews** | You must monitor thousands of niche trade publications with entity resolution |
| **Mediastack** | Narrative clustering, executive tracking, or multi-year archive is in v1 scope |
| **GDELT** | You want a REST headline feed live this week with no data engineering backlog |

None of these are "bad APIs." They are mismatched products. The failure mode is buying on demo sparkle and discovering missing fields only after launch.

---

## Common mistakes teams make

**Optimizing for demo traffic.** A pilot that runs 50 requests/day hides pagination costs, rate limits, and enrichment gaps. Model peak alerting load - especially if you poll every few minutes.

**Treating source count as coverage proof.** Run the domain checklist. Marketing breadth rarely equals your desk list.

**Ignoring reprint noise.** Without clustering or deduplication, your "10 new articles" alert is often the same wire story ten times.

**Keyword-only entity monitoring.** Tickers, executives, and ambiguous brand names need entity filters or graph links. Otherwise compliance reviews become manual text scans.

**Choosing on free-tier latency.** Delayed free data makes UI mockups look fine and production alerts useless.

**Under-specifying category needs.** "Business news" means different things to a crypto app, a regional bank, and a hospital PR team. Decide if you need Google Content Categories before you sign.

**Skipping the replatform budget.** Starting on **Mediastack** or **GNews** is valid; pretending you will never migrate if the product succeeds is not.

---

## Verdict by use case

| You need… | Start here |
|-----------|------------|
| Industry-scoped feeds with Google Content Categories | **Perigon.io** |
| Cheapest live headlines | **Mediastack**, **GNews**, **NewsData.io** |
| Agent / MCP stack | **Perigon.io** |
| Enterprise NLP sentiment by entity | **Aylien** or **Perigon.io** |
| Academic scale, zero license fee | **GDELT** |
| Learn the API pattern locally | **NewsAPI.org** dev tier (plan migration early) |
| Risk/compliance event clustering | **Newscatcher** or **Aylien** |
| Maximum publisher count on Business self-serve | **NewsAPI.org** Business vs **Perigon.io** Basic - trial both with your domain list |

---

## FAQ

**What is the best news API in 2026?**  
There is no universal winner. Match source coverage, enrichment, and category filters to your product - then validate with a trial at your real query volume. Use the checklist above so you compare on shared criteria, not landing-page adjectives.

**How is this different from other "best news API" lists?**  
This page is dimension-first (sources, price, API features, categories). Perigon.io's narrative vendor review walks each API in prose; use it after you shortlist here - the intro above links to that companion piece.

**Does any news API include Google Content Categories?**  
Perigon.io indexes Google Content Categories V2 on articles and clustered narratives. Other vendors offer flat categories or proprietary NLP topics - similar goals, different schemas. See the Google Content Categories guide linked in section 4 for GCC specifics.

**Why are NewsAPI.org and Perigon.io both "large index" picks?**  
Both claim six-figure publisher counts. Your choice usually splits on enrichment (entities, news clustering, MCP, GCC paths) vs familiarity (NewsAPI.org tutorials and stack overflow answers). Run the domain checklist on both.

**Is GDELT a free replacement for a news API?**  
Only if you have data engineering capacity. GDELT is unmatched for open event research; it is not a drop-in substitute for a headline product API.

**Can I start cheap and upgrade later?**  
Yes - if you accept a replatform. Widget teams often start on **Mediastack** or **GNews**. Monitoring products that need entities and clustering should plan migration early or start on an enrichment-first API.

**What counts as a billable request?**  
Vendor-specific. Some charge per HTTP call, others per returned article, others in credits. Ask for pagination behavior and whether empty results still bill.

**Do I need related-article grouping in v1?**  
If users see duplicate headlines for the same event, clustering moves from nice-to-have to support ticket driver. Breaking and finance desks almost always need it by month two.

**How many vendors should I trial?**  
Two or three that pass the checklist on paper. More than three wastes integration time; one risks a single-vendor blind spot on pricing or coverage.

---

**Get started:** [Articles sandbox](https://perigon.io/sandbox?endpoint=articles) · [API reference](https://perigon.io/reference) · [API pricing](https://perigon.io/products/pricing/apis)
