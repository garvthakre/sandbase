# SandBase data APIs · `brew-sh/get-cask` to `channel3-catalog/categories-all`

Page 7 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-6.md) · [Next page](api-8.md)

[Search all data APIs](https://sandbaseai.github.io/cli/catalog/#filters=type=api) · [Compare USD per call (1882 of 7680)](https://sandbaseai.github.io/cli/catalog/#filters=type=api&sort=call) · [Check free API quota](https://sandbaseai.github.io/cli/api-quota/) · [查询免费额度](https://sandbaseai.github.io/cli/zh/api-quota/)

Snapshot prices in USD. ~ marks a reference price. [Check current pricing](https://sandbaseai.github.io/cli/#inspect) before running a request.

[Browse by platform](../platforms/README.md) · [Search offline](../guides/offline-catalog.md)

| name | price (USD) | modes | description |
|---|---|---|---|
| [`brew-sh/get-cask`](../models/brew-sh/get-cask.md) | ~0.001 | sync | Inspecting a specific Homebrew macOS cask application by token or formulae.brew.sh URL. |
| [`brew-sh/get-formula`](../models/brew-sh/get-formula.md) | ~0.001 | sync | Inspecting a specific Homebrew CLI formula by name or formulae.brew.sh URL. |
| [`brew-sh/list-top-installs`](../models/brew-sh/list-top-installs.md) | ~0.002 | sync | Discovering popular Homebrew packages or searching install analytics by keyword. |
| [`brooksrunning/browse-category`](../models/brooksrunning/browse-category.md) | ~0.01 | sync | When you have a category id such as mens-shoes-road-running-shoes (the category URL path with slashes replaced by… |
| [`brooksrunning/list-products`](../models/brooksrunning/list-products.md) | ~0.01 | sync | Enumerate the whole US catalog (a few hundred masters) to feed product_detail; use search_products or browse_category… |
| [`brooksrunning/product-detail`](../models/brooksrunning/product-detail.md) | ~0.01 | sync | One known pid (from search_products, browse_category, list_products or a brooksrunning.com PDP URL). |
| [`brooksrunning/product-questions`](../models/brooksrunning/product-questions.md) | ~0.01 | sync | Questions people asked about a pid and the answers Brooks or other customers gave. |
| [`brooksrunning/product-reviews`](../models/brooksrunning/product-reviews.md) | ~0.01 | sync | Customer opinions and fit feedback for a pid. |
| [`brooksrunning/review-summary`](../models/brooksrunning/review-summary.md) | ~0.01 | sync | Aggregate rating and fit information for a pid; cheaper than paging product_reviews. |
| [`brooksrunning/search-products`](../models/brooksrunning/search-products.md) | ~0.01 | sync | Start here for a free-text query such as 'ghost' or 'trail shoes'. |
| [`brooksrunning/suggest`](../models/brooksrunning/suggest.md) | ~0.01 | sync | Get query autocomplete suggestions and matching product previews for Brooks Running search boxes using a text prefix… |
| [`bsd-sos-mo/get-entity`](../models/bsd-sos-mo/get-entity.md) | ~0.01 | sync | You have a business_entity_id from search_entities or get_registered_agent and need the full registration record,… |
| [`bsd-sos-mo/get-registered-agent`](../models/bsd-sos-mo/get-registered-agent.md) | ~0.01 | sync | You have a reg_agent_id from search_entities or get_entity and need the agent's address or the list of entities it… |
| [`bsd-sos-mo/search-entities`](../models/bsd-sos-mo/search-entities.md) | ~0.01 | sync | You know (part of) a Missouri business name or a charter number (LC1041362, LP0013885, FL001415560, 00123456 ...) and… |
| [`bseindia/get-company-results`](../models/bseindia/get-company-results.md) | ~0.01 | sync | Headline results for a company, or the detailed P&L lines of one filed quarter (qtrid from list_financial_results or… |
| [`bseindia/get-corporate-actions`](../models/bseindia/get-corporate-actions.md) | ~0.01 | sync | Dividend history, upcoming board meetings or annual report links for a scrip. |
| [`bseindia/get-price-history`](../models/bseindia/get-price-history.md) | ~0.01 | sync | Past prices and volumes for a scrip between two dates. |
| [`bseindia/get-quote`](../models/bseindia/get-quote.md) | ~0.01 | sync | You have a scrip code and need the current quote, identity or fundamentals of a listed equity. |
| [`bseindia/get-shareholding`](../models/bseindia/get-shareholding.md) | ~0.01 | sync | Promoter vs public holding of a company and the quarter ids BSE uses for it. |
| [`bseindia/list-announcements`](../models/bseindia/list-announcements.md) | ~0.01 | sync | Filings for one company over a period, or everything filed on a given day. |
| [`bseindia/list-financial-results`](../models/bseindia/list-financial-results.md) | ~0.01 | sync | Which companies filed quarterly/annual results recently, or the result filings of one company with their quarter ids… |
| [`bseindia/list-indices`](../models/bseindia/list-indices.md) | ~0.01 | sync | Current level of SENSEX or any other BSE index, or the list of index names and codes. |
| [`bseindia/search-securities`](../models/bseindia/search-securities.md) | ~0.01 | sync | Start here to resolve a company name or ticker to a 6-digit scrip code; every other function needs one. |
| [`builtin/suggest-job-titles`](../models/builtin/suggest-job-titles.md) | 0.01 / call | async | Returns up to 10 autocomplete suggestions for job title searches, matching the query prefix against Built In's job… |
| [`bundesbank-de/get-exchange-rates`](../models/bundesbank-de/get-exchange-rates.md) | ~0.002 | sync | Getting official daily EUR reference exchange rates published by the Deutsche Bundesbank / ECB without manually… |
| [`bundesbank-de/get-series`](../models/bundesbank-de/get-series.md) | ~0.002 | sync | Retrieving historical or latest observations for any Bundesbank statistical time series (exchange rates, German Bund… |
| [`bundesbank-de/list-dataflows`](../models/bundesbank-de/list-dataflows.md) | ~0.002 | sync | Discovering Bundesbank statistical dataset IDs (such as BBEX3 for exchange rates, BBSSY/BBSIS for bond yields, BBBK1… |
| [`bundesbank-de/list-publications`](../models/bundesbank-de/list-publications.md) | ~0.002 | sync | Tracking recent Deutsche Bundesbank monetary policy announcements, monthly report topics, executive speeches, research… |
| [`business-gov-au/get-grant`](../models/business-gov-au/get-grant.md) | ~0.002 | sync | Reading eligibility rules, funding amounts, and application details for a grant returned by list_grants. |
| [`business-gov-au/get-page`](../models/business-gov-au/get-page.md) | ~0.002 | sync | Reading full content of an Australian business guide, registration rule page, or news article. |
| [`business-gov-au/list-grants`](../models/business-gov-au/list-grants.md) | ~0.002 | sync | Discovering Australian federal, state, and territory business grants, rebates, and funding programs by keyword. |
| [`business-gov-au/list-news`](../models/business-gov-au/list-news.md) | ~0.002 | sync | Monitoring Australian small business compliance updates, cybersecurity guidance, and government announcements. |
| [`businessregistration-utah/check-name-availability`](../models/businessregistration-utah/check-name-availability.md) | ~0.01 | sync | Check whether a proposed Utah business name is already taken or close to an existing registration. |
| [`businessregistration-utah/get-entity`](../models/businessregistration-utah/get-entity.md) | ~0.01 | sync | You have a business_id (and reservation_id for a Name Reservation row) from search_entities and need the registration… |
| [`businessregistration-utah/get-filing-history`](../models/businessregistration-utah/get-filing-history.md) | ~0.01 | sync | You have a business_id from search_entities and need the chronological filings of the entity (formation, annual… |
| [`businessregistration-utah/list-lookup-values`](../models/businessregistration-utah/list-lookup-values.md) | ~0.01 | sync | You need the entity_type key for a search_entities filter or want to know which statuses and status details the… |
| [`businessregistration-utah/search-entities`](../models/businessregistration-utah/search-entities.md) | ~0.01 | sync | Find Utah entities by name, entity number, principal or registered agent and get their business_id for the detail… |
| [`bybit/derivatives-symbols`](../models/bybit/derivatives-symbols.md) | ~0.01 | sync | A lightweight symbol universe for discovering derivatives symbol names (filter with `query`). |
| [`bybit/funding-history`](../models/bybit/funding-history.md) | ~0.01 | sync | Funding rate history for a perpetual. |
| [`bybit/instrument`](../models/bybit/instrument.md) | ~0.01 | sync | After `prices` or `search` gave you a symbol, to read its trading rules. |
| [`bybit/klines`](../models/bybit/klines.md) | ~0.01 | sync | Price history for a derivatives symbol. |
| [`bybit/open-interest`](../models/bybit/open-interest.md) | ~0.01 | sync | Open interest trend for a perpetual. |
| [`bybit/premium-index`](../models/bybit/premium-index.md) | ~0.01 | sync | To see the recent premium of a perpetual over its index. |
| [`bybit/prices`](../models/bybit/prices.md) | ~0.01 | sync | The quickest read of mark price and index price for a known derivatives symbol such as KORUUSDT or SOXLUSDT. |
| [`bybit/search`](../models/bybit/search.md) | ~0.01 | sync | Start here to turn a ticker, coin or company name into Bybit symbol names: USDT_PERPETUAL.KORUUSDT -> KORUUSDT for… |
| [`bybit/spot-klines`](../models/bybit/spot-klines.md) | ~0.01 | sync | Spot or tokenized-stock price history. |
| [`bybit/tickers`](../models/bybit/tickers.md) | ~0.01 | sync | Last price and 24h change for spot, derivatives (future) and option symbols in one call, from the web app's aggregated… |
| [`bybit/tokenized-stocks`](../models/bybit/tokenized-stocks.md) | ~0.01 | sync | Discover tokenized stock symbols (SOXL-US, NVDA-US) and their prices; filter with `query` on ticker or company name. |
| [`bybit/tradfi-tickers`](../models/bybit/tradfi-tickers.md) | ~0.01 | sync | Discover TradFi symbols (XAUUSD, EURUSD, SOXL.s) and read their last price; filter with `query`. |
| [`campspot/get-park`](../models/campspot/get-park.md) | ~0.01 | sync | Details for a park found through search_parks, suggest_locations, list_parks' booking slugs or a pasted… |
| [`campspot/get-park-availability`](../models/campspot/get-park-availability.md) | ~0.01 | sync | After search_parks or get_park, to see which site types and campsites a park has free for given dates and what they… |
| [`campspot/list-parks`](../models/campspot/list-parks.md) | ~0.01 | sync | Enumerate every park on the marketplace or find a park by a word in its slug. |
| [`campspot/search-parks`](../models/campspot/search-parks.md) | ~0.01 | sync | Find parks near a place or coordinates, optionally for a date range and party. |
| [`campspot/suggest-locations`](../models/campspot/suggest-locations.md) | ~0.01 | sync | Turn free text ('Austin', 'Yellowstone', a park name) into coordinates or a park_id before search_parks or get_park. |
| [`canadabuys-canada-ca/get-tender`](../models/canadabuys-canada-ca/get-tender.md) | ~0.01 | sync | After search_open_tenders, or when a user pastes a… |
| [`canadabuys-canada-ca/search-awards`](../models/canadabuys-canada-ca/search-awards.md) | ~0.01 | sync | Who won federal contracts, for how much, from which department: competitive intelligence, supplier due diligence,… |
| [`canadabuys-canada-ca/search-open-tenders`](../models/canadabuys-canada-ca/search-open-tenders.md) | ~0.01 | sync | Search active Government of Canada tender notices by keyword, region, commodity code, or date to retrieve bid… |
| [`caniuse/get-feature`](../models/caniuse/get-feature.md) | ~0.01 | sync | Check browser compatibility, Baseline status, and adoption share for a specific feature_id or caniuse.com URL. |
| [`caniuse/get-feature-resources`](../models/caniuse/get-feature-resources.md) | ~0.01 | sync | Inspect specifications, polyfills, articles, and known browser issues for a Can I use feature ID. |
| [`caniuse/get-region-usage`](../models/caniuse/get-region-usage.md) | ~0.01 | sync | Get browser market share statistics and version adoption percentages by country using a two-letter ISO-3166 alpha-2… |
| [`caniuse/list-news`](../models/caniuse/list-news.md) | ~0.01 | sync | See recently added features and announcements on caniuse.com. |
| [`caniuse/search-features`](../models/caniuse/search-features.md) | ~0.01 | sync | Find Can I use feature IDs matching a CSS, HTML, or JavaScript feature query before calling get_feature. |
| [`capitoltrades/get-issuer`](../models/capitoltrades/get-issuer.md) | ~0.01 | sync | You have an issuer_id (from search_issuers, list_issuers or a trade row) or a pasted issuer URL. |
| [`capitoltrades/get-politician`](../models/capitoltrades/get-politician.md) | ~0.01 | sync | You have a politician_id (from list_politicians, a trade row or a pasted politician URL) and need the profile and… |
| [`capitoltrades/get-trade`](../models/capitoltrades/get-trade.md) | ~0.01 | sync | You have a tx_id (from search_trades or a pasted trade URL) and need the filing details. |
| [`capitoltrades/list-issuers`](../models/capitoltrades/list-issuers.md) | ~0.01 | sync | Which issuers Congress trades most, or browsing issuers by sector or market cap. |
| [`capitoltrades/list-politicians`](../models/capitoltrades/list-politicians.md) | ~0.01 | sync | Which members of Congress trade most or most recently, or finding a politician_id. |
| [`capitoltrades/search-issuers`](../models/capitoltrades/search-issuers.md) | ~0.01 | sync | You need an issuer_id for a company or ticker before filtering trades or reading the issuer. |
| [`capitoltrades/search-trades`](../models/capitoltrades/search-trades.md) | ~0.01 | sync | Recent US congressional stock purchases or sales, one politician's or one issuer's trades, trades by party, chamber,… |
| [`capterra/category-products`](../models/capterra/category-products.md) | 0.01 / call | async | Retrieve products listed within a specific software category. Returns product names, numeric IDs, URL slugs, and full… |
| [`capterra/product-details`](../models/capterra/product-details.md) | 0.01 / call | async | Retrieve detailed information about a specific software product, including description, overall rating, review count,… |
| [`capterra/product-reviews`](../models/capterra/product-reviews.md) | ~0.0077 | sync | Pull Capterra software reviews for any product: overall and sub-ratings, pros and cons, reviewer job title, company… |
| [`capterra/search-software`](../models/capterra/search-software.md) | 0.01 / call | async | Search for software products by keyword. Returns matching products with name, numeric ID, URL slug, and full URL. |
| [`carbon-arc/analysis-text-to-insight`](../models/carbon-arc/analysis-text-to-insight.md) | ~2 | sync | Answer a natural-language analytical question against Carbon Arc's hosted data panels and internal document archive… |
| [`carbon-arc/discovery-data-library`](../models/carbon-arc/discovery-data-library.md) | ~0.001 | sync | Search and inspect dataset tearsheets, provenance, and supported breakdowns in the Carbon Arc data library (0 credits). |
| [`carbon-arc/discovery-get-insights-from-entity`](../models/carbon-arc/discovery-get-insights-from-entity.md) | ~0.001 | sync | List all Carbon Arc insights (metrics/datasets) available for a specific entity (0 credits). |
| [`carbon-arc/events-get-entities-from-event`](../models/carbon-arc/events-get-entities-from-event.md) | ~0.001 | sync | Get entities linked to a specific parent event, such as companies for a corporate filing (0 credits). |
| [`carbon-arc/events-get-events-from-entity`](../models/carbon-arc/events-get-events-from-entity.md) | ~0.001 | sync | Get events linked to a specific entity through shared insights (0 credits). |
| [`carbon-arc/events-get-insights-from-event`](../models/carbon-arc/events-get-insights-from-event.md) | ~0.001 | sync | Get insights linked to a specific event (0 credits). |
| [`cardmarket/get-product`](../models/cardmarket/get-product.md) | ~0.002 | sync | Look up the EU market price of a specific Cardmarket idProduct, for example one found with search_products. |
| [`cardmarket/search-products`](../models/cardmarket/search-products.md) | ~0.002 | sync | Find the Cardmarket idProduct and EU market price of a card or sealed product (Magic, Pokémon, Yu-Gi-Oh!, One Piece,… |
| [`careers-page/get-company`](../models/careers-page/get-company.md) | ~0.001 | sync | Looking up company overview, website, logo, and social links for a Manatal-hosted career page. |
| [`careers-page/get-job`](../models/careers-page/get-job.md) | ~0.001 | sync | Reading the full description, location, department, and apply link of a specific careers-page.com job posting. |
| [`careers-page/list-jobs`](../models/careers-page/list-jobs.md) | ~0.002 | sync | Listing or searching open roles on a company's careers-page.com board with pagination. |
| [`cargurus/get-listing`](../models/cargurus/get-listing.md) | ~0.01 | sync | After search_listings, to read the full record of one vehicle. |
| [`cargurus/list-makes`](../models/cargurus/list-makes.md) | ~0.01 | sync | To enumerate makes or find a make's id for list_models and search_listings. |
| [`cargurus/list-models`](../models/cargurus/list-models.md) | ~0.01 | sync | After list_makes or suggest_vehicles, to pick the model entity_id for search_listings or model_owner_reviews. |
| [`cargurus/model-owner-reviews`](../models/cargurus/model-owner-reviews.md) | ~0.01 | sync | Research on a model's owner satisfaction, keyed by the model_id of a search result or suggestion. |
| [`cargurus/search-listings`](../models/cargurus/search-listings.md) | ~0.01 | sync | Finding used vehicles for sale near a US ZIP code, comparing prices against CarGurus' market value, or enumerating… |
| [`cargurus/suggest-vehicles`](../models/cargurus/suggest-vehicles.md) | ~0.01 | sync | To turn a vehicle name typed by a user into the entity_id / make_model_trim_paths that search_listings and… |
| [`cars/get-listing`](../models/cars/get-listing.md) | ~0.01 | sync | After search_listings, to read one vehicle in full. |
| [`cars/search-listings`](../models/cars/search-listings.md) | ~0.01 | sync | To find vehicles for sale on Cars.com near a ZIP code, compare asking prices across dealers, or get listing ids for… |
| [`carsales-com-au/list-makes`](../models/carsales-com-au/list-makes.md) | ~0.01 | sync | Start here to turn a brand name into the `make` slug that list_models, model_overview and owner_reviews take. |
| [`carsales-com-au/list-models`](../models/carsales-com-au/list-models.md) | ~0.01 | sync | After list_makes, to pick the `model` slug for model_overview, owner_reviews or variant_specs. |
| [`carsales-com-au/model-overview`](../models/carsales-com-au/model-overview.md) | ~0.01 | sync | For a make/model from list_models: pricing, trims and a few live listings in one call; the `badges[].variant_id` feeds… |
| [`carsales-com-au/owner-reviews`](../models/carsales-com-au/owner-reviews.md) | ~0.01 | sync | Owner sentiment and ratings for a vehicle; use `year` to narrow, since the page inlines at most 10 reviews. |
| [`carsales-com-au/related-articles`](../models/carsales-com-au/related-articles.md) | ~0.01 | sync | Recent carsales editorial coverage of a vehicle; takes display names (`Toyota`, `RAV4`). |
| [`carsales-com-au/stock-for-sale`](../models/carsales-com-au/stock-for-sale.md) | ~0.01 | sync | A quick look at what is for sale for a make/model with real listing ids; takes display names (`Toyota`, `RAV4`). |
| [`carsales-com-au/variant-specs`](../models/carsales-com-au/variant-specs.md) | ~0.01 | sync | After model_overview: take `badges[].variant_id` (or the badge `url`) to read the variant's complete specs. |
| [`carsandbids/auction`](../models/carsandbids/auction.md) | ~0.01 | sync | Full detail for an auction id from `search_auctions`, a sitemap or a pasted… |
| [`carsandbids/auction-comments`](../models/carsandbids/auction-comments.md) | ~0.01 | sync | Bid history (`filter: bids`) or the discussion for an auction id from `search_auctions` or `auction`. |
| [`carsandbids/search-auctions`](../models/carsandbids/search-auctions.md) | ~0.01 | sync | Find auctions or past results; take `auctions[].id` into `auction` and `auction_comments`, `seller_username` into… |
| [`carsandbids/similar-auctions`](../models/carsandbids/similar-auctions.md) | ~0.01 | sync | Comparable listings and recent results for an auction id. |
| [`carsandbids/suggest`](../models/carsandbids/suggest.md) | ~0.01 | sync | Resolve a loose car name to the search phrases the site itself proposes before calling `search_auctions`. |
| [`carsandbids/user-profile`](../models/carsandbids/user-profile.md) | ~0.01 | sync | Seller or bidder background for a `seller_username` from `search_auctions` / `auction` or a `username` from… |
| [`carsensor/get-listing`](../models/carsensor/get-listing.md) | ~0.01 | sync | After search_listings, with a listing_id or a pasted /usedcar/detail/{id}/ URL, for full details or the dealer's… |
| [`carsensor/list-models`](../models/carsensor/list-models.md) | ~0.01 | sync | To turn a maker or model name into the codes search_listings and get_listing's newest_of_model take. |
| [`carsensor/search-listings`](../models/carsensor/search-listings.md) | ~0.01 | sync | Start here to find used cars for sale in Japan, compare prices for a model, or collect listing ids for get_listing. |
| [`cartesia/get-doc`](../models/cartesia/get-doc.md) | ~0.002 | sync | Reading a specific Cartesia guide, model doc, or API overview page by slug or URL. |
| [`cartesia/get-pricing`](../models/cartesia/get-pricing.md) | ~0.002 | sync | Checking current Cartesia usage pricing for TTS, STT, Infill, and Managed Voice Agents. |
| [`cartesia/list-models`](../models/cartesia/list-models.md) | ~0.002 | sync | Checking current Cartesia TTS (Sonic) and STT (Ink) model IDs, dated snapshots, supported languages, and release status. |
| [`cartesia/search-docs`](../models/cartesia/search-docs.md) | ~0.002 | sync | Finding Cartesia TTS, STT, Managed Agents, SDK, or integration documentation pages. |
| [`cbc-ca/get-article`](../models/cbc-ca/get-article.md) | ~0.01 | sync | Full text, exact timestamps and correction history of a story found by search_articles or list_articles, or of a… |
| [`cbc-ca/list-articles`](../models/cbc-ca/list-articles.md) | ~0.01 | sync | Browse a section or region, optionally within a date range (for example everything CBC Edmonton published last week). |
| [`cbc-ca/lookup-region`](../models/cbc-ca/lookup-region.md) | ~0.01 | sync | Turn a user's city or region name into CBC's taxonomy path and the candidate category slug for list_articles. |
| [`cbc-ca/search-articles`](../models/cbc-ca/search-articles.md) | ~0.01 | sync | Find CBC stories by keyword, optionally within a section, then call get_article with a hit's source_id for the full… |
| [`cboe/get-daily-market-stats`](../models/cboe/get-daily-market-stats.md) | ~0.001 | sync | Inspecting Cboe daily put/call ratios (total, index, equity, ETP, VIX, SPX) and options contract volume/open interest… |
| [`cboe/get-index-history`](../models/cboe/get-index-history.md) | ~0.001 | sync | Retrieving latest or historical daily OHLC/close readings for Cboe VIX and related volatility indices. |
| [`cboe/search-options-symbols`](../models/cboe/search-options-symbols.md) | ~0.002 | sync | Looking up whether an equity, ETF, or index has Cboe-listed options, along with its Designated Primary Market-Maker… |
| [`cbssports/projections`](../models/cbssports/projections.md) | ~0.01 | sync | This week's or next week's projected points and stat lines for a football position, rest-of-season projections, or NBA… |
| [`cbssports/rankings`](../models/cbssports/rankings.md) | ~0.01 | sync | Start/sit rankings for a football position this week, football draft rankings, or NBA fantasy basketball roto rankings… |
| [`cbssports/stats`](../models/cbssports/stats.md) | ~0.01 | sync | Actual fantasy production: last week's football scores, this season to date, a past season's totals, or recent NBA… |
| [`cclerk-hctx/get-foreclosure-notice`](../models/cclerk-hctx/get-foreclosure-notice.md) | ~0.01 | sync | You have a foreclosure notice document id and need its dates and PDF link. |
| [`cclerk-hctx/get-real-property-record`](../models/cclerk-hctx/get-real-property-record.md) | ~0.01 | sync | You have a Harris County Clerk file number and need the indexed recording. |
| [`cclerk-hctx/list-instrument-types`](../models/cclerk-hctx/list-instrument-types.md) | ~0.01 | sync | You need the exact instrument type code for `search_real_property` or want to decode a code in a record. |
| [`cclerk-hctx/search-foreclosure-notices`](../models/cclerk-hctx/search-foreclosure-notices.md) | ~0.01 | sync | You need the list of trustee sale notices for a Harris County sale month (first Tuesday sales) or the notices filed in… |
| [`cclerk-hctx/search-real-property`](../models/cclerk-hctx/search-real-property.md) | ~0.01 | sync | You need recorded real property instruments in Harris County, Texas (Houston) by date, party name, instrument type or… |
| [`ccmixter/get-upload`](../models/ccmixter/get-upload.md) | ~0.01 | sync | Check the licence and attribution of a chosen track before using it, or list its stems and file links. |
| [`ccmixter/search-uploads`](../models/ccmixter/search-uploads.md) | ~0.01 | sync | Find music beds, loops, stems or vocals that allow your use (pass commercial_use: true to drop every non-commercial… |
| [`census/cbp`](../models/census/cbp.md) | ~0.01 | sync | Count employers and jobs in an industry for an area: 'How many plastics manufacturers (NAICS 326) are in Ohio and what… |
| [`census/datasets`](../models/census/datasets.md) | ~0.01 | sync | Search the Census Data API catalog. |
| [`census/geographies`](../models/census/geographies.md) | ~0.01 | sync | Geography resolver. |
| [`census/m3`](../models/census/m3.md) | ~0.01 | sync | Latest factory orders or durable goods numbers and their trend: 'latest durable goods new orders and the monthly… |
| [`census/manufacturing`](../models/census/manufacturing.md) | ~0.01 | sync | Size a manufacturing industry by output: 'value of shipments and value added of plastics product manufacturing in… |
| [`census/popest-get`](../models/census/popest-get.md) | ~0.01 | sync | Fetch one county (Gallatin County 30 031) or one place (Billings city, place 06550) with every estimate year. |
| [`census/popest-list`](../models/census/popest-list.md) | ~0.01 | sync | Full collection of county or sub-county population estimates (annual population, births, deaths, migration) for a… |
| [`census/popest-status`](../models/census/popest-status.md) | ~0.01 | sync | Before a collection run, to learn the current vintage and whether a PEP file changed since the last run. |
| [`census/saipe-get`](../models/census/saipe-get.md) | ~0.01 | sync | Fetch one county's poverty and median household income estimates (Gallatin County: state 30, county 031). |
| [`census/saipe-list`](../models/census/saipe-list.md) | ~0.01 | sync | Full collection of county poverty counts/rates and median household income for a year, optionally for one state. |
| [`census/saipe-status`](../models/census/saipe-status.md) | ~0.01 | sync | Before a collection run, to learn the current SAIPE year and whether the files changed. |
| [`census/variables`](../models/census/variables.md) | ~0.01 | sync | List variables of one dataset vintage. |
| [`censusdata-xyz/explore-variables`](../models/censusdata-xyz/explore-variables.md) | example: 0 | async | Discover which US Census variables exist for a topic keyword. |
| [`censusdata-xyz/query`](../models/censusdata-xyz/query.md) | 0.01 / call | async | Ask any US Census question in plain English for a state, county, city, metro area, or ZIP code. |
| [`cgibs-gov-br/get-page`](../models/cgibs-gov-br/get-page.md) | ~0.002 | sync | Reading the full text of a CGIBS news release or institutional page returned by list_news. |
| [`cgibs-gov-br/list-news`](../models/cgibs-gov-br/list-news.md) | ~0.002 | sync | Monitoring Brazil IBS/CBS tax reform rollout timelines, deadlines, and official CGIBS updates. |
| [`cgibs-gov-br/list-ordinances`](../models/cgibs-gov-br/list-ordinances.md) | ~0.002 | sync | Tracking CGIBS administrative ordinances, appointments, and governance decisions. |
| [`cgibs-gov-br/list-regulations`](../models/cgibs-gov-br/list-regulations.md) | ~0.002 | sync | Retrieving official CGIBS resolutions regulating Brazil's Imposto sobre Bens e Servicos (IBS). |
| [`channel3-catalog/brands-list`](../models/channel3-catalog/brands-list.md) | ~0.002 | sync | Use to see the leading brands in a category. |
| [`channel3-catalog/brands-search`](../models/channel3-catalog/brands-search.md) | ~0.002 | sync | Use to turn a brand name into the Channel3 brand id the product filters take. |
| [`channel3-catalog/categories-all`](../models/channel3-catalog/categories-all.md) | ~0.002 | sync | Use to walk Channel3's category taxonomy, starting from the roots. |

Page 7 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-6.md) · [Next page](api-8.md)
