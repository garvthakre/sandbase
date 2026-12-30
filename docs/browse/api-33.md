# SandBase data APIs · `ofac/entity` to `osf/search-nodes`

Page 33 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-32.md) · [Next page](api-34.md)

[Search all data APIs](https://sandbaseai.github.io/cli/catalog/#filters=type=api) · [Compare USD per call (1882 of 7680)](https://sandbaseai.github.io/cli/catalog/#filters=type=api&sort=call) · [Check free API quota](https://sandbaseai.github.io/cli/api-quota/) · [查询免费额度](https://sandbaseai.github.io/cli/zh/api-quota/)

Snapshot prices in USD. ~ marks a reference price. [Check current pricing](https://sandbaseai.github.io/cli/#inspect) before running a request.

[Browse by platform](../platforms/README.md) · [Search offline](../guides/offline-catalog.md)

| name | price (USD) | modes | description |
|---|---|---|---|
| [`ofac/entity`](../models/ofac/entity.md) | ~0.01 | sync | You have an OFAC entity id (from `search`, `record` or elsewhere) and want the structured, machine-readable record… |
| [`ofac/publications`](../models/ofac/publications.md) | ~0.01 | sync | Track when OFAC published list changes, or find the publication id of a change to fetch its delta. |
| [`ofac/record`](../models/ofac/record.md) | ~0.01 | sync | You have an entity_id from `search` (or an SLS entity id) and want the human-readable record as OFAC's search tool… |
| [`ofac/records-changes`](../models/ofac/records-changes.md) | ~0.01 | sync | Apply OFAC's own change history publication by publication instead of diffing snapshots. |
| [`ofac/records-list`](../models/ofac/records-list.md) | ~0.01 | sync | Collect the whole SDN or Consolidated list record by record. |
| [`ofac/reference-lists`](../models/ofac/reference-lists.md) | ~0.01 | sync | Before filtering by program, or to map a program code or list name seen in a record. |
| [`ofac/search`](../models/ofac/search.md) | ~0.01 | sync | Screen a name, ID number, digital currency address or address against OFAC's lists, or list the records of a program /… |
| [`ofac/source-status`](../models/ofac/source-status.md) | ~0.01 | sync | Before `records_list` or `records_changes`, to decide whether the list moved (compare publication_id / sha256 with the… |
| [`offerup/categories`](../models/offerup/categories.md) | ~0.01 | sync | Pull OfferUp category taxonomy nodes with IDs, display labels, and paths. Filter by parent ID, toggle level-3… |
| [`offerup/listing`](../models/offerup/listing.md) | ~0.01 | sync | Verify that a listing found by `search_listings` is still available (`available` is true only while the state is… |
| [`offerup/search-listings`](../models/offerup/search-listings.md) | ~0.01 | sync | Find local used items: pass the query, the coordinates of the place to search around and optional filters; take… |
| [`offerup/seller`](../models/offerup/seller.md) | ~0.01 | sync | Assess the seller behind a listing (`seller.user_id` from `listing`) before contacting them; use `seller_listings` for… |
| [`offerup/seller-listings`](../models/offerup/seller-listings.md) | ~0.01 | sync | See everything a seller found through `listing` or `seller` currently offers; pass `continuation` back to page. |
| [`offerup/suggest`](../models/offerup/suggest.md) | ~0.01 | sync | Turn a partial or ambiguous phrase into the search terms OfferUp itself proposes before calling `search_listings`. |
| [`officielebekendmakingen-nl/get-publication`](../models/officielebekendmakingen-nl/get-publication.md) | ~0.002 | sync | Reading the full official text and metadata of a Staatsblad, Staatscourant, Tractatenblad, Gemeenteblad, or Kamerstuk… |
| [`officielebekendmakingen-nl/search-publications`](../models/officielebekendmakingen-nl/search-publications.md) | ~0.002 | sync | Searching Dutch laws, royal decrees, ministerial orders, parliamentary papers, or municipal notices on… |
| [`ojk-go-id/get-release`](../models/ojk-go-id/get-release.md) | ~0.002 | sync | Retrieving the complete text and downloadable PDF attachments of a specific OJK press release or publication. |
| [`ojk-go-id/list-press-releases`](../models/ojk-go-id/list-press-releases.md) | ~0.002 | sync | Monitoring Indonesian financial regulation, POJK announcements, banking stability updates, and enforcement actions. |
| [`ojk-go-id/list-publications`](../models/ojk-go-id/list-publications.md) | ~0.002 | sync | Finding OJK banking snapshots, Islamic finance reports, and regulatory roadmaps. |
| [`oliveyoung-co-kr/popular-keywords`](../models/oliveyoung-co-kr/popular-keywords.md) | ~0.01 | sync | Trending search terms on Olive Young Korea; feed them to search. |
| [`oliveyoung-co-kr/product`](../models/oliveyoung-co-kr/product.md) | ~0.01 | sync | After search, or when given an oliveyoung.co.kr product URL. |
| [`oliveyoung-co-kr/review-stats`](../models/oliveyoung-co-kr/review-stats.md) | ~0.01 | sync | Ratings and review counts for a goods number without fetching review text. |
| [`oliveyoung-co-kr/reviews`](../models/oliveyoung-co-kr/reviews.md) | ~0.01 | sync | Review text for a goods number from search or product. |
| [`oliveyoung-co-kr/search`](../models/oliveyoung-co-kr/search.md) | ~0.01 | sync | Start here to find goods numbers for product, reviews and review_stats. |
| [`oliveyoung-co-kr/search-filters`](../models/oliveyoung-co-kr/search-filters.md) | ~0.01 | sync | To narrow a search by category or brand, or to see how hits distribute across categories and brands. |
| [`ollama/library-models`](../models/ollama/library-models.md) | ~0.01 | sync | Enumerate official models (about 240) or filter them by a substring such as `embed`; community models are only… |
| [`ollama/model`](../models/ollama/model.md) | ~0.01 | sync | Read a model found by search_models or library_models; use model_tags for every tag and tag for one tag's layers and… |
| [`ollama/model-tags`](../models/ollama/model-tags.md) | ~0.01 | sync | Compare a model's variants (quantisations, parameter sizes) or pick the tag to pass to tag / layer_metadata. |
| [`ollama/namespace-models`](../models/ollama/namespace-models.md) | ~0.01 | sync | List what a publisher has uploaded; the namespace comes from a search card's `namespace`. |
| [`ollama/search-models`](../models/ollama/search-models.md) | ~0.01 | sync | Start here to find official and community models; take `namespace` and `model` from a card into model, model_tags and… |
| [`ollama/tag`](../models/ollama/tag.md) | ~0.01 | sync | Get exact download bytes and layer digests for a tag; pass a model layer's `short_digest` to layer_metadata for GGUF… |
| [`olx/product-detail`](../models/olx/product-detail.md) | example: 0.001791 | sync | Retrieve product attributes and availability status for a specific OLX Brazil classified listing using its page URL. |
| [`omio/search`](../models/omio/search.md) | 0.01 / call | sync | Search multi-modal transit options across trains, buses, and flights using departure and arrival place identifiers and… |
| [`onetonline/crosswalk`](../models/onetonline/crosswalk.md) | ~0.01 | sync | Translate a military code (25B, 3D0X2), a SOC or DOT code, a degree program (CIP) or an apprenticeship or ESCO title… |
| [`onetonline/get-employment-trends`](../models/onetonline/get-employment-trends.md) | ~0.01 | sync | Job outlook and demand questions: 'how many software developers work in Texas and how fast is it growing?' |
| [`onetonline/get-local-wages`](../models/onetonline/get-local-wages.md) | ~0.01 | sync | 'How much does a software developer make in California / near 94105?': state, metro and national salary ranges for an… |
| [`onetonline/get-occupation`](../models/onetonline/get-occupation.md) | ~0.01 | sync | Full occupation overview for a known O*NET-SOC code (from search_occupations) or a pasted onetonline.org… |
| [`onetonline/get-occupation-details`](../models/onetonline/get-occupation-details.md) | ~0.01 | sync | When get_occupation's summary lists are not enough: importance scores, complete lists (all technology examples), or… |
| [`onetonline/list-occupations`](../models/onetonline/list-occupations.md) | ~0.01 | sync | Browse or enumerate occupations in a job family (15 = Computer and Mathematical, 29 = Healthcare Practitioners) or at… |
| [`onetonline/search-occupations`](../models/onetonline/search-occupations.md) | ~0.01 | sync | Map a job title ('software engineer', 'RN', 'forklift driver') to its O*NET-SOC occupation code before get_occupation… |
| [`ons-gov-uk/dataset`](../models/ons-gov-uk/dataset.md) | ~0.01 | sync | Before `dimension_options` and `observations`: to learn the edition, version and dimension names of a dataset such as… |
| [`ons-gov-uk/datasets`](../models/ons-gov-uk/datasets.md) | ~0.01 | sync | To discover which filterable datasets exist before querying observations by dimension codes. |
| [`ons-gov-uk/dimension-options`](../models/ons-gov-uk/dimension-options.md) | ~0.01 | sync | To look up valid codes for a dimension before calling `observations`; an unknown code there yields zero observations,… |
| [`ons-gov-uk/observation`](../models/ons-gov-uk/observation.md) | ~0.01 | sync | "UK CPI annual inflation rate for August 2026" -> cdid D7G7, dataset_id MM23, year 2026, month August. |
| [`ons-gov-uk/release`](../models/ons-gov-uk/release.md) | ~0.01 | sync | After `search_releases`, for the full record of a release and the links to its outputs. |
| [`ons-gov-uk/search`](../models/ons-gov-uk/search.md) | ~0.01 | sync | To find the CDID and dataset of a series ("CPI annual rate" -> D7G7 in MM23), to resolve a CDID to its page, or to… |
| [`ons-gov-uk/search-releases`](../models/ons-gov-uk/search-releases.md) | ~0.01 | sync | "When is the next CPI release?" -> query "consumer price inflation", release_type upcoming, sort release_date_asc. |
| [`ons-gov-uk/timeseries`](../models/ons-gov-uk/timeseries.md) | ~0.01 | sync | For official UK series values over time: CPI annual rate (D7G7 in MM23), CPI index (D7BT), CPIH (L55O), RPI (CZBH),… |
| [`op-gg/get-champion-analysis`](../models/op-gg/get-champion-analysis.md) | ~0.01 | sync | Build, matchup or 'how strong is X in lane Y' questions. |
| [`op-gg/get-summoner-profile`](../models/op-gg/get-summoner-profile.md) | ~0.01 | sync | Identity and rank questions about one player; take `puuid` and `riot_id` from here. |
| [`op-gg/list-champion-leaderboard`](../models/op-gg/list-champion-leaderboard.md) | ~0.01 | sync | Find high-elo players of a champion to study; take `riot_id` into get_summoner_profile or list_summoner_matches. |
| [`op-gg/list-champion-tiers`](../models/op-gg/list-champion-tiers.md) | ~0.01 | sync | Meta questions: what is strong in a lane right now. |
| [`op-gg/list-champions`](../models/op-gg/list-champions.md) | ~0.01 | sync | Map champion names, ids and keys before calling get_champion_analysis or list_champion_leaderboard. |
| [`op-gg/list-summoner-matches`](../models/op-gg/list-summoner-matches.md) | ~0.01 | sync | Recent performance of one player; take `id` and `created_at` of a game into get_match_detail for all ten players. |
| [`op-gg/search-summoners`](../models/op-gg/search-summoners.md) | ~0.01 | sync | Start here when you have a player name but not the exact `gameName#tagLine`; take `riot_id` and `region` into… |
| [`open-meteo/air-quality`](../models/open-meteo/air-quality.md) | 0.0001 / call | sync | Hourly air quality forecast for any coordinates: PM2.5, PM10, ozone, NO2, CO, dust, pollen and European/US AQI. |
| [`open-meteo/archive`](../models/open-meteo/archive.md) | 0.0001 / call | sync | Historical weather by coordinates and date range from the ERA5 reanalysis, back to 1940, with hourly and daily… |
| [`open-meteo/climate`](../models/open-meteo/climate.md) | 0.0001 / call | sync | Daily climate model projections to 2050 for any coordinates, from CMIP6 high-resolution models. |
| [`open-meteo/elevation`](../models/open-meteo/elevation.md) | 0.0001 / call | sync | Terrain elevation in meters for one or more coordinates, from a 90 m digital elevation model. |
| [`open-meteo/ensemble`](../models/open-meteo/ensemble.md) | 0.0001 / call | sync | Ensemble weather forecasts by coordinates with every member of a chosen model, for forecast uncertainty and… |
| [`open-meteo/flood`](../models/open-meteo/flood.md) | 0.0001 / call | sync | Daily river discharge forecast and history for any coordinates from the GloFAS flood model. |
| [`open-meteo/forecast`](../models/open-meteo/forecast.md) | 0.0001 / call | sync | Up to 16-day hourly, daily and current weather forecast by coordinates: temperature, precipitation, wind, cloud cover… |
| [`open-meteo/geocoding`](../models/open-meteo/geocoding.md) | 0.0001 / call | sync | Look up places by name and get coordinates, country, timezone, population and elevation for use with the weather APIs. |
| [`open-meteo/historical-forecast`](../models/open-meteo/historical-forecast.md) | 0.0001 / call | sync | Archived high-resolution weather model forecasts by coordinates and date range, as they were issued. |
| [`open-meteo/marine`](../models/open-meteo/marine.md) | 0.0001 / call | sync | Hourly and daily marine forecast by coordinates: wave height, direction and period, swell and ocean currents. |
| [`open-meteo/previous-runs`](../models/open-meteo/previous-runs.md) | 0.0001 / call | sync | Weather forecasts from earlier model runs for the same coordinates, to compare how forecasts changed day by day. |
| [`open-meteo/seasonal`](../models/open-meteo/seasonal.md) | 0.0001 / call | sync | Seasonal weather forecast up to several months ahead by coordinates, from the ECMWF seasonal model. |
| [`openai/moderations`](../models/openai/moderations.md) | 0 / call | sync | Classifies text and images for potentially harmful content with OpenAI's omni-moderation model. Returns a flag,… |
| [`openart/get-article`](../models/openart/get-article.md) | ~0.001 | sync | Reading a specific OpenArt blog article, workflow tutorial, or prompt guide. |
| [`openart/get-model`](../models/openart/get-model.md) | ~0.001 | sync | Reading full details, usage steps, and FAQs for a specific AI model on OpenArt. |
| [`openart/list-models`](../models/openart/list-models.md) | ~0.002 | sync | Search AI models across OpenArt's catalog with query and limit filters. Get model display names, canonical URLs,… |
| [`openart/search-catalog`](../models/openart/search-catalog.md) | ~0.002 | sync | Finding OpenArt blog posts, prompt guides, workflows, or feature pages by keyword and category. |
| [`opencode/get-config-schema`](../models/opencode/get-config-schema.md) | ~0.002 | sync | Checking valid keys, types, and descriptions for opencode.jsonc configuration files. |
| [`opencode/get-doc`](../models/opencode/get-doc.md) | ~0.002 | sync | Reading a specific OpenCode guide such as config, agents, models, skills, mcp-servers, or permissions. |
| [`opencode/list-docs`](../models/opencode/list-docs.md) | ~0.002 | sync | Discovering OpenCode V2 documentation guides, configuration references, SDK pages, and CLI docs. |
| [`opencve/get-cve`](../models/opencve/get-cve.md) | ~0.002 | sync | Look up vulnerability records by CVE ID. Get CVSS severity ratings, EPSS exploit prediction scores, CWE… |
| [`opencve/search-cves`](../models/opencve/search-cves.md) | ~0.002 | sync | Searching recent or historical CVEs with CVSS, EPSS, KEV, and affected vendor/product tags. |
| [`opencve/search-vendors`](../models/opencve/search-vendors.md) | ~0.002 | sync | Finding OpenCVE vendor slugs to filter vulnerabilities by vendor. |
| [`openedition/get-article`](../models/openedition/get-article.md) | ~0.001 | sync | To read structured bibliographic metadata and text from a journals.openedition.org or books.openedition.org URL. |
| [`openedition/list-journals`](../models/openedition/list-journals.md) | ~0.002 | sync | To browse or search OpenEdition's directory of open-access journals. |
| [`openedition/list-oai-records`](../models/openedition/list-oai-records.md) | ~0.002 | sync | To retrieve structured bibliographic records for a specific OpenEdition journal or book collection via OAI-PMH. |
| [`openedition/search-publications`](../models/openedition/search-publications.md) | ~0.002 | sync | To search OpenEdition's open-access humanities and social sciences publications by keyword. |
| [`openfigi/list-mapping-values`](../models/openfigi/list-mapping-values.md) | ~0.001 | sync | When you need valid values for OpenFIGI mapping or search filters. |
| [`openfigi/map-identifier`](../models/openfigi/map-identifier.md) | ~0.002 | sync | When you have a ticker, ISIN, CUSIP, SEDOL, or FIGI and want canonical OpenFIGI identifiers, security type, market… |
| [`openfigi/search-instruments`](../models/openfigi/search-instruments.md) | ~0.002 | sync | When you have a company name or keyword and want matching FIGIs, tickers, and exchange listings. |
| [`openfoodfacts/get-product`](../models/openfoodfacts/get-product.md) | ~0.001 | sync | Fetch nutrition facts, ingredients, allergens, or Nutri-Score for a known barcode or Open Food Facts product URL. |
| [`openfoodfacts/search-products`](../models/openfoodfacts/search-products.md) | ~0.002 | sync | Discover food products matching a brand, ingredient, or product name, then call get_product with a barcode for full… |
| [`opengameart/get-art`](../models/opengameart/get-art.md) | ~0.01 | sync | After search_art or list_latest, to read the license metadata and files of an asset. |
| [`opengameart/get-collection`](../models/opengameart/get-collection.md) | ~0.01 | sync | After list_collections, or when get_art reports the collections an asset belongs to. |
| [`opengameart/list-collections`](../models/opengameart/list-collections.md) | ~0.01 | sync | To discover curated packs of related assets; follow with get_collection. |
| [`opengameart/list-latest`](../models/opengameart/list-latest.md) | ~0.01 | sync | To monitor new uploads or browse recent assets without a query. |
| [`opengameart/search-art`](../models/opengameart/search-art.md) | ~0.01 | sync | Start here to discover assets. |
| [`opengameart/suggest-tags`](../models/opengameart/suggest-tags.md) | ~0.01 | sync | Before a tag-filtered search_art, to find the exact tag spelling the site uses. |
| [`openligadb-de/current-matchday`](../models/openligadb-de/current-matchday.md) | ~0.01 | sync | Use before matches for questions about this weekend's or the latest 1. |
| [`openligadb-de/leagues`](../models/openligadb-de/leagues.md) | ~0.01 | sync | Use first when you do not know a competition's shortcut or which seasons OpenLigaDB holds: query bundesliga with… |
| [`openligadb-de/match`](../models/openligadb-de/match.md) | ~0.01 | sync | Use to refresh or detail one Bundesliga, 3. |
| [`openligadb-de/matches`](../models/openligadb-de/matches.md) | ~0.01 | sync | Use for a Spieltag's results with goal scorers (Torschützen) or for upcoming fixtures: pass matchday (current_matchday… |
| [`openligadb-de/table`](../models/openligadb-de/table.md) | ~0.01 | sync | Use for current or past standings of German football (Fußball, soccer) leagues: bl1 (1. |
| [`openligadb-de/teams`](../models/openligadb-de/teams.md) | ~0.01 | sync | Use to list who plays in a Bundesliga, 3. |
| [`openligadb-de/top-scorers`](../models/openligadb-de/top-scorers.md) | ~0.01 | sync | Use for who leads a scoring chart (Torjägerliste) or how many goals a player has scored in a competition this season. |
| [`openrent-co-uk/get-featured-listings`](../models/openrent-co-uk/get-featured-listings.md) | ~0.002 | sync | Browsing recently highlighted UK rental listings on OpenRent across major cities. |
| [`openrent-co-uk/get-listing`](../models/openrent-co-uk/get-listing.md) | ~0.001 | sync | Checking live rent, availability (let agreed status), bedrooms, furnishing, and summary for a known OpenRent property… |
| [`openrent-co-uk/list-locations`](../models/openrent-co-uk/list-locations.md) | ~0.001 | sync | Discovering valid UK city/area slugs and category search URLs covered by OpenRent. |
| [`openrent-co-uk/search-listings`](../models/openrent-co-uk/search-listings.md) | ~0.002 | sync | Finding available flats, houses, studios, or rooms to rent across UK cities and postcode districts on OpenRent. |
| [`openreview/get-venue`](../models/openreview/get-venue.md) | ~0.01 | sync | Resolve a venue id from list_venues or a `venue_id` from search results into its name, dates and public-submission… |
| [`openreview/list-venues`](../models/openreview/list-venues.md) | ~0.01 | sync | List OpenReview venue IDs and URLs across the catalog. Filter conferences and journals by substring queries, scope… |
| [`openreview/search-replies`](../models/openreview/search-replies.md) | ~0.01 | sync | Find public reviews or discussion that mention a topic, or read how a venue's reviewers rated papers on a subject. |
| [`openreview/search-submissions`](../models/openreview/search-submissions.md) | ~0.01 | sync | Find papers by topic, title, author or keyword, or find the forum id and venue id behind a paper. |
| [`opensanctions/get-dataset`](../models/opensanctions/get-dataset.md) | ~0.01 | sync | With a dataset name from list_datasets, search facets or an entity's data sources. |
| [`opensanctions/get-entity`](../models/opensanctions/get-entity.md) | ~0.01 | sync | After search_entities, with an entity_id. |
| [`opensanctions/list-datasets`](../models/opensanctions/list-datasets.md) | ~0.01 | sync | To discover dataset names for search_entities (datasets / scope) and get_dataset. |
| [`opensanctions/search-entities`](../models/opensanctions/search-entities.md) | ~0.01 | sync | Start here to find an entity_id for get_entity, or to browse a dataset or program with filters only (no q). |
| [`openstreetmap/changesets`](../models/openstreetmap/changesets.md) | ~0.01 | sync | See who edited an area recently and with which tools; auditing a local copy. |
| [`openstreetmap/element-history`](../models/openstreetmap/element-history.md) | ~0.01 | sync | Audit how an element changed over time, or find who last edited it. |
| [`openstreetmap/geocode`](../models/openstreetmap/geocode.md) | ~0.01 | sync | Start here to turn a place name (city, neighbourhood, street, POI) into OSM ids, coordinates, a bbox or a boundary… |
| [`openstreetmap/get-element`](../models/openstreetmap/get-element.md) | ~0.01 | sync | Detail for an id returned by `search_elements`, `geocode` or `map_bbox`; `full` for a way or boundary geometry. |
| [`openstreetmap/map-bbox`](../models/openstreetmap/map-bbox.md) | ~0.01 | sync | A complete dump of a block or plaza for a local database; for category queries over a larger area use `search_elements`. |
| [`openstreetmap/notes`](../models/openstreetmap/notes.md) | ~0.01 | sync | Find open data-quality reports in an area before or after importing it. |
| [`openstreetmap/reverse-geocode`](../models/openstreetmap/reverse-geocode.md) | ~0.01 | sync | You have a lat/lon and need the OSM object and address there. |
| [`opentable/reviews`](../models/opentable/reviews.md) | 0.01 / call | sync | Get diner reviews for a restaurant on OpenTable by restaurant ID, with overall and sub-ratings, text, date and diner… |
| [`openverse/get-audio`](../models/openverse/get-audio.md) | ~0.01 | sync | Check the licence and attribution of a chosen sound before using it, or get its playable URL and source page. |
| [`openverse/list-sources`](../models/openverse/list-sources.md) | ~0.01 | sync | Pick values for search_audio's source filter, or see how much audio each collection contributes. |
| [`openverse/related-audio`](../models/openverse/related-audio.md) | ~0.01 | sync | Find similar audio tracks using an Openverse track ID or URL. Retrieve related audio items with licensing permissions,… |
| [`openverse/search-audio`](../models/openverse/search-audio.md) | ~0.01 | sync | Find reusable sound effects or music under a licence: "CC0 whoosh sound effects", "rain on window, CC BY or CC0, under… |
| [`opoint/search`](../models/opoint/search.md) | 0.06 / call | async | Search global news by keyword, phrase, or boolean query with filters. |
| [`opoint/search-advanced`](../models/opoint/search-advanced.md) | 0.06 / call | async | Search news with structured expression lines and typed filter ids. |
| [`opoint/search-by-ids`](../models/opoint/search-by-ids.md) | 0.06 / call | async | Fetch specific articles by their site and article id pairs. |
| [`opoint/search-headlines`](../models/opoint/search-headlines.md) | 0.06 / call | async | Search global news and return headlines only, without article text. |
| [`opoint/suggest`](../models/opoint/suggest.md) | example: 0 | async | Translate a country, site, language, or media name into a search filter id. |
| [`orcid/get-profile`](../models/orcid/get-profile.md) | ~0.01 | sync | Inspect a researcher's public bio, affiliations, and profile metadata by ORCID iD. |
| [`orcid/get-works`](../models/orcid/get-works.md) | ~0.01 | sync | Retrieve the bibliography of publications and outputs linked to an ORCID iD. |
| [`orcid/search-researchers`](../models/orcid/search-researchers.md) | ~0.01 | sync | Find researchers and their ORCID iDs by name, institution, or topic. |
| [`oregonbuys/get-bid`](../models/oregonbuys/get-bid.md) | ~0.01 | sync | After search_bids or list_open_bids, to read a solicitation in full or to get its attachment download URLs. |
| [`oregonbuys/list-open-bids`](../models/oregonbuys/list-open-bids.md) | ~0.01 | sync | Enumerate everything currently open for responses without choosing a filter; follow `next_cursor` for later pages and… |
| [`oregonbuys/search-bids`](../models/oregonbuys/search-bids.md) | ~0.01 | sync | Find solicitations by keyword (description, item description, bid number, alternate id), organization, buyer, type… |
| [`oreilly-auto-parts/product`](../models/oreilly-auto-parts/product.md) | 0.01 / call | sync | Get specifications, retail pricing, localized stock availability, and promotional offers for an O'Reilly Auto Parts… |
| [`oreilly-auto-parts/search`](../models/oreilly-auto-parts/search.md) | 0.01 / call | sync | Search O'Reilly Auto Parts catalog by keywords, vehicle identifiers, or part numbers to retrieve matching items, store… |
| [`oriane/instagram-posts-search`](../models/oriane/instagram-posts-search.md) | ~0.42 | sync | Search Oriane's indexed Instagram posts, captions and engagement. |
| [`oriane/instagram-profile-lookup`](../models/oriane/instagram-profile-lookup.md) | ~0.084 | sync | Pass a canonical Instagram profile URL to look up account details in Oriane's index. |
| [`oriane/instagram-profiles-search`](../models/oriane/instagram-profiles-search.md) | ~0.42 | sync | Search Oriane's indexed Instagram profiles, bios and follower counts. |
| [`oriane/tiktok-posts-search`](../models/oriane/tiktok-posts-search.md) | ~0.42 | sync | Search Oriane's indexed TikTok posts, captions and engagement. |
| [`oriane/tiktok-profile-lookup`](../models/oriane/tiktok-profile-lookup.md) | ~0.084 | sync | Pass a canonical TikTok profile URL to look up account details in Oriane's index. |
| [`oriane/tiktok-profiles-search`](../models/oriane/tiktok-profiles-search.md) | ~0.42 | sync | Search Oriane's indexed TikTok profiles, bios and follower counts. |
| [`oriane/youtube-posts-search`](../models/oriane/youtube-posts-search.md) | ~0.42 | sync | Search Oriane's indexed YouTube posts, captions and engagement. |
| [`oriane/youtube-profile-lookup`](../models/oriane/youtube-profile-lookup.md) | ~0.084 | sync | Pass a canonical YouTube profile URL to look up account details in Oriane's index. |
| [`oriane/youtube-profiles-search`](../models/oriane/youtube-profiles-search.md) | ~0.42 | sync | Search Oriane's indexed YouTube profiles, bios and follower counts. |
| [`oriane/youtube-video-lookup`](../models/oriane/youtube-video-lookup.md) | ~0.084 | sync | Resolve a canonical YouTube post/video URL against Oriane's index. |
| [`osf/get-node`](../models/osf/get-node.md) | ~0.002 | sync | When you have an OSF node ID or URL and want its title, description, category, tags, timestamps, and canonical URL. |
| [`osf/list-node-files`](../models/osf/list-node-files.md) | ~0.002 | sync | When inspecting datasets, PDFs, code, or supplementary materials attached to an OSF project. |
| [`osf/search-nodes`](../models/osf/search-nodes.md) | ~0.002 | sync | When searching OSF for public research projects, datasets, replication studies, or lab workspaces. |

Page 33 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-32.md) · [Next page](api-34.md)
