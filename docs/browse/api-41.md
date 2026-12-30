# SandBase data APIs · `soundcloud/search-albums` to `substack/search`

Page 41 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-40.md) · [Next page](api-42.md)

[Search all data APIs](https://sandbaseai.github.io/cli/catalog/#filters=type=api) · [Compare USD per call (1882 of 7680)](https://sandbaseai.github.io/cli/catalog/#filters=type=api&sort=call) · [Check free API quota](https://sandbaseai.github.io/cli/api-quota/) · [查询免费额度](https://sandbaseai.github.io/cli/zh/api-quota/)

Snapshot prices in USD. ~ marks a reference price. [Check current pricing](https://sandbaseai.github.io/cli/#inspect) before running a request.

[Browse by platform](../platforms/README.md) · [Search offline](../guides/offline-catalog.md)

| name | price (USD) | modes | description |
|---|---|---|---|
| [`soundcloud/search-albums`](../models/soundcloud/search-albums.md) | example: 0.00575 | sync | Search for SoundCloud albums matching a specified keyword query. Returns album metadata, track totals, artist details,… |
| [`soundcloud/search-playlists`](../models/soundcloud/search-playlists.md) | examples: 0.002084–0.006252 | sync | Search playlists and audio sets on SoundCloud using keyword queries. Returns playlist metadata including track counts,… |
| [`soundcloud/search-users`](../models/soundcloud/search-users.md) | examples: 0.002084–0.006252 | sync | Search for SoundCloud user profiles, artists, and creators using a text query. Returns account details including… |
| [`soundcloud/tag`](../models/soundcloud/tag.md) | example: 0.00575 | sync | List the newest public tracks on SoundCloud associated with a specific tag. Filter by tag name to retrieve track… |
| [`soundcloud/track`](../models/soundcloud/track.md) | 0.00015 / call | async | Get a SoundCloud track by artist and track slug with title, duration, plays, likes, reposts, comments, genre, artwork… |
| [`soundcloud/track-playlists`](../models/soundcloud/track-playlists.md) | example: 0.00575 | sync | List public SoundCloud playlists that include a specific track ID. Returns playlist metadata, track counts, and… |
| [`soundcloud/user-comments`](../models/soundcloud/user-comments.md) | example: 0.00575 | sync | List public comments posted by a specific SoundCloud account across any track. Provide an artist profile URL, numeric… |
| [`soundcloud/user-reposts`](../models/soundcloud/user-reposts.md) | example: 0.00575 | sync | List tracks and playlists reposted by a specific SoundCloud user using their profile URL or user ID. |
| [`sparkfun/get-product`](../models/sparkfun/get-product.md) | ~0.001 | sync | Looking up complete specifications, description, category hierarchy, price, and availability for a known SparkFun SKU… |
| [`sparkfun/list-tutorials`](../models/sparkfun/list-tutorials.md) | ~0.002 | sync | Finding SparkFun Learn hookup guides, wiring tutorials, and engineering articles for a hardware topic or ecosystem. |
| [`sparkfun/search-categories`](../models/sparkfun/search-categories.md) | ~0.002 | sync | Search SparkFun product categories by keyword query and pagination controls to retrieve category names, URLs,… |
| [`sparkfun/search-products`](../models/sparkfun/search-products.md) | ~0.002 | sync | Finding SparkFun electronics components, development boards, sensors, kits, or robotics parts with live pricing and… |
| [`spothero/airports`](../models/spothero/airports.md) | ~0.01 | sync | Look up an airport's IATA code or destination id before search_airport_parking or destination. |
| [`spothero/cities`](../models/spothero/cities.md) | ~0.01 | sync | Check whether SpotHero covers a city and get a starting coordinate for search_parking or search_monthly_parking. |
| [`spothero/destination`](../models/spothero/destination.md) | ~0.01 | sync | Resolve a destination id to coordinates before search_parking, or show a venue's typical price ranges. |
| [`spothero/destination-events`](../models/spothero/destination-events.md) | ~0.01 | sync | Find event dates and SpotHero's event parking windows at a venue before pricing with search_parking. |
| [`spothero/facility-quote`](../models/spothero/facility-quote.md) | ~0.01 | sync | Re-price a facility found by a search for a different window, or read its full details. |
| [`spothero/facility-reviews`](../models/spothero/facility-reviews.md) | ~0.01 | sync | Read what customers say about a facility found by a search. |
| [`spothero/search-airport-parking`](../models/spothero/search-airport-parking.md) | ~0.01 | sync | Compare off-airport and on-airport parking prices for a trip; airports and their codes come from `airports`. |
| [`spothero/search-destinations`](../models/spothero/search-destinations.md) | ~0.01 | sync | Turn a venue name into a SpotHero destination_id and coordinates, then follow it into destination_events (that venue's… |
| [`spothero/search-events`](../models/spothero/search-events.md) | ~0.01 | sync | Turn a team, artist or event title into destination coordinates and an event parking window for search_parking. |
| [`spothero/search-monthly-parking`](../models/spothero/search-monthly-parking.md) | ~0.01 | sync | Find commuter or resident monthly parking near an address; coordinates come from `cities`, `destination` or `airports`. |
| [`spothero/search-parking`](../models/spothero/search-parking.md) | ~0.01 | sync | Find parking near a place or venue for a specific arrival and departure time and compare quoted prices; follow… |
| [`spotify/album`](../models/spotify/album.md) | ~0.0012 | sync | Fetch a Spotify album's tracklist, play counts, label, and release details by album URL or ID. |
| [`spotify/artist`](../models/spotify/artist.md) | ~0.0012 | sync | Fetch a Spotify artist's discography (albums, singles, top tracks) and metadata by artist URL or ID. |
| [`spotify/episode`](../models/spotify/episode.md) | example: 0.002084 | sync | Get metadata and media details for a specific Spotify podcast episode using its URL, URI, or episode ID. |
| [`spotify/lyrics`](../models/spotify/lyrics.md) | example: 0.001791 | sync | Get plain text lyrics and synchronized line timestamps for a track using its Spotify URL, URI, or ID. |
| [`spotify/play-count`](../models/spotify/play-count.md) | ~0.0022 | sync | Fetch stream counts and stats for a Spotify track, album, or artist URL. |
| [`spotify/playlist`](../models/spotify/playlist.md) | example: 0.002084 | sync | Retrieve metadata and track listings for a Spotify playlist using its URL, URI, or identifier. |
| [`spotify/podcast`](../models/spotify/podcast.md) | ~0.0012 | sync | Fetch a Spotify podcast show's name, publisher, description, rating, and topics by show URL or ID. |
| [`spotify/podcast-episodes`](../models/spotify/podcast-episodes.md) | ~0.0012 | sync | List a Spotify podcast show's episodes with titles, durations, descriptions, and release dates by show URL or ID. |
| [`spotify/profile`](../models/spotify/profile.md) | example: 0.002084 | sync | Look up metadata and track listings for Spotify entities using an open.spotify.com URL, Spotify URI, or raw entity ID. |
| [`spotify/search`](../models/spotify/search.md) | ~0.0012 | sync | Search Spotify for matching tracks, albums, artists, podcasts, and playlists by keyword. |
| [`spotify/track`](../models/spotify/track.md) | ~0.0012 | sync | Fetch a Spotify track's play count, popularity, duration, and album details by track URL or ID. |
| [`spotify/user`](../models/spotify/user.md) | example: 0.002084 | sync | Get public profile information, verification status, and public playlists for a Spotify user account using their… |
| [`spreaker/get-episode`](../models/spreaker/get-episode.md) | ~0.01 | sync | You have an episode_id or a spreaker.com/episode/ URL. |
| [`spreaker/get-organization`](../models/spreaker/get-organization.md) | ~0.01 | sync | You have an organization_id or a spreaker.com/organization/ URL. |
| [`spreaker/get-show`](../models/spreaker/get-show.md) | ~0.01 | sync | You have a show_id or a spreaker.com/podcast/ URL and need the show's metadata. |
| [`spreaker/get-user`](../models/spreaker/get-user.md) | ~0.01 | sync | You have a user_id (author_id on shows/episodes) or a spreaker.com/user/ URL. |
| [`spreaker/list-category-shows`](../models/spreaker/list-category-shows.md) | ~0.01 | sync | Browse podcasts by topic; category permalinks and ids come back on get_show and list_user_shows results. |
| [`spreaker/list-organization-shows`](../models/spreaker/list-organization-shows.md) | ~0.01 | sync | Enumerate a network's podcasts after get_organization. |
| [`spreaker/list-show-episodes`](../models/spreaker/list-show-episodes.md) | ~0.01 | sync | Enumerate a show's episodes after get_show or search_shows. |
| [`spreaker/list-user-episodes`](../models/spreaker/list-user-episodes.md) | ~0.01 | sync | Follow everything one publisher releases regardless of show. |
| [`spreaker/list-user-shows`](../models/spreaker/list-user-shows.md) | ~0.01 | sync | Enumerate a network's or author's podcasts after get_user. |
| [`sprouts/product`](../models/sprouts/product.md) | 0.00015 / call | async | Get a Sprouts Farmers Market product by URL with name, price, size, description and store availability. |
| [`sprouts/search`](../models/sprouts/search.md) | 0.00015 / call | async | Search Sprouts Farmers Market grocery products by keyword with name, price, size and product URL, optionally for a… |
| [`ssd-jpl-nasa/lookup-object`](../models/ssd-jpl-nasa/lookup-object.md) | ~0.01 | sync | First step when you have a name (Mars, Voyager, Apophis, Halley, JWST) and need the exact Horizons target ID for… |
| [`sse-com-cn/company-announcements`](../models/sse-com-cn/company-announcements.md) | ~0.01 | sync | Regulatory filings and notices of one company; the pdf_url points at the document. |
| [`sse-com-cn/company-profile`](../models/sse-com-cn/company-profile.md) | ~0.01 | sync | Details of one listed company after finding its code with listed_stocks. |
| [`sse-com-cn/delisted-stocks`](../models/sse-com-cn/delisted-stocks.md) | ~0.01 | sync | Delisted Shanghai companies and their delisting dates. |
| [`sse-com-cn/listed-stocks`](../models/sse-com-cn/listed-stocks.md) | ~0.01 | sync | Enumerate or look up listed Shanghai stocks; the company_code feeds company_profile, company_announcements and quote. |
| [`sse-com-cn/market-overview`](../models/sse-com-cn/market-overview.md) | ~0.01 | sync | Historical or latest month-end / year-end / daily counts of listed stocks per board and the market-wide trading… |
| [`sse-com-cn/market-value-ranking`](../models/sse-com-cn/market-value-ranking.md) | ~0.01 | sync | The largest companies on a board by market capitalisation, today or on a past trading day. |
| [`sse-com-cn/quote`](../models/sse-com-cn/quote.md) | ~0.01 | sync | Current prices for Shanghai stocks (600000) or SSE indices (000001 SSE Composite, 000688 STAR 50). |
| [`sse-com-cn/stock-statistics`](../models/sse-com-cn/stock-statistics.md) | ~0.01 | sync | Month-end or any-day counts of listed companies and stock lines (all stocks vs STAR; Main Board from 2021-12),… |
| [`sspai/feed`](../models/sspai/feed.md) | example: 0.012 | sync | List recommended articles from the SSPAI front page with metadata including title, author, summary, and engagement… |
| [`sspai/post-detail`](../models/sspai/post-detail.md) | example: 0.025001 | sync | Retrieve full article text and metadata from SSPAI using an article link or post ID. |
| [`sspai/search`](../models/sspai/search.md) | example: 0.045 | sync | Search SSPAI articles with titles matching a given keyword. Returns up to 20 article summaries per page along with… |
| [`sspai/tag-posts`](../models/sspai/tag-posts.md) | example: 0.045 | sync | List SSPAI articles filed under a specific tag in reverse chronological order. Accepts a tag name and returns article… |
| [`stackexchange/accepted-answers`](../models/stackexchange/accepted-answers.md) | ~0.01 | sync | Accepted answers by topic: the top questions on one site carrying every tag in `tagged` (optionally narrowed by `q`),… |
| [`stackexchange/answer`](../models/stackexchange/answer.md) | ~0.01 | sync | One answer by `answer_id` or answer `url`, or up to 100 answers by `answer_ids`, on one site. |
| [`stackexchange/answers`](../models/stackexchange/answers.md) | ~0.01 | sync | Answers to one question (by `question_id` + `site` or URL), one page per call, sorted by votes, activity or creation. |
| [`stackexchange/question`](../models/stackexchange/question.md) | ~0.01 | sync | One question identified by `question_id` + `site` or by its URL, with its answers (default: by votes) and the accepted… |
| [`stackexchange/revisions`](../models/stackexchange/revisions.md) | ~0.01 | sync | Edit history of one question or answer by `post_id` or URL, newest first, or one revision by `revision_guid`. |
| [`stackexchange/search`](../models/stackexchange/search.md) | ~0.01 | sync | Questions on one Stack Exchange site matching free text (`q`: one term or up to 5 searched together), tags, or… |
| [`stackexchange/sites`](../models/stackexchange/sites.md) | ~0.01 | sync | Sites in the Stack Exchange network with the `site` parameter every other function takes. |
| [`stackoverflow/answers`](../models/stackoverflow/answers.md) | example: 0.019188 | sync | List answers for a specific Stack Overflow or Stack Exchange question by providing its link or numeric ID. Each entry… |
| [`stackoverflow/post-detail`](../models/stackoverflow/post-detail.md) | example: 0.001 | sync | Get full question details from Stack Overflow or Stack Exchange sites using a question URL or ID. Returns the… |
| [`stackoverflow/profile`](../models/stackoverflow/profile.md) | example: 0.009 | sync | Get public profile details for a Stack Overflow or Stack Exchange user using their account ID or profile link. |
| [`stackoverflow/search`](../models/stackoverflow/search.md) | example: 0.006 | sync | Search questions across Stack Overflow or other Stack Exchange communities using keywords and optional tag filters.… |
| [`stackoverflow/trending`](../models/stackoverflow/trending.md) | example: 0.006 | sync | List hot, top-voted, or recently active questions from Stack Overflow and other Stack Exchange sites, with optional… |
| [`startpage/search`](../models/startpage/search.md) | 0.01 / call | sync | Search Startpage and retrieve organic web results, snippets, source URLs, and pagination details for a text query. |
| [`startwho/injury-report`](../models/startwho/injury-report.md) | ~0.01 | sync | Who is hurt before setting a lineup. |
| [`startwho/projections`](../models/startwho/projections.md) | ~0.01 | sync | Start/sit decisions from betting lines: this week's projected points and the props behind them. |
| [`startwho/ros-projections`](../models/startwho/ros-projections.md) | ~0.01 | sync | In-season rankings for trades and waivers. |
| [`startwho/season-projections`](../models/startwho/season-projections.md) | ~0.01 | sync | Season-long rankings for drafts or trades. |
| [`startwho/weekly-results`](../models/startwho/weekly-results.md) | ~0.01 | sync | Checking how projections held up, or a week's actual fantasy scores. |
| [`stat-gov-pl/get-variable-data`](../models/stat-gov-pl/get-variable-data.md) | ~0.002 | sync | Pull Polish territorial statistical time series and yearly observation values by variable ID, with filters for… |
| [`stat-gov-pl/list-news`](../models/stat-gov-pl/list-news.md) | ~0.002 | sync | Monitoring latest official statistical publications and press releases from Statistics Poland. |
| [`stat-gov-pl/list-subjects`](../models/stat-gov-pl/list-subjects.md) | ~0.002 | sync | Browsing the GUS/BDL statistical taxonomy to discover subject IDs and topic groups. |
| [`stat-gov-pl/search-variables`](../models/stat-gov-pl/search-variables.md) | ~0.002 | sync | Search the Statistics Poland Local Data Bank for statistical variables by keyword. Get matching variable IDs, names,… |
| [`statcan/changed-tables`](../models/statcan/changed-tables.md) | ~0.01 | sync | To see what was published on a given day, or to check whether a table was refreshed before re-reading it. |
| [`statcan/daily-release`](../models/statcan/daily-release.md) | ~0.01 | sync | To read or cite a StatCan release (CPI, Labour Force Survey, GDP) as published, and to find the tables behind it. |
| [`statcan/daily-releases`](../models/statcan/daily-releases.md) | ~0.01 | sync | To see what Statistics Canada released most recently. |
| [`statcan/search-tables`](../models/statcan/search-tables.md) | ~0.01 | sync | Start here to find the table for a topic (CPI, population estimates, labour force, farm cash receipts) or to resolve a… |
| [`statcan/table-data`](../models/statcan/table-data.md) | ~0.01 | sync | To get numbers from a table: CPI for Edmonton, Alberta population, labour force by province, farm cash receipts. |
| [`statcan/table-metadata`](../models/statcan/table-metadata.md) | ~0.01 | sync | After search_tables, to see a table's dimensions and member names before calling table_data; or to resolve a table… |
| [`statcan/vector-data`](../models/statcan/vector-data.md) | ~0.01 | sync | Pull time series observations and metadata for up to 50 Statistics Canada vectors using vector IDs, date ranges, or… |
| [`stats-gov-cn/get-release`](../models/stats-gov-cn/get-release.md) | ~0.002 | sync | Reading the full statistical commentary and data narrative of a release returned by list_releases_cn or… |
| [`stats-gov-cn/list-releases-cn`](../models/stats-gov-cn/list-releases-cn.md) | ~0.002 | sync | Monitoring China macro indicators including CPI, PPI, industrial production, retail sales, and fixed-asset investment… |
| [`stats-gov-cn/list-releases-en`](../models/stats-gov-cn/list-releases-en.md) | ~0.002 | sync | Tracking China official macroeconomic press releases in English. |
| [`steam/app`](../models/steam/app.md) | 0.00015 / call | async | Get a Steam game or app by app ID with title, price, discount, release date, developer, publisher, genres, review… |
| [`steam/app-reviews`](../models/steam/app-reviews.md) | 0.03 / call | sync | Get user reviews for a Steam product with filtering and cursor-based pagination. Returns reviews with author info… |
| [`steam/browse-games`](../models/steam/browse-games.md) | ~0.01 | sync | Free games feed (filter free) or a deal feed (filter discounted, optionally min_discount_percent). |
| [`steam/current-players`](../models/steam/current-players.md) | ~0.01 | sync | How many people are playing a game right now. |
| [`steam/featured`](../models/steam/featured.md) | 0.03 / call | sync | Get featured, special, trending, and top-selling products from the Steam store. Returns products grouped by category… |
| [`steam/game-news`](../models/steam/game-news.md) | ~0.01 | sync | Latest announcements or patch notes for a game. |
| [`steam/game-prices`](../models/steam/game-prices.md) | ~0.01 | sync | Compare prices or discounts for a batch of known appids in one storefront country. |
| [`steam/most-played`](../models/steam/most-played.md) | ~0.01 | sync | What is being played right now. |
| [`steam/search`](../models/steam/search.md) | 0.00015 / call | async | Search the Steam store by keyword and get games and apps with app ID, title, price, discount, release date and review… |
| [`steam/top-sellers`](../models/steam/top-sellers.md) | ~0.01 | sync | Best-selling games this week in a country, with prices. |
| [`steamcommunity/get-discussion`](../models/steamcommunity/get-discussion.md) | ~0.01 | sync | Pass a pasted topic link steamcommunity.com/app/<app_id>/discussions/<forum>/<topic_id>/ as url, or app_id, forum and… |
| [`steamcommunity/get-item`](../models/steamcommunity/get-item.md) | ~0.01 | sync | Use with a published file id from search_items or a pasted steamcommunity.com/sharedfiles/filedetails/?id=<id> link. |
| [`steamcommunity/list-discussions`](../models/steamcommunity/list-discussions.md) | ~0.01 | sync | Needs the game's Steam app_id (store-steampowered-com search_games resolves a name) and the subforum number from… |
| [`steamcommunity/search-items`](../models/steamcommunity/search-items.md) | ~0.01 | sync | Search public Steam Workshop items by game app ID and text query. Retrieve file metadata, user engagement counts, star… |
| [`steelcitycollectibles/get-product`](../models/steelcitycollectibles/get-product.md) | ~0.01 | sync | After search_products, list_category or list_group_breaks with a result's `slug`, or when the user pastes a… |
| [`steelcitycollectibles/list-category`](../models/steelcitycollectibles/list-category.md) | ~0.01 | sync | Browse a department instead of searching: 'all 2025 baseball boxes and cases, cheapest first'. |
| [`steelcitycollectibles/list-group-breaks`](../models/steelcitycollectibles/list-group-breaks.md) | ~0.01 | sync | For live or upcoming group breaks rather than sealed product. |
| [`steelcitycollectibles/related-products`](../models/steelcitycollectibles/related-products.md) | ~0.01 | sync | After get_product or a listing, with the numeric product `id`, to find the case/box/pack siblings and similar products. |
| [`steelcitycollectibles/search-products`](../models/steelcitycollectibles/search-products.md) | ~0.01 | sync | Start here for a product or set name ('2025 topps chrome baseball', 'pokemon prismatic evolutions'). |
| [`stepbible/expand-morphology`](../models/stepbible/expand-morphology.md) | ~0.01 | sync | Parse a word: turn the grammar code from get_tagged_verse or a lexicon part of speech into words. |
| [`stepbible/lookup-lexicon`](../models/stepbible/lookup-lexicon.md) | ~0.01 | sync | Look up biblical Hebrew and Greek lexicon data by Strong's number. Get definitions, original lemmas, transliterations,… |
| [`stepbible/search-lexicon`](../models/stepbible/search-lexicon.md) | ~0.01 | sync | Find the Strong's number of a Hebrew or Greek word, or which original words translate an English word, before… |
| [`stepstone/company`](../models/stepstone/company.md) | example: 0.001 | sync | Fetch company profile details from StepStone using a company page URL, slug, or company identifier. |
| [`stepstone/company-jobs`](../models/stepstone/company-jobs.md) | example: 0.0075 | sync | List active job postings for a specific company on StepStone using a company URL, slug, or ID. Returns up to 25 job… |
| [`stepstone/job-detail`](../models/stepstone/job-detail.md) | example: 0.001 | sync | Look up full job posting details from StepStone Germany or Austria using a job ID or URL. |
| [`stepstone/search`](../models/stepstone/search.md) | examples: 0.002084–0.02084 | sync | Search job listings on StepStone by job title or skill keyword and optional location. Returns matching postings with… |
| [`stf-jus-br/get-decision`](../models/stf-jus-br/get-decision.md) | ~0.001 | sync | Fetching the full ementa, decision text, citations, and PDF links for a specific STF record ID returned by… |
| [`stf-jus-br/list-sumulas`](../models/stf-jus-br/list-sumulas.md) | ~0.002 | sync | Retrieving binding precedents (Sumulas Vinculantes) or general STF Sumulas by topic or recency. |
| [`stf-jus-br/search-jurisprudence`](../models/stf-jus-br/search-jurisprudence.md) | ~0.002 | sync | Searching Brazilian Supreme Federal Court case law, constitutional rulings, or decisions by keyword, justice… |
| [`stockanalysis/market-movers-premarket`](../models/stockanalysis/market-movers-premarket.md) | 0.01 / call | async | Top gainers, losers, and most active stocks in the pre-market session. Each category contains query metadata and a… |
| [`stockanalysis/search-stocks`](../models/stockanalysis/search-stocks.md) | 0.01 / call | async | Full-text search for stocks and ETFs by company name or ticker symbol. Returns matches across multiple global… |
| [`stockanalysis/stock-financials-income`](../models/stockanalysis/stock-financials-income.md) | 0.01 / call | async | Detailed income statement for a stock. Returns annual financial data including revenue, gross profit, operating… |
| [`stockanalysis/stock-list`](../models/stockanalysis/stock-list.md) | 0.01 / call | async | Stocks from a curated stock list by URL slug. Returns the list title, description, stock count, and an array of stock… |
| [`stockanalysis/stock-overview`](../models/stockanalysis/stock-overview.md) | 0.01 / call | async | Real-time quote overview for a stock symbol. Returns current price, change, volume, exchange, market status, 52-week… |
| [`stockanalysis/stock-statistics`](../models/stockanalysis/stock-statistics.md) | 0.01 / call | async | Comprehensive statistics for a stock organized into categorized sections. Each section contains a text summary and a… |
| [`stockx/browse-options`](../models/stockx/browse-options.md) | ~0.01 | sync | Look up valid sort ids and brand aliases before calling search_products or browse_products. |
| [`stockx/browse-products`](../models/stockx/browse-products.md) | ~0.01 | sync | Walk a catalogue slice by category, brand, size, price range or gender instead of free text. |
| [`stockx/get-price-levels`](../models/stockx/get-price-levels.md) | ~0.01 | sync | Market depth for a product or one size variant. |
| [`stockx/get-product`](../models/stockx/get-product.md) | ~0.01 | sync | Price and market check for one known product. |
| [`stockx/get-sales`](../models/stockx/get-sales.md) | ~0.01 | sync | Recent sale prices for a product or one size. |
| [`stockx/search-products`](../models/stockx/search-products.md) | ~0.01 | sync | Find products and their url_key by keyword. |
| [`store-supermicro/configurator-options`](../models/store-supermicro/configurator-options.md) | ~0.01 | sync | Before price_configuration: which CPUs, DIMMs, drives and NICs fit a system, and what the default build costs. |
| [`store-supermicro/price-configuration`](../models/store-supermicro/price-configuration.md) | ~0.01 | sync | "How much is SYS-112H-TN with a Xeon 6515P, 8x 64GB and two 3.84TB NVMe drives?" Take SKUs from configurator_options. |
| [`store-supermicro/product`](../models/store-supermicro/product.md) | ~0.01 | sync | Details and base price for a known SKU or store.supermicro.com/us_en/<product>.html URL. |
| [`store-supermicro/search-products`](../models/store-supermicro/search-products.md) | ~0.01 | sync | Find Supermicro systems or parts by model, CPU platform or keyword ("epyc", "SYS-112H-TN", "4U GPU"). |
| [`streeteasy/building`](../models/streeteasy/building.md) | ~0.01 | sync | Who manages a NYC building, its leasing office, and which rental units are available there now. |
| [`streeteasy/rental-listing`](../models/streeteasy/rental-listing.md) | ~0.01 | sync | Details for a known rental: a streeteasy.com/building/<building>/<unit> or /rental/<id> URL, or a listing_id from… |
| [`streeteasy/rental-search`](../models/streeteasy/rental-search.md) | ~0.01 | sync | Find or monitor rental units in a NYC area or building with filters; page through every result for a daily unit-level… |
| [`stubhub/search`](../models/stubhub/search.md) | ~0.01 | sync | Search public StubHub events by keywords such as an artist, team, venue or city. |
| [`studentaid/get-page`](../models/studentaid/get-page.md) | ~0.001 | sync | Reading structured guidance, eligibility rules, loan terms, or Data Center content from a studentaid.gov path or URL. |
| [`studentaid/list-data-center-reports`](../models/studentaid/list-data-center-reports.md) | ~0.002 | sync | Finding direct download links (.xls, .xlsx, .csv, .pdf) for FSA public datasets under studentaid.gov/data-center. |
| [`studentaid/search-pages`](../models/studentaid/search-pages.md) | ~0.002 | sync | Find studentaid.gov page paths, URLs, and modification dates. Filter official sitemap records by keyword query, path… |
| [`substack/comments`](../models/substack/comments.md) | examples: 0.002084–0.01042 | sync | List comments, replies, like counts, and commenter profiles from a specific Substack post URL. |
| [`substack/notes`](../models/substack/notes.md) | examples: 0.002084–0.016672 | sync | List short-form notes and restacks for a specific Substack creator using their username or profile URL. |
| [`substack/post-search`](../models/substack/post-search.md) | example: 0.002876 | sync | Search public Substack posts across all publications by keyword. Returns matching articles with engagement metrics,… |
| [`substack/posts`](../models/substack/posts.md) | ~0.0444 | sync | Pull posts from any Substack publication by its URL, or pass a single post URL (…/p/slug) to fetch just that one… |
| [`substack/profile`](../models/substack/profile.md) | example: 0.002084 | sync | Look up account metadata, follower counts, and associated newsletters for any Substack author using their handle or… |
| [`substack/publication`](../models/substack/publication.md) | example: 0.002084 | sync | Look up profile metadata and author information for a Substack newsletter using its URL. |
| [`substack/search`](../models/substack/search.md) | examples: 0.002084–0.006252 | sync | Search Substack newsletters and creator profiles using a keyword query. |

Page 41 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-40.md) · [Next page](api-42.md)
