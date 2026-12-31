# SandBase data APIs · `sephora/get-product` to `soundcloud/search-playlists`

Page 40 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-39.md) · [Next page](api-41.md)

[Search all data APIs](https://sandbaseai.github.io/cli/catalog/#filters=type=api) · [Compare USD per call (1881 of 7678)](https://sandbaseai.github.io/cli/catalog/#filters=type=api&sort=call) · [Check free API quota](https://sandbaseai.github.io/cli/api-quota/) · [查询免费额度](https://sandbaseai.github.io/cli/zh/api-quota/)

Snapshot prices in USD. ~ marks a reference price. [Check current pricing](https://sandbaseai.github.io/cli/#inspect) before running a request.

[Browse by platform](../platforms/README.md) · [Search offline](../guides/offline-catalog.md)

| name | price (USD) | modes | description |
|---|---|---|---|
| [`sephora/get-product`](../models/sephora/get-product.md) | ~0.01 | sync | Price, variants, stock and rating summary for one Sephora product (`P…` id or a sephora.com/product/ URL). |
| [`sephora/search-products`](../models/sephora/search-products.md) | ~0.01 | sync | Find Sephora products for a keyword, brand or product type; take `product_id` to `get_product` for variants and stock. |
| [`serpstat/backlinks-summary`](../models/serpstat/backlinks-summary.md) | ~0.04 | sync | Summarise a domain's backlink profile: Serpstat domain rank, referring domains, IPs and subnets, backlinks by type,… |
| [`service-public-gouv-fr/get-guide`](../models/service-public-gouv-fr/get-guide.md) | ~0.004 | sync | Extracting the title, verification date, breadcrumbs, full procedure text, online service links, and legal references… |
| [`service-public-gouv-fr/list-news`](../models/service-public-gouv-fr/list-news.md) | ~0.002 | sync | Monitoring recent French government policy announcements, benefit dates, tax updates, and administrative rule changes. |
| [`service-public-gouv-fr/search-directory`](../models/service-public-gouv-fr/search-directory.md) | ~0.002 | sync | Looking up contact details, addresses, phone numbers, websites, and SIRET identifiers of French public offices… |
| [`service-public-gouv-fr/search-procedures`](../models/service-public-gouv-fr/search-procedures.md) | ~0.002 | sync | Finding official French government procedures, online forms, simulators, or démarches en ligne by keyword. |
| [`services-ecourts-gov-in/get-case-by-cnr`](../models/services-ecourts-gov-in/get-case-by-cnr.md) | ~0.01 | sync | Get district court case stages, parties, advocate details, hearing logs, and judicial orders by providing a… |
| [`services-ecourts-gov-in/list-court-complexes`](../models/services-ecourts-gov-in/list-court-complexes.md) | ~0.01 | sync | You have state_code and dist_code and need a court_complex_code for list_establishments or to scope a case. |
| [`services-ecourts-gov-in/list-districts`](../models/services-ecourts-gov-in/list-districts.md) | ~0.01 | sync | You have a state_code from list_states and need a dist_code for list_court_complexes. |
| [`services-ecourts-gov-in/list-establishments`](../models/services-ecourts-gov-in/list-establishments.md) | ~0.01 | sync | You have state_code, dist_code and court_complex_code and need the establishments in the complex. |
| [`services-ecourts-gov-in/list-states`](../models/services-ecourts-gov-in/list-states.md) | ~0.01 | sync | You need a state_code for list_districts, or want to know which states/UTs the portal serves. |
| [`servicodados-ibge-gov-br/agregado-dados`](../models/servicodados-ibge-gov-br/agregado-dados.md) | ~0.01 | sync | Official population or household count of a Brazilian municipality, state or the country (Census 2022: 4709/93… |
| [`servicodados-ibge-gov-br/agregado-metadados`](../models/servicodados-ibge-gov-br/agregado-metadados.md) | ~0.01 | sync | Pick the variavel ids, classificacao/categoria ids, nivel and periods to pass to agregado_dados. |
| [`servicodados-ibge-gov-br/agregados`](../models/servicodados-ibge-gov-br/agregados.md) | ~0.01 | sync | Find the agregado id (and then, with agregado_metadados, the variable and classification ids) before calling… |
| [`servicodados-ibge-gov-br/calendario`](../models/servicodados-ibge-gov-br/calendario.md) | ~0.01 | sync | When the next IPCA / PNAD / PIB release is scheduled, or the release history of a product. |
| [`servicodados-ibge-gov-br/cnae`](../models/servicodados-ibge-gov-br/cnae.md) | ~0.01 | sync | Decode a CNAE code from a company registry (7-digit subclasse 0111301, 5-digit classe 01113) or browse the hierarchy. |
| [`servicodados-ibge-gov-br/localidade`](../models/servicodados-ibge-gov-br/localidade.md) | ~0.01 | sync | Get Brazilian locality names and administrative parent hierarchies, including states and regions, by administrative… |
| [`servicodados-ibge-gov-br/localidades`](../models/servicodados-ibge-gov-br/localidades.md) | ~0.01 | sync | Resolve IBGE codes before querying agregados (N3 = estado id, N6 = municipio id), enumerate the municipalities of a… |
| [`servicodados-ibge-gov-br/malha`](../models/servicodados-ibge-gov-br/malha.md) | ~0.01 | sync | Draw or geo-join a Brazilian state, municipality or region; get its centroid and area in km2. |
| [`servicodados-ibge-gov-br/nomes`](../models/servicodados-ibge-gov-br/nomes.md) | ~0.01 | sync | How common a Brazilian first name is, how its popularity changed by decade, or where in Brazil it concentrates. |
| [`servicodados-ibge-gov-br/nomes-ranking`](../models/servicodados-ibge-gov-br/nomes-ranking.md) | ~0.01 | sync | Most common names in Brazil or a state, by decade or sex. |
| [`servicodados-ibge-gov-br/noticias`](../models/servicodados-ibge-gov-br/noticias.md) | ~0.01 | sync | Recent IBGE releases (IPCA, PNAD, PIB...), news about a product or matching a keyword. |
| [`servicodados-ibge-gov-br/paises`](../models/servicodados-ibge-gov-br/paises.md) | ~0.01 | sync | A country fact sheet or a UN-sourced indicator series (GDP per capita, population, life expectancy...) as IBGE… |
| [`sevenrooms/venue`](../models/sevenrooms/venue.md) | ~0.01 | sync | Look up public venue identity, address, phone and IANA timezone by known venue URL key. |
| [`shadcn/get-color-palette`](../models/shadcn/get-color-palette.md) | ~0.001 | sync | Use to retrieve official shadcn/ui light and dark theme CSS tokens for a base color. |
| [`shadcn/get-component`](../models/shadcn/get-component.md) | ~0.001 | sync | Use when you need the actual source code, dependencies, and file paths for a specific shadcn/ui component. |
| [`shadcn/search-components`](../models/shadcn/search-components.md) | ~0.002 | sync | Use to discover available shadcn/ui components and get their exact slug for get_component. |
| [`shadcn/search-registries`](../models/shadcn/search-registries.md) | ~0.002 | sync | Use to discover third-party shadcn-compatible component libraries and registries. |
| [`shein/product`](../models/shein/product.md) | ~0.0048 | sync | Look up comprehensive product details for a SHEIN US catalog item using its product ID. Get pricing, stock counts,… |
| [`shein/search`](../models/shein/search.md) | ~0.0048 | sync | Search the SHEIN US catalog by keyword to retrieve product listings with prices, stock status, ratings, and image links. |
| [`shop-app/categories`](../models/shop-app/categories.md) | 0.03 / call | sync | Returns all top-level shopping categories available on shop.app. Categories include a Shopify GID, display name, and… |
| [`shop-app/homepage-featured-products`](../models/shop-app/homepage-featured-products.md) | 0.03 / call | sync | Retrieves featured products from the shop.app homepage feed (the product shelves shown to an anonymous visitor, such… |
| [`shop-app/merchant-info`](../models/shop-app/merchant-info.md) | 0.03 / call | sync | Retrieves merchant profile information including name, website, reviews, contacts, store sections, and visual theme.… |
| [`shop-app/merchant-products`](../models/shop-app/merchant-products.md) | 0.03 / call | sync | Retrieves one page of a merchant's in-stock product listing, sorted by the site's most-sales order, in a single… |
| [`shop-app/product-details`](../models/shop-app/product-details.md) | 0.03 / call | sync | Retrieves full details for a single product including current price, original price (if discounted), images, rating,… |
| [`shop-app/search-autocomplete`](../models/shop-app/search-autocomplete.md) | 0.03 / call | sync | Fetches search autocomplete suggestions for a query prefix. Returns both query suggestions (text completions) and… |
| [`shop-app/search-merchants-by-category`](../models/shop-app/search-merchants-by-category.md) | 0.03 / call | sync | Searches for merchants within a shop.app category page. |
| [`shop-app/search-products`](../models/shop-app/search-products.md) | 0.03 / call | sync | Searches shop.app products globally by a free-text keyword and returns one page of matching products from the site's… |
| [`shopee/categories`](../models/shopee/categories.md) | example: 0.001 | sync | List the full category hierarchy for a specific regional Shopee store. |
| [`shopee/flash-sales`](../models/shopee/flash-sales.md) | example: 0.025397 | sync | List flash sale products displayed on the home page of a regional Shopee store. Takes an optional country code and an… |
| [`shopee/home-feed`](../models/shopee/home-feed.md) | example: 0.045 | sync | List products featured in the Daily Discover home page feed across supported Shopee country stores. Returns platform… |
| [`shopee/official-shops`](../models/shopee/official-shops.md) | example: 0.045 | sync | List official brand shops for a specific Shopee regional market using country codes. Returns 100 shops per page with… |
| [`shopee/search-suggest`](../models/shopee/search-suggest.md) | example: 0.001 | sync | Get autocomplete search query recommendations and their platform rankings for a keyword on Shopee regional marketplaces. |
| [`shopee/search/facets`](../models/shopee/search/facets.md) | 0.028571 / call | sync | Get the category facets Shopee shows for a search keyword, to see which categories a query maps to on each site. |
| [`shopee/trending-searches`](../models/shopee/trending-searches.md) | example: 0.001 | sync | List current trending search terms across regional Shopee marketplaces by country code. |
| [`shopify/catalog-lookup-catalog`](../models/shopify/catalog-lookup-catalog.md) | ~0.01 | sync | Look up 1–50 products using product_ids returned by search, or product URLs. |
| [`shopify/catalog-search-catalog`](../models/shopify/catalog-search-catalog.md) | ~0.01 | sync | Search products across Shopify merchants by query, such as trail running shoes under $150. |
| [`shopify/collections`](../models/shopify/collections.md) | example: 0.097188 | sync | List product collections from any public Shopify store using its domain. |
| [`shopify/product`](../models/shopify/product.md) | ~0.00085 | sync | Look up one product on any public Shopify store by its handle or product page URL and get title, vendor, type, tags,… |
| [`shopify/products`](../models/shopify/products.md) | ~0.00085 | sync | List the products of any public Shopify store by its domain, a page at a time, with title, vendor, type, tags, price… |
| [`shopify/search`](../models/shopify/search.md) | ~0.00085 | sync | Search one public Shopify store's products by keyword with the store's own search and get its top matches with title,… |
| [`shopify/store`](../models/shopify/store.md) | ~0.00085 | sync | Look up any public Shopify store by its domain and get its name, description, currency, country and city, the… |
| [`shopify/storefront-lookup-catalog`](../models/shopify/storefront-lookup-catalog.md) | ~0.01 | sync | Look up 1–10 product_ids within store_domain. |
| [`shopify/storefront-search-catalog`](../models/shopify/storefront-search-catalog.md) | ~0.01 | sync | Search products in a Shopify store by store_domain and query, or leave query empty to browse. |
| [`shopping-yahoo-co-jp/search`](../models/shopping-yahoo-co-jp/search.md) | ~0.01 | sync | To find products, compare prices or check availability on Yahoo! |
| [`similarweb/marketing-channel-share`](../models/similarweb/marketing-channel-share.md) | ~0.5 | sync | Get the share of a website's visits from each marketing channel (direct, search, social, referrals, mail, display) for… |
| [`similarweb/outgoing-referrals`](../models/similarweb/outgoing-referrals.md) | ~0.3 | sync | Get the websites a site's visitors go to next, with visits, share and change for each destination. |
| [`similarweb/ppc-spend`](../models/similarweb/ppc-spend.md) | ~0.075 | sync | Get a website's estimated monthly paid-search (PPC) ad spend in USD. |
| [`similarweb/referrals`](../models/similarweb/referrals.md) | ~0.3 | sync | Get the websites a site's referral traffic comes from, with visits, share and change for each referrer. |
| [`similarweb/search`](../models/similarweb/search.md) | example: 0.002084 | sync | Look up estimated traffic metrics, engagement rates, and category rankings for a target domain. |
| [`similarweb/traffic-engagement`](../models/similarweb/traffic-engagement.md) | ~0.075 | sync | Get a website's traffic and engagement metrics month by month: visits, page views, visit duration, bounce rate and more. |
| [`similarweb/website-top-geographies`](../models/similarweb/website-top-geographies.md) | ~0.225 | sync | Get the countries a website's traffic comes from, with share and visits for each country. |
| [`sketchfab/get-model`](../models/sketchfab/get-model.md) | ~0.01 | sync | Details and the credit line for a model found with search_models or pasted from sketchfab.com. |
| [`sketchfab/get-user`](../models/sketchfab/get-user.md) | ~0.01 | sync | Pull Sketchfab creator profiles, bios, account tiers, and model, collection, and follower counts using a username or… |
| [`sketchfab/search-models`](../models/sketchfab/search-models.md) | ~0.01 | sync | Search 3D models by query, tags, license, and face count. Get polygon counts, creator details, thumbnails, and… |
| [`skills-sh/get-skill`](../models/skills-sh/get-skill.md) | ~0.002 | sync | Inspecting a specific agent skill's instructions, description, and CLI install command. |
| [`skills-sh/list-leaderboard`](../models/skills-sh/list-leaderboard.md) | ~0.002 | sync | Discovering the most-installed agent skills on skills.sh. |
| [`skills-sh/search-skills`](../models/skills-sh/search-skills.md) | ~0.002 | sync | Finding reusable AI agent skills by framework, tool, or capability. |
| [`skyscanner/autocomplete`](../models/skyscanner/autocomplete.md) | 0.01 / call | sync | Search for Skyscanner location suggestions including airports, cities, countries, and landmarks based on a text query. |
| [`skyscanner/car-rental`](../models/skyscanner/car-rental.md) | 0.01 / call | sync | Search car rental options across suppliers on Skyscanner using location identifiers and travel dates. Returns vehicle… |
| [`skyscanner/flights`](../models/skyscanner/flights.md) | 0.01 / call | sync | Search flight itineraries, schedules, and ticket rates across travel agencies and airlines. Requires departure and… |
| [`skyscanner/hotels`](../models/skyscanner/hotels.md) | 0.01 / call | sync | Search hotel listings, property details, and partner room rates for specific travel dates using Skyscanner location… |
| [`slack/get-doc`](../models/slack/get-doc.md) | ~0.001 | sync | Get Slack developer documentation in Markdown with parsed metadata and section headings using a Web API method,… |
| [`slack/list-blog-posts`](../models/slack/list-blog-posts.md) | ~0.002 | sync | To browse or search tutorials, engineering articles, and announcements on slack.dev. |
| [`slack/list-changelog`](../models/slack/list-changelog.md) | ~0.002 | sync | To check recent Slack API changes, deprecations, and developer platform announcements. |
| [`slack/search-docs`](../models/slack/search-docs.md) | ~0.002 | sync | To find Slack Web API method docs, Events API specs, Bolt SDK guides, Block Kit docs, or changelog pages by keyword. |
| [`sleeper/league`](../models/sleeper/league.md) | ~0.01 | sync | Learn a league's lineup slots and scoring before advising on it. |
| [`sleeper/league-rosters`](../models/sleeper/league-rosters.md) | ~0.01 | sync | Lineup advice, start/sit, waiver and drop decisions for a team in a Sleeper league. |
| [`sleeper/league-users`](../models/sleeper/league-users.md) | ~0.01 | sync | Map a manager's name to their roster. |
| [`sleeper/matchups`](../models/sleeper/matchups.md) | ~0.01 | sync | Scores, opponents and start/sit checks on a week's starting lineups. |
| [`sleeper/nfl-schedule`](../models/sleeper/nfl-schedule.md) | ~0.01 | sync | Bye weeks, and whether a team's game has started. |
| [`sleeper/nfl-state`](../models/sleeper/nfl-state.md) | ~0.01 | sync | Find the current week before asking for matchups, transactions or lineup advice. |
| [`sleeper/players`](../models/sleeper/players.md) | ~0.01 | sync | Check specific players before recommending them. |
| [`sleeper/transactions`](../models/sleeper/transactions.md) | ~0.01 | sync | See who was picked up or dropped, or which waiver claims failed. |
| [`sleeper/trending-players`](../models/sleeper/trending-players.md) | ~0.01 | sync | Waiver-wire ideas; check the flags before suggesting a pickup. |
| [`slickdeals/category-deals`](../models/slickdeals/category-deals.md) | ~0.01 | sync | Browsing current deals in a product category, or when the user pastes a slickdeals.net category URL. |
| [`slickdeals/deal`](../models/slickdeals/deal.md) | ~0.00213 | sync | Fetch one Slickdeals deal by URL and get title, price, list price, store, coupon code, score, views, comments, and… |
| [`slickdeals/frontpage-deals`](../models/slickdeals/frontpage-deals.md) | ~0.01 | sync | Today's best or trending deals across all stores, or the newest frontpage deals. |
| [`slickdeals/get-deal`](../models/slickdeals/get-deal.md) | ~0.01 | sync | After frontpage_deals or search_deals, or when the user pastes a slickdeals.net/f/ link, to check a deal's price,… |
| [`slickdeals/search`](../models/slickdeals/search.md) | ~0.00213 | sync | Search Slickdeals deals by keyword with optional sort, price, discount, and page filters and get title, price, list… |
| [`slickdeals/search-deals`](../models/slickdeals/search-deals.md) | ~0.01 | sync | Search Slickdeals deal threads by keyword query. Retrieve up to 25 matching community deals sorted newest first from… |
| [`smartrecruiters/find-companies`](../models/smartrecruiters/find-companies.md) | ~0.01 | sync | When you know an employer's name but not its SmartRecruiters identifier. |
| [`smartrecruiters/get-job`](../models/smartrecruiters/get-job.md) | ~0.01 | sync | For a pasted posting URL in any SmartRecruiters shape (jobs.smartrecruiters.com/<company>/<id>-<slug>,… |
| [`smartrecruiters/list-company-jobs`](../models/smartrecruiters/list-company-jobs.md) | ~0.01 | sync | List job postings for an employer using a company name or career URL. Filter listings by location or department… |
| [`smartrecruiters/search-jobs`](../models/smartrecruiters/search-jobs.md) | ~0.01 | sync | Start here for a keyword or cross-company search, or for a company's newest openings. |
| [`snapchat/highlights`](../models/snapchat/highlights.md) | example: 0.002459 | sync | Get permanent Story highlights from a Snapchat profile using a username or profile URL. |
| [`snapchat/profile`](../models/snapchat/profile.md) | ~0.0011 | sync | Fetch a Snapchat user's public profile by username: display name, bio, subscriber count, and recent public content. |
| [`snapchat/spotlight`](../models/snapchat/spotlight.md) | ~0.0012 | sync | Get metadata, engagement statistics, and media links for a public Snapchat Spotlight post using its URL or video… |
| [`snapchat/stories`](../models/snapchat/stories.md) | example: 0.002084 | sync | Retrieve currently active public stories for a given Snapchat creator using their username or profile URL. |
| [`snapchat/user-posts`](../models/snapchat/user-posts.md) | example: 0.002084 | sync | List public Spotlight videos and clip metrics from a specified Snapchat creator profile. Provide a handle or profile… |
| [`snapchat/video`](../models/snapchat/video.md) | example: 0.002084 | sync | Look up metadata, media links, and engagement metrics for a public Snapchat Spotlight video using its URL. |
| [`socrata/describe-dataset`](../models/socrata/describe-dataset.md) | ~0.01 | sync | Before query_dataset, to learn the exact field names and types for select/where/order, and to size a dataset. |
| [`socrata/query-dataset`](../models/socrata/query-dataset.md) | ~0.01 | sync | Any question that needs actual records or aggregates from an open-data dataset (permit lookups by address or number,… |
| [`socrata/search-datasets`](../models/socrata/search-datasets.md) | ~0.01 | sync | Start here for city, county or state open data (permits, inspections, 311, code violations, business licenses, crime,… |
| [`sofitel-accor/hotel`](../models/sofitel-accor/hotel.md) | ~0.01 | sync | After list_hotels. |
| [`sofitel-accor/hotel-availability-calendar`](../models/sofitel-accor/hotel-availability-calendar.md) | ~0.01 | sync | To find open dates before calling hotel_prices. |
| [`sofitel-accor/hotel-meeting-rooms`](../models/sofitel-accor/hotel-meeting-rooms.md) | ~0.01 | sync | For banquet or conference capacity questions. |
| [`sofitel-accor/hotel-prices`](../models/sofitel-accor/hotel-prices.md) | ~0.01 | sync | For a price on given dates. |
| [`sofitel-accor/hotel-restaurant`](../models/sofitel-accor/hotel-restaurant.md) | ~0.01 | sync | With an outlet code from hotel (R00n restaurants, B00n bars). |
| [`sofitel-accor/hotel-rooms`](../models/sofitel-accor/hotel-rooms.md) | ~0.01 | sync | For room names and codes (the codes match hotel_prices offers). |
| [`sofitel-accor/hotels-best-offers`](../models/sofitel-accor/hotels-best-offers.md) | ~0.01 | sync | To compare several Sofitel hotels for the same dates. |
| [`sofitel-accor/list-hotels`](../models/sofitel-accor/list-hotels.md) | ~0.01 | sync | Start here to find a hotel's rid; every other function needs it. |
| [`sos-nh/election-calendar`](../models/sos-nh/election-calendar.md) | ~0.01 | sync | When is the NH primary, general or town election; dates and deadlines for New Hampshire elections and candidates. |
| [`sos-nh/election-documents`](../models/sos-nh/election-documents.md) | ~0.01 | sync | Find the official NH candidate list, candidate filings or primary winners documents (PDFs) for an election year; read… |
| [`sos-nh/election-results-index`](../models/sos-nh/election-results-index.md) | ~0.01 | sync | Find links to New Hampshire election result workbooks, voter checklists, and publication status flags by election… |
| [`sos-nh/primary-nominees`](../models/sos-nh/primary-nominees.md) | ~0.01 | sync | Who won the NH Democratic or Republican primary / who is the party's nominee for an office on the New Hampshire… |
| [`sos-nh/race-results`](../models/sos-nh/race-results.md) | ~0.01 | sync | NH vote counts and winners for a specific race. |
| [`sos-state-co-us/entity`](../models/sos-state-co-us/entity.md) | ~0.006 | sync | You have an entity_id from `search` (or a Colorado SOS ID number) and need the current record. |
| [`sos-state-co-us/filings`](../models/sos-state-co-us/filings.md) | ~0.01 | sync | You need due dates, filed documents or the event timeline for an entity_id from `search` or `entity`. |
| [`sos-state-co-us/search`](../models/sos-state-co-us/search.md) | ~0.01 | sync | Start here to find the 11-digit entity_id for `entity` and `filings`. |
| [`sothebys/auction`](../models/sothebys/auction.md) | ~0.01 | sync | Use after search (an Auction hit's id, or a Lot hit's auction URL) or when the user pastes… |
| [`sothebys/auction-lots`](../models/sothebys/auction-lots.md) | ~0.01 | sync | Use with an auction_id from auction or from a search Auction hit to list what is or was offered and what it fetched. |
| [`sothebys/buy-now-item`](../models/sothebys/buy-now-item.md) | ~0.01 | sync | Use when a search hit has type Buy Now (its url is https://www.sothebys.com/en/buy/_{slug}) or when the user pastes… |
| [`sothebys/lot`](../models/sothebys/lot.md) | ~0.01 | sync | Use with a lot_id from auction_lots or a search Lot hit's id, or when the user pastes… |
| [`sothebys/search`](../models/sothebys/search.md) | ~0.01 | sync | Start here for any free-text question (artist, title, sale number, auction name). |
| [`soundbible/get-sound`](../models/soundbible/get-sound.md) | ~0.01 | sync | Get audio metadata, licensing terms, and MP3 or WAV download links for any sound effect by providing a SoundBible clip… |
| [`soundbible/search-sounds`](../models/soundbible/search-sounds.md) | ~0.01 | sync | "public domain dog bark sounds", "CC BY doorbell effect with author", "SoundBible thunder sounds", or a pasted… |
| [`soundcloud/artist`](../models/soundcloud/artist.md) | example: 0.002084 | sync | Look up public metadata and account statistics for a SoundCloud artist using their profile URL. |
| [`soundcloud/artist-albums`](../models/soundcloud/artist-albums.md) | example: 0.00575 | sync | List public albums released by a specific SoundCloud artist using their profile URL, numeric user ID, or track link. |
| [`soundcloud/artist-feed`](../models/soundcloud/artist-feed.md) | example: 0.00575 | sync | List chronological profile activity, including uploads and reposts, for a specified SoundCloud artist. Accepts an… |
| [`soundcloud/artist-likes`](../models/soundcloud/artist-likes.md) | example: 0.00575 | sync | List tracks and playlists liked by a specific SoundCloud user, ordered with the most recent likes first. |
| [`soundcloud/artist-links`](../models/soundcloud/artist-links.md) | example: 0.001249 | sync | List the external website URLs and social media links displayed on a SoundCloud artist profile using their profile URL… |
| [`soundcloud/artist-playlists`](../models/soundcloud/artist-playlists.md) | example: 0.00575 | sync | List public playlists curated by a specific SoundCloud artist using their profile link or numeric ID. |
| [`soundcloud/artist-spotlight`](../models/soundcloud/artist-spotlight.md) | example: 0.00575 | sync | List pinned tracks and playlists from a SoundCloud artist profile using their profile URL or artist ID. |
| [`soundcloud/artist-top-tracks`](../models/soundcloud/artist-top-tracks.md) | example: 0.00575 | sync | Get up to 20 of an artist's most played tracks on SoundCloud using an artist profile URL, track URL, or user ID. |
| [`soundcloud/artist-tracks`](../models/soundcloud/artist-tracks.md) | example: 0.00575 | sync | List the most recent public tracks uploaded by a SoundCloud artist using their profile URL or artist ID. |
| [`soundcloud/chart-selections`](../models/soundcloud/chart-selections.md) | example: 0.00575 | sync | List curated playlist groups featured on the SoundCloud Charts page, including category titles, playlist links, and… |
| [`soundcloud/comments`](../models/soundcloud/comments.md) | example: 0.00575 | sync | List public comments for a specific SoundCloud track ordered from newest to oldest. Requires a numeric track ID and… |
| [`soundcloud/followers`](../models/soundcloud/followers.md) | example: 0.00575 | sync | List accounts following a specified SoundCloud artist using their profile URL, numeric ID, or track link. Returns… |
| [`soundcloud/following`](../models/soundcloud/following.md) | example: 0.00575 | sync | List the accounts that a specific SoundCloud user follows using a profile link, track link, or numeric user ID. |
| [`soundcloud/likers`](../models/soundcloud/likers.md) | example: 0.00575 | sync | List user accounts that liked a specific SoundCloud track in reverse chronological order. Requires a numeric track ID. |
| [`soundcloud/playlist`](../models/soundcloud/playlist.md) | example: 0.002084 | sync | Get metadata, track counts, and engagement statistics for a SoundCloud playlist using its URL. |
| [`soundcloud/playlist-likers`](../models/soundcloud/playlist-likers.md) | example: 0.00575 | sync | List accounts that liked a specific SoundCloud playlist or album, ordered from most recent to oldest. Requires a… |
| [`soundcloud/playlist-reposters`](../models/soundcloud/playlist-reposters.md) | example: 0.00575 | sync | List SoundCloud accounts that reposted a specific playlist or album, ordered from most recent to oldest. Takes a… |
| [`soundcloud/related-tracks`](../models/soundcloud/related-tracks.md) | example: 0.00575 | sync | List recommended and related tracks for a given SoundCloud track ID. Returns track metadata, artist details, and… |
| [`soundcloud/reposters`](../models/soundcloud/reposters.md) | example: 0.00575 | sync | List SoundCloud profiles that reposted a specific track, ordered from most recent to oldest. Requires a numeric track… |
| [`soundcloud/search`](../models/soundcloud/search.md) | examples: 0.002084–0.01042 | sync | Search tracks on SoundCloud by keyword to retrieve audio metadata, engagement metrics, and artist information. |
| [`soundcloud/search-albums`](../models/soundcloud/search-albums.md) | example: 0.00575 | sync | Search for SoundCloud albums matching a specified keyword query. Returns album metadata, track totals, artist details,… |
| [`soundcloud/search-playlists`](../models/soundcloud/search-playlists.md) | examples: 0.002084–0.006252 | sync | Search playlists and audio sets on SoundCloud using keyword queries. Returns playlist metadata including track counts,… |

Page 40 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-39.md) · [Next page](api-41.md)
