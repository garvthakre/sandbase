# SandBase data APIs · `economic-data/eu-dataset` to `eventbrite/popular-cities`

Page 17 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-16.md) · [Next page](api-18.md)

[Search all data APIs](https://sandbaseai.github.io/cli/catalog/#filters=type=api) · [Compare USD per call (1882 of 7680)](https://sandbaseai.github.io/cli/catalog/#filters=type=api&sort=call) · [Check free API quota](https://sandbaseai.github.io/cli/api-quota/) · [查询免费额度](https://sandbaseai.github.io/cli/zh/api-quota/)

Snapshot prices in USD. ~ marks a reference price. [Check current pricing](https://sandbaseai.github.io/cli/#inspect) before running a request.

[Browse by platform](../platforms/README.md) · [Search offline](../guides/offline-catalog.md)

| name | price (USD) | modes | description |
|---|---|---|---|
| [`economic-data/eu-dataset`](../models/economic-data/eu-dataset.md) | example: 0.12 | sync | Retrieve country-level statistical figures from a Eurostat dataset table across specified countries and time periods.… |
| [`economic-data/eu-inflation`](../models/economic-data/eu-inflation.md) | example: 0.027583 | sync | Retrieve monthly Harmonised Index of Consumer Prices (HICP) inflation rates across European countries and aggregates… |
| [`economic-data/us-cash-balance`](../models/economic-data/us-cash-balance.md) | example: 0.016791 | sync | Get daily cash account statements from the US Treasury, including opening balances, closing balances, deposits, and… |
| [`economic-data/us-debt`](../models/economic-data/us-debt.md) | example: 0.012 | sync | Get daily US federal debt totals and breakdowns by business day since April 1993. Filter records using optional start… |
| [`economic-data/us-debt-auctions`](../models/economic-data/us-debt-auctions.md) | example: 0.015354 | sync | List US Treasury auction results including security terms, issue dates, maturity dates, and coupon rates, with… |
| [`economic-data/us-debt-interest-rates`](../models/economic-data/us-debt-interest-rates.md) | example: 0.012 | sync | List average monthly interest rates on outstanding US Treasury securities filtered by security type and start date. |
| [`economic-data/us-treasury-exchange-rates`](../models/economic-data/us-treasury-exchange-rates.md) | example: 0.016791 | sync | Look up quarterly exchange rates reported by the US Treasury by country, currency name, or start date. |
| [`ed-gov/get-record`](../models/ed-gov/get-record.md) | ~0.001 | sync | Fetching full metadata, abstract, authors, subjects, and publication details for a known ERIC document ID. |
| [`ed-gov/search-records`](../models/ed-gov/search-records.md) | ~0.002 | sync | Finding peer-reviewed education research papers, policy reports, and literature reviews in ERIC. |
| [`edinet/documents`](../models/edinet/documents.md) | ~1e-05 | sync | List the corporate disclosure documents filed with Japan's EDINET on a given date, with document ID, filer, document… |
| [`eia/data`](../models/eia/data.md) | ~0.01 | sync | One page of observations from an EIA route (`<route>/data`) at a frequency, filtered by facet codes and a period… |
| [`eia/facet-values`](../models/eia/facet-values.md) | ~0.01 | sync | List every value of one facet on a route (for example `sectorid` on `electricity/retail-sales`, or `series` on… |
| [`eia/routes`](../models/eia/routes.md) | ~0.01 | sync | Navigate the EIA API v2 route hierarchy. |
| [`elevenlabs/get-api-endpoint`](../models/elevenlabs/get-api-endpoint.md) | ~0.01 | sync | Get parameter schemas, request body examples, responses, and server URLs for ElevenLabs endpoints using an endpoint… |
| [`elevenlabs/get-blog-post`](../models/elevenlabs/get-blog-post.md) | ~0.01 | sync | Get ElevenLabs blog post content and structured metadata in Markdown by submitting an article slug or full URL, with… |
| [`elevenlabs/get-help-article`](../models/elevenlabs/get-help-article.md) | ~0.01 | sync | Get Markdown content, category details, and character counts for ElevenLabs Help Center articles by article ID or URL,… |
| [`elevenlabs/get-model`](../models/elevenlabs/get-model.md) | ~0.01 | sync | Look up supported languages, character limits, operational status, and documentation for an ElevenLabs model using its… |
| [`elevenlabs/get-page`](../models/elevenlabs/get-page.md) | ~0.01 | sync | To read official guidance such as the models overview, latency tips, streaming or agent setup, ideally one section at… |
| [`elevenlabs/get-pricing`](../models/elevenlabs/get-pricing.md) | ~0.01 | sync | To answer what an ElevenLabs plan costs, how many credits or agent minutes it includes, annual pricing, or the… |
| [`elevenlabs/list-blog-posts`](../models/elevenlabs/list-blog-posts.md) | ~0.01 | sync | To see recent ElevenLabs announcements, launches and guides, then read one with get_blog_post. |
| [`elevenlabs/list-changelog`](../models/elevenlabs/list-changelog.md) | ~0.01 | sync | List ElevenLabs changelog entries with publication dates and Markdown text. Filter changes by text query and release… |
| [`elevenlabs/list-models`](../models/elevenlabs/list-models.md) | ~0.01 | sync | List ElevenLabs models with IDs, language support, character limits, and latency metrics. Filter the catalog by… |
| [`elevenlabs/list-pages`](../models/elevenlabs/list-pages.md) | ~0.01 | sync | List ElevenLabs developer documentation pages and API reference links. Filter entries by keyword query and section… |
| [`elevenlabs/search-docs`](../models/elevenlabs/search-docs.md) | ~0.01 | sync | Search ElevenLabs developer documentation, guides, and API endpoints by keyword query. Filter by section to retrieve… |
| [`elevenlabs/search-help-articles`](../models/elevenlabs/search-help-articles.md) | ~0.01 | sync | To find ElevenLabs support answers about billing, credits, plans, accounts, languages, voices, Studio and product… |
| [`eli-gov-pl/get-act`](../models/eli-gov-pl/get-act.md) | ~0.002 | sync | Look up metadata, validity status, keywords, and official document links for a Polish legislative act by publisher… |
| [`eli-gov-pl/get-references`](../models/eli-gov-pl/get-references.md) | ~0.002 | sync | Tracing which acts amend, repeal, or form the legal basis of a specific Polish statute or regulation. |
| [`eli-gov-pl/list-publishers`](../models/eli-gov-pl/list-publishers.md) | ~0.002 | sync | Discovering valid ELI publisher codes and year ranges before searching or retrieving Polish legislation. |
| [`eli-gov-pl/search-acts`](../models/eli-gov-pl/search-acts.md) | ~0.002 | sync | Finding Polish laws, regulations, and announcements matching a topic, year, or publisher with pagination. |
| [`ema-europa-eu/applications`](../models/ema-europa-eu/applications.md) | ~0.01 | sync | List applications for new human medicines under evaluation by EMA's CHMP, from EMA's monthly list: INN or common name,… |
| [`ema-europa-eu/documents`](../models/ema-europa-eu/documents.md) | ~0.01 | sync | List EMA documents for centrally authorised medicines: EPAR public assessment reports, product information (SmPC and… |
| [`ema-europa-eu/medicines`](../models/ema-europa-eu/medicines.md) | ~0.01 | sync | Search medicines evaluated through EMA's centralised procedure (EU EPAR medicine pages): name, EMA product number,… |
| [`ema-europa-eu/opinions`](../models/ema-europa-eu/opinions.md) | ~0.01 | sync | Search the outcomes of EMA's scientific committees on centralised applications: CHMP (human) and CVMP (veterinary)… |
| [`ema-europa-eu/orphan-designations`](../models/ema-europa-eu/orphan-designations.md) | ~0.01 | sync | Search EU orphan designations: EU/3 designation number, active substance, the rare condition (intended use), status… |
| [`ema-europa-eu/shortages`](../models/ema-europa-eu/shortages.md) | ~0.01 | sync | Search medicine supply shortages assessed by EMA: medicine, INN, status (Shortage ongoing, Shortage resolved, Medicine… |
| [`endoflife-date/product`](../models/endoflife-date/product.md) | ~0.01 | sync | Answer lifecycle questions across a product's versions: which versions are still supported, when a version reaches end… |
| [`endoflife-date/products`](../models/endoflife-date/products.md) | ~0.01 | sync | Find the endoflife.date product name for a technology (`postgres` → `postgresql`), or list every tracked product in a… |
| [`endoflife-date/release`](../models/endoflife-date/release.md) | ~0.01 | sync | Answer a single-version question such as "is Python 3.9 still supported?" or "when does Ubuntu 22.04 reach end of… |
| [`entp-hud/get-condo-comments`](../models/entp-hud/get-condo-comments.md) | ~0.01 | sync | A search_condos row has has_comments true (or you want to check), and you need the comment text for a condo_id /… |
| [`entp-hud/get-condo-project`](../models/entp-hud/get-condo-project.md) | ~0.01 | sync | You have a condo_id (and optionally a submission) from search_condos or a pasted f17condo-maint.cfm URL and need the… |
| [`entp-hud/search-condos`](../models/entp-hud/search-condos.md) | ~0.01 | sync | You need to find FHA-approved (or expired/rejected/withdrawn) condominium projects by location, name or id, or to… |
| [`eodhd/calendar-earnings`](../models/eodhd/calendar-earnings.md) | ~0.2 | sync | Find who reports earnings when, or one company's reported and upcoming earnings with actual EPS, consensus estimate,… |
| [`eodhd/calendar-ipos`](../models/eodhd/calendar-ipos.md) | ~0.2 | sync | List IPO filings, expected listings, and priced deals in a date window worldwide, with price range, offer price,… |
| [`eodhd/corporate-actions-dividends`](../models/eodhd/corporate-actions-dividends.md) | ~0.2 | sync | List dividends paid by one stock or fund: ex-date, declaration, record and payment dates, adjusted and unadjusted… |
| [`eodhd/corporate-actions-splits`](../models/eodhd/corporate-actions-splits.md) | ~0.2 | sync | List stock splits, reverse splits, and share reorganisations for one instrument with the exact ratio. |
| [`eodhd/exchanges-list`](../models/eodhd/exchanges-list.md) | ~0.2 | sync | List the exchanges EODHD covers, about 70, with the exchange code used as the ticker suffix, operating MICs, country,… |
| [`eodhd/exchanges-symbols`](../models/eodhd/exchanges-symbols.md) | ~0.2 | sync | List every active or delisted ticker on one exchange, or check whether specific codes are covered there with symbols. |
| [`eodhd/fundamentals-company`](../models/eodhd/fundamentals-company.md) | ~0.2 | sync | Read company fundamentals for one listed stock, ETF, fund, or index on any of EODHD's 70+ exchanges, not only SEC… |
| [`eodhd/prices-eod`](../models/eodhd/prices-eod.md) | ~0.2 | sync | Read daily, weekly, or monthly OHLCV history with a split- and dividend-adjusted close for one stock, ETF, fund,… |
| [`eodhd/symbols-search`](../models/eodhd/symbols-search.md) | ~0.2 | sync | Resolve a company name, ticker, or ISIN to EODHD tickers, with exchange, type, country, currency, ISIN,… |
| [`epic-games/browse-discounted-games`](../models/epic-games/browse-discounted-games.md) | 0.03 / call | sync | Browses the Epic Games Store catalog filtered to discounted games only (priceTier=tierDiscounted). Supports the same… |
| [`epic-games/browse-games`](../models/epic-games/browse-games.md) | 0.03 / call | sync | Browses the Epic Games Store catalog with optional filtering and sorting. Returns paginated results with total count.… |
| [`epic-games/discover-something-new`](../models/epic-games/discover-something-new.md) | 0.03 / call | sync | Returns games from the Discover Something New section on the Epic Games Store homepage. These are recently highlighted… |
| [`epic-games/free-games`](../models/epic-games/free-games.md) | 0.03 / call | sync | Returns all currently free and upcoming free games from the Epic Games Store free games promotion page. Each game… |
| [`epic-games/free-games-coming-soon`](../models/epic-games/free-games-coming-soon.md) | 0.03 / call | sync | Returns only games labeled COMING SOON from the Epic Games Store free games section. Filters out currently free games.… |
| [`epic-games/free-games-now`](../models/epic-games/free-games-now.md) | 0.03 / call | sync | Returns only games currently labeled FREE NOW from the Epic Games Store free games section. Filters out upcoming free… |
| [`epic-games/game-details`](../models/epic-games/game-details.md) | 0.03 / call | sync | Fetches full details for a specific game on the Epic Games Store by its URL slug. Returns description, pricing,… |
| [`epic-games/homepage-featured`](../models/epic-games/homepage-featured.md) | 0.03 / call | sync | Returns the hero/featured carousel items from the Epic Games Store homepage, including featured games, sales, and… |
| [`epic-games/news`](../models/epic-games/news.md) | 0.03 / call | sync | Returns recent news articles and blog posts from the Epic Games Store news section. Each article includes title,… |
| [`epic-games/popular-genres`](../models/epic-games/popular-genres.md) | 0.03 / call | sync | Returns popular game genre categories from the Epic Games Store browse page, including genre names, slugs, and… |
| [`epic-games/search-games`](../models/epic-games/search-games.md) | 0.03 / call | sync | Searches for games by keyword in the Epic Games Store catalog. Returns up to 20 matching results sorted by relevancy. |
| [`epic-games/top-new-releases`](../models/epic-games/top-new-releases.md) | 0.03 / call | sync | Returns games from the Top New Releases section on the Epic Games Store homepage. These are recently released titles… |
| [`epoch/get-model`](../models/epoch/get-model.md) | ~0.002 | sync | Inspecting full training compute, hardware, parameters, cost, and references for a named AI model. |
| [`epoch/search-gpu-clusters`](../models/epoch/search-gpu-clusters.md) | ~0.002 | sync | Finding AI data center clusters, GPU counts, H100-equivalent compute, power capacity, and hardware costs. |
| [`epoch/search-models`](../models/epoch/search-models.md) | ~0.002 | sync | Finding AI models with training compute, parameter counts, hardware, and release dates from Epoch AI. |
| [`esaj-tjsp-jus-br/get-case`](../models/esaj-tjsp-jus-br/get-case.md) | ~0.01 | sync | After search_cases, or when you already have a CNJ number or a show.do URL. |
| [`esaj-tjsp-jus-br/get-case-movements`](../models/esaj-tjsp-jus-br/get-case-movements.md) | ~0.01 | sync | For the procedural history of a case found with search_cases or get_case. |
| [`espn/athlete-gamelog`](../models/espn/athlete-gamelog.md) | 0.06 / call | sync | Get game-by-game stats for an athlete with monthly breakdowns, totals, and averages. Stats labels are sport-specific.… |
| [`espn/athlete-overview`](../models/espn/athlete-overview.md) | 0.03 / call | sync | Get comprehensive athlete data including season/career stats, fantasy projections, recent news, awards, and expert… |
| [`espn/athlete-profile`](../models/espn/athlete-profile.md) | 0.03 / call | sync | Get detailed athlete profile including biographical info, team, injuries, contracts, and status. Returns physical… |
| [`espn/boxscore`](../models/espn/boxscore.md) | ~0.01 | sync | Get player-level box score stats for a game (shots on goal, passing/rushing/receiving yards, points, rebounds,… |
| [`espn/event`](../models/espn/event.md) | ~0.01 | sync | Read a specific game/match (status, score, team statistics, goals with scorers and assists, cards, substitutions,… |
| [`espn/futures`](../models/espn/futures.md) | ~0.01 | sync | Read current betting odds (American format) for a team or player to win a title, make the Final Four or playoffs, win… |
| [`espn/injuries`](../models/espn/injuries.md) | ~0.01 | sync | Check NHL, NFL, NBA, MLB or WNBA injuries (Out, IR, day-to-day, questionable) before a game, for tonight's clubs,… |
| [`espn/leaders`](../models/espn/leaders.md) | ~0.01 | sync | Find a football (soccer) league's top scorers or assist leaders (Torjäger, Golden Boot race) for the current or a past… |
| [`espn/leagues`](../models/espn/leagues.md) | ~0.01 | sync | Start here to discover `sport` and `league` slugs before calling scoreboard, teams, standings or search. |
| [`espn/news`](../models/espn/news.md) | 0.03 / call | sync | Get latest news articles and headlines for a specific league. Returns articles with full metadata including… |
| [`espn/player`](../models/espn/player.md) | ~0.01 | sync | Read a player's bio and season-by-season statistics after finding the athlete_id in roster or search. |
| [`espn/player-season-stats`](../models/espn/player-season-stats.md) | ~0.01 | sync | Pull soccer player season metrics across offensive, defensive, and goalkeeping categories by athlete ID, league slug,… |
| [`espn/power-index`](../models/espn/power-index.md) | ~0.01 | sync | Read ESPN's BPI/FPI rating, projected record, projected tournament seed/S-curve position, playoff and title… |
| [`espn/roster`](../models/espn/roster.md) | ~0.01 | sync | Get athlete_id values and roster details for a team; feed athlete_id to `player`. |
| [`espn/scoreboard`](../models/espn/scoreboard.md) | 0.03 / call | sync | Get live scores, final results, and upcoming fixtures for any supported league. |
| [`espn/search`](../models/espn/search.md) | 0.06 / call | sync | Search for athletes and teams across all sports. Returns matching results with IDs for use in other endpoints. When… |
| [`espn/search-news`](../models/espn/search-news.md) | 0.03 / call | sync | Search ESPN news articles about a topic within a league using the site's article search. |
| [`espn/standings`](../models/espn/standings.md) | 0.03 / call | sync | Get current standings/rankings for a league, organized by conference/division with full statistics. Season type '2'… |
| [`espn/team`](../models/espn/team.md) | ~0.01 | sync | Read a team's record, standing and next fixture by team_id. |
| [`espn/team-roster`](../models/espn/team-roster.md) | 0.03 / call | sync | Get full roster for a team including player profiles, injuries, and contract details. Each athlete includes… |
| [`espn/team-schedule`](../models/espn/team-schedule.md) | ~0.01 | sync | List a team's fixtures and results with event_ids for `event`. |
| [`espn/teams`](../models/espn/teams.md) | 0.03 / call | sync | Get all teams for a given league with IDs, names, logos, and links. Returns a complete roster of teams participating… |
| [`etimad/get-tender`](../models/etimad/get-tender.md) | ~0.01 | sync | After search_tenders, to read one tender's full public notice. |
| [`etimad/list-lookups`](../models/etimad/list-lookups.md) | ~0.01 | sync | To get valid ids for search_tenders, search_announcements, search_prequalifications and search_future_projects… |
| [`etimad/search-announcements`](../models/etimad/search-announcements.md) | ~0.01 | sync | To list direct-buy / limited-tender notices, which are not in search_tenders. |
| [`etimad/search-future-projects`](../models/etimad/search-future-projects.md) | ~0.01 | sync | To see procurement an agency plans to tender, before a tender is published. |
| [`etimad/search-prequalifications`](../models/etimad/search-prequalifications.md) | ~0.01 | sync | To list pre-qualification invitations (a separate surface from tenders and announcements). |
| [`etimad/search-tenders`](../models/etimad/search-tenders.md) | ~0.01 | sync | To find tenders by keyword/filters or to resolve a 12-digit reference number to its tender_id_string before calling… |
| [`etsy/category-listings`](../models/etsy/category-listings.md) | ~0.00107 | sync | List product listings from a specified Etsy category path. Returns item titles, URLs, current and original pricing,… |
| [`etsy/listing`](../models/etsy/listing.md) | ~0.01 | sync | You have a listing id or an etsy.com/listing/{id}/ URL. |
| [`etsy/listing-variations`](../models/etsy/listing-variations.md) | ~0.01 | sync | A listing shows has_variation_pricing or you need the option values a buyer can pick. |
| [`etsy/product`](../models/etsy/product.md) | ~0.00187 | sync | Look up one Etsy listing by id and get its price, images, description, rating, reviews count, shop, category,… |
| [`etsy/reviews`](../models/etsy/reviews.md) | examples: 0.002084–0.01042 | sync | List customer feedback and ratings for a specific Etsy storefront using its shop name or URL. |
| [`etsy/search`](../models/etsy/search.md) | ~0.0009 | sync | Search Etsy listings by keyword, the same results an Etsy search or /market page shows, with optional sort, price… |
| [`etsy/search-suggestions`](../models/etsy/search-suggestions.md) | ~0.01 | sync | Expand or normalize a shopping query before looking for listings elsewhere. |
| [`etsy/shop`](../models/etsy/shop.md) | ~0.0009 | sync | Look up one Etsy shop by name and get its id, location, sales, active listings, rating, reviews count, followers,… |
| [`etsy/shop-listings`](../models/etsy/shop-listings.md) | ~0.0009 | sync | List one Etsy shop's active listings by shop name, a page at a time, and get title, price, original price and image… |
| [`etsy/shop-reviews`](../models/etsy/shop-reviews.md) | ~0.00203 | sync | List customer reviews for an Etsy shop by shop name, sorted newest first. Each record includes the star rating, review… |
| [`etsy/shop-sections`](../models/etsy/shop-sections.md) | ~0.01 | sync | You have a shop_id from a listing and want the shop's catalog structure and active listing counts. |
| [`etsy/similar-listings`](../models/etsy/similar-listings.md) | ~0.01 | sync | Fan out from one known listing to related listings. |
| [`euclinicaltrials-eu/search`](../models/euclinicaltrials-eu/search.md) | ~0.01 | sync | Find EU trials on a condition or medicine, from a sponsor, in an EU/EEA country, with a status or decided in a period,… |
| [`euclinicaltrials-eu/study`](../models/euclinicaltrials-eu/study.md) | ~0.01 | sync | You have an EU CT number (from search or a pasted euclinicaltrials.eu link) or a trial's NCT, EudraCT, ISRCTN or WHO… |
| [`eur-lex/law-act`](../models/eur-lex/law-act.md) | ~0.01 | sync | Look up EU legal act metadata, validity status, ELI identifiers, and dates by CELEX ID, document type, year, and… |
| [`eur-lex/law-act-text`](../models/eur-lex/law-act-text.md) | ~0.01 | sync | Full text of one EU legal act (by CELEX or type/year/number) in a chosen official language, taken from the… |
| [`eur-lex/law-official-journal`](../models/eur-lex/law-official-journal.md) | ~0.01 | sync | Acts published in the Official Journal of the EU on one date (the EUR-Lex OJ daily view), from Cellar: CELEX, series… |
| [`eur-lex/law-search`](../models/eur-lex/law-search.md) | ~0.01 | sync | Find EU documents whose English title contains every word of `query` (Cellar full-text index over titles, not body… |
| [`eur-lex/law-transposition`](../models/eur-lex/law-transposition.md) | ~0.01 | sync | National transposition measures (NIM) that Member States notified for one EU directive (by CELEX or type/year/number):… |
| [`eur-lex/tenders-tender`](../models/eur-lex/tenders-tender.md) | ~0.01 | sync | Get TED public procurement notice metadata by publication number, including buyer details, submission deadlines,… |
| [`eur-lex/tenders-tenders`](../models/eur-lex/tenders-tenders.md) | ~0.01 | sync | Search EU public procurement notices on TED (Tenders Electronic Daily) by full-text words, buyer country, CPV code,… |
| [`europa-eu/get-dataset`](../models/europa-eu/get-dataset.md) | ~0.002 | sync | Getting distribution formats and access URLs for an EU open dataset discovered via search_datasets. |
| [`europa-eu/list-institutions`](../models/europa-eu/list-institutions.md) | ~0.002 | sync | List official EU institutions and agencies by keyword. Retrieve titles, mandates, categories, and profile URLs with… |
| [`europa-eu/list-news`](../models/europa-eu/list-news.md) | ~0.002 | sync | Monitoring official EU policy announcements, legislative proposals, and newsroom stories. |
| [`europa-eu/search-datasets`](../models/europa-eu/search-datasets.md) | ~0.002 | sync | Finding European open government datasets across energy, climate, finance, transport, and public procurement. |
| [`europepmc/annotations`](../models/europepmc/annotations.md) | ~0.01 | sync | Get text-mined biomedical annotations and relationships from Europe PMC research articles by article ID or URL,… |
| [`europepmc/full-text`](../models/europepmc/full-text.md) | ~0.01 | sync | Read an article's methods, results or data-availability statement when `search` or `get` shows `full_text: available`. |
| [`europepmc/get`](../models/europepmc/get.md) | ~0.01 | sync | Read one paper's abstract and metadata, check whether it was retracted or has a published version, or find which… |
| [`europepmc/search`](../models/europepmc/search.md) | ~0.01 | sync | Start here to find papers or preprints on a topic, method, gene, dataset or grant, then call `get` for the abstract… |
| [`eurostat/city-price-parities`](../models/eurostat/city-price-parities.md) | ~0.01 | sync | The 'how expensive is EU city X relative to Brussels' question at half-year granularity. |
| [`eurostat/get-dataset`](../models/eurostat/get-dataset.md) | ~0.01 | sync | After search_datasets, to learn which dimensions and codes a dataset accepts before calling query_data. |
| [`eurostat/goods-trade-by-product`](../models/eurostat/goods-trade-by-product.md) | ~0.01 | sync | Questions like 'EU imports of HS 8541 from China by month this year' or 'German exports of HS 870380 to the US since… |
| [`eurostat/industrial-production-by-product`](../models/eurostat/industrial-production-by-product.md) | ~0.01 | sync | Questions like 'EU production value of plastic packaging by country' or 'how many tonnes of polyethylene bags did… |
| [`eurostat/price-level-indices`](../models/eurostat/price-level-indices.md) | ~0.01 | sync | The 'how expensive is country X relative to the EU' question. |
| [`eurostat/query-data`](../models/eurostat/query-data.md) | ~0.01 | sync | Any dataset code from search_datasets once get_dataset has shown its dimensions and codes. |
| [`eurostat/search-datasets`](../models/eurostat/search-datasets.md) | ~0.01 | sync | Start here to find a dataset code (for example 'price level indices' -> prc_ppp_ind_1, tec00120) before calling… |
| [`euvd-enisa-europa-eu/advisory`](../models/euvd-enisa-europa-eu/advisory.md) | ~0.01 | sync | You have an advisory id (RHSA-2025:1746, msrc_CVE-..., cisco-sa-...) or a euvd.enisa.europa.eu/advisory URL and want… |
| [`euvd-enisa-europa-eu/exploited`](../models/euvd-enisa-europa-eu/exploited.md) | ~0.01 | sync | Is a CVE in ENISA's EU KEV (or CISA KEV)? |
| [`euvd-enisa-europa-eu/latest`](../models/euvd-enisa-europa-eu/latest.md) | ~0.01 | sync | What did ENISA just post, mark critical or mark exploited? |
| [`euvd-enisa-europa-eu/search`](../models/euvd-enisa-europa-eu/search.md) | ~0.01 | sync | Find EUVD records for a product or vendor, list exploited or high-EPSS vulnerabilities, or find what an EU CSIRT… |
| [`euvd-enisa-europa-eu/vulnerability`](../models/euvd-enisa-europa-eu/vulnerability.md) | ~0.01 | sync | You have an EUVD id (EUVD-2021-34768), a CVE id or a euvd.enisa.europa.eu/vulnerability URL and need the EU view: the… |
| [`eventbrite/city-events`](../models/eventbrite/city-events.md) | example: 0.002459 | sync | List public events in an Eventbrite city by location slug, with optional filtering by category and search keyword. |
| [`eventbrite/city-featured-events`](../models/eventbrite/city-featured-events.md) | example: 0.002459 | sync | List featured events from specific city page sections on Eventbrite, including top, nearby, free, or nightlife listings. |
| [`eventbrite/city-venues`](../models/eventbrite/city-venues.md) | example: 0.045 | sync | List venues hosting events in a specified city, including addresses, geographic coordinates, and associated event… |
| [`eventbrite/event-categories`](../models/eventbrite/event-categories.md) | example: 0.0045 | sync | List the predefined event categories used by Eventbrite, including their internal slugs, display names, and rankings. |
| [`eventbrite/event-detail`](../models/eventbrite/event-detail.md) | example: 0.001 | sync | Look up full details for an individual Eventbrite event using its event ID or URL. Returns venue location, dates and… |
| [`eventbrite/events-by-date`](../models/eventbrite/events-by-date.md) | example: 0.002459 | sync | List Eventbrite events happening within relative timeframes such as today, this weekend, or this month. Filter… |
| [`eventbrite/free-events`](../models/eventbrite/free-events.md) | example: 0.002459 | sync | List free events on Eventbrite by location, category, and keyword. Returns event schedules, venue names, street… |
| [`eventbrite/free-events-by-date`](../models/eventbrite/free-events-by-date.md) | example: 0.002459 | sync | List free Eventbrite events filtered by date range, location, category, or keyword. Returns venue addresses,… |
| [`eventbrite/nearby-cities`](../models/eventbrite/nearby-cities.md) | example: 0.0045 | sync | List neighboring cities with active Eventbrite events based on a specified city location slug. |
| [`eventbrite/online-events`](../models/eventbrite/online-events.md) | example: 0.002459 | sync | List public virtual events on Eventbrite with options to filter by category and search keywords. |
| [`eventbrite/organizer-collections`](../models/eventbrite/organizer-collections.md) | example: 0.002459 | sync | List public event collections curated by an Eventbrite organizer using their organizer ID or profile URL. |
| [`eventbrite/organizer-detail`](../models/eventbrite/organizer-detail.md) | example: 0.002876 | sync | Get profile information, audience metrics, and event counts for an Eventbrite organizer using their organizer ID or… |
| [`eventbrite/organizer-events`](../models/eventbrite/organizer-events.md) | example: 0.002459 | sync | List events hosted by an Eventbrite organizer using their profile ID or URL. |
| [`eventbrite/popular-cities`](../models/eventbrite/popular-cities.md) | example: 0.0045 | sync | List featured Eventbrite cities along with their location slugs and rankings. Accepts an optional limit parameter to… |

Page 17 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-16.md) · [Next page](api-18.md)
