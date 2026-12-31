# SandBase data APIs · `poe2db-tw/search-database` to `ptt/board-posts`

Page 36 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-35.md) · [Next page](api-37.md)

[Search all data APIs](https://sandbaseai.github.io/cli/catalog/#filters=type=api) · [Compare USD per call (1881 of 7678)](https://sandbaseai.github.io/cli/catalog/#filters=type=api&sort=call) · [Check free API quota](https://sandbaseai.github.io/cli/api-quota/) · [查询免费额度](https://sandbaseai.github.io/cli/zh/api-quota/)

Snapshot prices in USD. ~ marks a reference price. [Check current pricing](https://sandbaseai.github.io/cli/#inspect) before running a request.

[Browse by platform](../platforms/README.md) · [Search offline](../guides/offline-catalog.md)

| name | price (USD) | modes | description |
|---|---|---|---|
| [`poe2db-tw/search-database`](../models/poe2db-tw/search-database.md) | ~0.002 | sync | Start here to find a Path of Exile 2 gem, unique item, passive, or wiki page slug for get_entity. |
| [`polyhaven/get-asset`](../models/polyhaven/get-asset.md) | ~0.01 | sync | Get metadata, licensing terms, and direct download URLs for a 3D asset, texture, or HDRI using an asset ID or URL,… |
| [`polyhaven/list-categories`](../models/polyhaven/list-categories.md) | ~0.01 | sync | Pick a valid category for search_assets, or see how the library is organised. |
| [`polyhaven/search-assets`](../models/polyhaven/search-assets.md) | ~0.01 | sync | Find free CC0 assets for a render or game: "4k brick PBR textures", "sunset HDRIs", "wooden chair models", or… |
| [`polymarket/activity`](../models/polymarket/activity.md) | 0.012 / call | sync | A wallet's activity feed: trades, splits, merges, redemptions, rewards and conversions, with time-range and type… |
| [`polymarket/book`](../models/polymarket/book.md) | 0.012 / call | sync | Retrieves the order book summary for a specific token ID. Includes bids, asks, market details, and last trade price. |
| [`polymarket/builders-leaderboard`](../models/polymarket/builders-leaderboard.md) | 0.012 / call | sync | Leaderboard of Polymarket builders (apps routing orders) by volume for a time period. |
| [`polymarket/builders-volume`](../models/polymarket/builders-volume.md) | 0.012 / call | sync | Daily, weekly or monthly volume of Polymarket builders over time. |
| [`polymarket/clob-markets`](../models/polymarket/clob-markets.md) | 0.012 / call | sync | Returns all CLOB-level parameters for a market in a single call — tokens, tick size, base fees, rewards, RFQ status,… |
| [`polymarket/closed-positions`](../models/polymarket/closed-positions.md) | 0.012 / call | sync | A wallet's closed positions with realized PnL, newest first, from the Data API v2. |
| [`polymarket/comments`](../models/polymarket/comments.md) | 0.00044 / call (free quota) | sync | List comments from Polymarket. Returns the official Polymarket API response unchanged. |
| [`polymarket/comments-by-id`](../models/polymarket/comments-by-id.md) | 0.00044 / call (free quota) | sync | Get comments by comment id from Polymarket. Returns the official Polymarket API response unchanged. |
| [`polymarket/comments-user-address`](../models/polymarket/comments-user-address.md) | 0.00044 / call (free quota) | sync | Get comments by user address from Polymarket. Returns the official Polymarket API response unchanged. |
| [`polymarket/events`](../models/polymarket/events.md) | 0.00044 / call (free quota) | sync | List events with offset based pagination and filter parameters. |
| [`polymarket/events-by-id`](../models/polymarket/events-by-id.md) | 0.00044 / call (free quota) | sync | Get event by id from Polymarket. Returns the official Polymarket API response unchanged. |
| [`polymarket/events-keyset`](../models/polymarket/events-keyset.md) | 0.00044 / call (free quota) | sync | List events with cursor based keyset pagination. Use next_cursor as after_cursor to fetch the next page. The offset… |
| [`polymarket/events-slug`](../models/polymarket/events-slug.md) | 0.00044 / call (free quota) | sync | Get event by slug from Polymarket. Returns the official Polymarket API response unchanged. |
| [`polymarket/events-tags`](../models/polymarket/events-tags.md) | 0.00044 / call (free quota) | sync | Get event tags from Polymarket. Returns the official Polymarket API response unchanged. |
| [`polymarket/fee-rate`](../models/polymarket/fee-rate.md) | 0.012 / call | sync | Retrieves the base fee rate for a specific token ID. The fee rate can be provided either as a query parameter or as a… |
| [`polymarket/fee-rate-by-token-id`](../models/polymarket/fee-rate-by-token-id.md) | 0.012 / call | sync | Retrieves the base fee rate for a specific token ID using the token ID as a path parameter. |
| [`polymarket/holders`](../models/polymarket/holders.md) | 0.00044 / call (free quota) | sync | Top holders of each outcome token in a market by condition ID, with balances and optional PnL. |
| [`polymarket/last-trade-price`](../models/polymarket/last-trade-price.md) | 0.012 / call | sync | Retrieves the last trade price and side for a specific token ID. Returns default values of 0.5 for price and empty… |
| [`polymarket/leaderboard`](../models/polymarket/leaderboard.md) | 0.012 / call | sync | Polymarket trader leaderboard by PnL or volume, for a time period and category. |
| [`polymarket/live-volume`](../models/polymarket/live-volume.md) | 0.00044 / call (free quota) | sync | Live taker volume for an event by event ID, in total and per market. |
| [`polymarket/market-positions`](../models/polymarket/market-positions.md) | 0.012 / call | sync | Positions held in one market by condition ID, with each holder wallet, size, value and PnL. |
| [`polymarket/markets`](../models/polymarket/markets.md) | 0.00044 / call (free quota) | sync | List markets from Polymarket. Returns the official Polymarket API response unchanged. |
| [`polymarket/markets-by-id`](../models/polymarket/markets-by-id.md) | 0.00044 / call (free quota) | sync | Get market by id from Polymarket. Returns the official Polymarket API response unchanged. |
| [`polymarket/markets-by-token`](../models/polymarket/markets-by-token.md) | 0.00044 / call | sync | Get market by token from Polymarket. Returns the official Polymarket API response unchanged. |
| [`polymarket/markets-keyset`](../models/polymarket/markets-keyset.md) | 0.00044 / call (free quota) | sync | List markets (keyset pagination) from Polymarket. Returns the official Polymarket API response unchanged. |
| [`polymarket/markets-slug`](../models/polymarket/markets-slug.md) | 0.00044 / call | sync | Get market by slug from Polymarket. Returns the official Polymarket API response unchanged. |
| [`polymarket/markets-tags`](../models/polymarket/markets-tags.md) | 0.00044 / call (free quota) | sync | Get market tags by id from Polymarket. Returns the official Polymarket API response unchanged. |
| [`polymarket/midpoint`](../models/polymarket/midpoint.md) | 0.012 / call | sync | Retrieves the midpoint price for a specific token ID. The midpoint is calculated as the average of the best bid and… |
| [`polymarket/oi`](../models/polymarket/oi.md) | 0.00044 / call (free quota) | sync | Open interest in USDC for one or more markets by condition ID. |
| [`polymarket/positions`](../models/polymarket/positions.md) | 0.012 / call | sync | A wallet's positions across their lifecycle (open, redeemable, mergeable, closed), with size, average price, current… |
| [`polymarket/price`](../models/polymarket/price.md) | 0.012 / call | sync | Retrieves the best market price for a specific token ID and side (bid or ask). Returns the best bid price for BUY side… |
| [`polymarket/prices-history`](../models/polymarket/prices-history.md) | 0.012 / call | sync | Get prices history from Polymarket. Returns the official Polymarket API response unchanged. |
| [`polymarket/public-profile`](../models/polymarket/public-profile.md) | 0.00044 / call (free quota) | sync | Get public profile by wallet address from Polymarket. Returns the official Polymarket API response unchanged. |
| [`polymarket/public-search`](../models/polymarket/public-search.md) | 0.012 / call | sync | Search markets, events, and profiles from Polymarket. Returns the official Polymarket API response unchanged. |
| [`polymarket/rewards-markets`](../models/polymarket/rewards-markets.md) | 0.012 / call | sync | Get raw rewards for a specific market from Polymarket. Returns the official Polymarket API response unchanged. |
| [`polymarket/rewards-markets-current`](../models/polymarket/rewards-markets-current.md) | 0.012 / call | sync | Returns the current active rewards configurations for markets. |
| [`polymarket/rewards-markets-multi`](../models/polymarket/rewards-markets-multi.md) | 0.012 / call | sync | Returns multiple markets with rewards and supports filtering and sorting. |
| [`polymarket/sampling-markets`](../models/polymarket/sampling-markets.md) | 0.012 / call | sync | Returns sampling markets with richer descriptive metadata, token summaries, and tags. |
| [`polymarket/sampling-simplified-markets`](../models/polymarket/sampling-simplified-markets.md) | 0.012 / call | sync | Returns sampling simplified markets with reward and token summaries. |
| [`polymarket/series`](../models/polymarket/series.md) | 0.00044 / call (free quota) | sync | List series from Polymarket. Returns the official Polymarket API response unchanged. |
| [`polymarket/series-by-id`](../models/polymarket/series-by-id.md) | 0.00044 / call (free quota) | sync | Get series by id from Polymarket. Returns the official Polymarket API response unchanged. |
| [`polymarket/simplified-markets`](../models/polymarket/simplified-markets.md) | 0.012 / call | sync | Returns simplified CLOB markets with token and reward summaries. |
| [`polymarket/sports`](../models/polymarket/sports.md) | 0.00044 / call (free quota) | sync | Get sports metadata information from Polymarket. Returns the official Polymarket API response unchanged. |
| [`polymarket/sports-market-types`](../models/polymarket/sports-market-types.md) | 0.00044 / call (free quota) | sync | Get valid sports market types from Polymarket. Returns the official Polymarket API response unchanged. |
| [`polymarket/spread`](../models/polymarket/spread.md) | 0.012 / call | sync | Retrieves the spread for a specific token ID. The spread is the difference between the best ask and best bid prices. |
| [`polymarket/supported-assets`](../models/polymarket/supported-assets.md) | 0.012 / call | sync | Get supported assets for deposits and withdrawals on the bridge. |
| [`polymarket/tags`](../models/polymarket/tags.md) | 0.00044 / call (free quota) | sync | List tags from Polymarket. Returns the official Polymarket API response unchanged. |
| [`polymarket/tags-by-id`](../models/polymarket/tags-by-id.md) | 0.00044 / call | sync | Get tag by id from Polymarket. Returns the official Polymarket API response unchanged. |
| [`polymarket/tags-related-tags`](../models/polymarket/tags-related-tags.md) | 0.00044 / call | sync | Get related tags (relationships) by tag id from Polymarket. Returns the official Polymarket API response unchanged. |
| [`polymarket/tags-related-tags-tags`](../models/polymarket/tags-related-tags-tags.md) | 0.00044 / call | sync | Get tags related to a tag id from Polymarket. Returns the official Polymarket API response unchanged. |
| [`polymarket/tags-slug`](../models/polymarket/tags-slug.md) | 0.00044 / call | sync | Get tag by slug from Polymarket. Returns the official Polymarket API response unchanged. |
| [`polymarket/tags-slug-related-tags`](../models/polymarket/tags-slug-related-tags.md) | 0.00044 / call | sync | Get related tags (relationships) by tag slug from Polymarket. Returns the official Polymarket API response unchanged. |
| [`polymarket/tags-slug-related-tags-tags`](../models/polymarket/tags-slug-related-tags-tags.md) | 0.00044 / call | sync | Get tags related to a tag slug from Polymarket. Returns the official Polymarket API response unchanged. |
| [`polymarket/teams`](../models/polymarket/teams.md) | 0.00044 / call | sync | List teams from Polymarket. Returns the official Polymarket API response unchanged. |
| [`polymarket/tick-size`](../models/polymarket/tick-size.md) | 0.012 / call | sync | Retrieves the minimum tick size (price increment) for a specific token ID. The tick size can be provided either as a… |
| [`polymarket/tick-size-by-token-id`](../models/polymarket/tick-size-by-token-id.md) | 0.012 / call | sync | Retrieves the minimum tick size (price increment) for a specific token ID using the token ID as a path parameter. |
| [`polymarket/time`](../models/polymarket/time.md) | 0.012 / call | sync | Returns the current Unix timestamp of the server. This can be used to synchronize client time with server time. |
| [`polymarket/traded`](../models/polymarket/traded.md) | 0.012 / call | sync | A wallet's profile stats: total trades, biggest win, profile views and join date. |
| [`polymarket/value`](../models/polymarket/value.md) | 0.012 / call | sync | Current USD value of a wallet's open positions, optionally limited to given markets. |
| [`portal-assessor-lacounty/get-parcel`](../models/portal-assessor-lacounty/get-parcel.md) | ~0.01 | sync | Look up classification, lot size / acreage, assessed values and building characteristics for a known AIN or APN. |
| [`portal-assessor-lacounty/get-parcel-assessment-history`](../models/portal-assessor-lacounty/get-parcel-assessment-history.md) | ~0.01 | sync | Year-by-year assessed values and the reasons they changed (transfer, new construction, CPI, decline in value). |
| [`portal-assessor-lacounty/get-parcel-change-history`](../models/portal-assessor-lacounty/get-parcel-change-history.md) | ~0.01 | sync | Trace how a parcel was created or deleted and which AIN replaced it. |
| [`portal-assessor-lacounty/get-parcel-geometry`](../models/portal-assessor-lacounty/get-parcel-geometry.md) | ~0.01 | sync | Parcel outline, gross area and perimeter, centroid, and map book/page ids for an AIN; the geometric complement to… |
| [`portal-assessor-lacounty/get-parcel-ownership-history`](../models/portal-assessor-lacounty/get-parcel-ownership-history.md) | ~0.01 | sync | Sales and transfer dates and prices for a parcel; find when the current base year was set. |
| [`portal-assessor-lacounty/search-parcels`](../models/portal-assessor-lacounty/search-parcels.md) | ~0.01 | sync | Find the AIN(s) for a street address or a tract/lot legal description before calling the parcel detail and history… |
| [`postgresql/get-doc-page`](../models/postgresql/get-doc-page.md) | ~0.002 | sync | To read a specific PostgreSQL documentation or SQL command reference page by URL or version + page filename. |
| [`postgresql/list-news`](../models/postgresql/list-news.md) | ~0.002 | sync | To retrieve recent PostgreSQL release announcements, ecosystem updates, and community news. |
| [`postgresql/list-security-advisories`](../models/postgresql/list-security-advisories.md) | ~0.002 | sync | To look up PostgreSQL CVEs, affected/fixed versions, CVSS scores, or security vulnerability history. |
| [`postgresql/list-versions`](../models/postgresql/list-versions.md) | ~0.002 | sync | To check current and supported PostgreSQL release versions, latest minor versions, or end-of-life (EOL) dates. |
| [`postgresql/search-docs`](../models/postgresql/search-docs.md) | ~0.002 | sync | To find relevant PostgreSQL SQL reference pages, configuration parameters, or administration docs by keyword. |
| [`power-larc-nasa/list-parameters`](../models/power-larc-nasa/list-parameters.md) | ~0.01 | sync | Find the code for a quantity (soil wetness, dew point, growing degree days) before asking for its history. |
| [`pracuj-pl/dictionary`](../models/pracuj-pl/dictionary.md) | ~0.01 | sync | To resolve the ids and codes returned by `facets` or accepted by `search_offers` to their labels, or to browse the… |
| [`pracuj-pl/facets`](../models/pracuj-pl/facets.md) | ~0.01 | sync | To see how a search splits by category, seniority, contract type, schedule or work mode before filtering, or to pick… |
| [`pracuj-pl/get-offer`](../models/pracuj-pl/get-offer.md) | ~0.01 | sync | After `search_offers`, or when given an offer id or a pracuj.pl/praca/...,oferta,{id} URL, to check whether an offer… |
| [`pracuj-pl/search-offers`](../models/pracuj-pl/search-offers.md) | ~0.01 | sync | Start here to find offers and their offer_id values; pass the same criteria with the next page number to paginate. |
| [`pracuj-pl/suggest`](../models/pracuj-pl/suggest.md) | ~0.01 | sync | To turn a partial or misspelled keyword into the site's canonical job title or skill, or to find the exact city name… |
| [`pricecharting/get-product`](../models/pricecharting/get-product.md) | ~0.001 | sync | Look up condition-specific market values and item metadata for video games and collectibles from PriceCharting using a… |
| [`pricecharting/search-products`](../models/pricecharting/search-products.md) | ~0.002 | sync | When searching for collectibles or video game market prices by title or keyword. |
| [`prices-azure/get-meter`](../models/prices-azure/get-meter.md) | ~0.01 | sync | When you have a `meter_id` (from search_prices, get_sku_prices, an Azure invoice or a cost export) and want its list… |
| [`prices-azure/get-sku-prices`](../models/prices-azure/get-sku-prices.md) | ~0.01 | sync | When you know the ARM SKU (`Standard_D2s_v3`, `Premium_SSD_Managed_Disks_P30`) and the region; take `arm_sku_name`… |
| [`prices-azure/search-prices`](../models/prices-azure/search-prices.md) | ~0.01 | sync | Start here for any 'what does X cost on Azure in region Y' question: Synapse dedicated SQL pool DWUs, virtual machine… |
| [`printables/get-maker`](../models/printables/get-maker.md) | ~0.01 | sync | When a model card or detail gives a maker id and you need the maker's identity or reach. |
| [`printables/get-model`](../models/printables/get-model.md) | ~0.01 | sync | When you have a model id or a printables.com/model/... |
| [`printables/get-model-comments`](../models/printables/get-model-comments.md) | ~0.01 | sync | For user feedback and print experiences on a model you already identified. |
| [`printables/list-categories`](../models/printables/list-categories.md) | ~0.01 | sync | To find a category id before browsing with list_models, or to map a model's category into the tree. |
| [`printables/list-models`](../models/printables/list-models.md) | ~0.01 | sync | Use for charts and browsing rather than keyword search: category_id from list_categories or a model card, user_id from… |
| [`printables/related-models`](../models/printables/related-models.md) | ~0.01 | sync | To widen from one known model to similar designs. |
| [`printables/search-models`](../models/printables/search-models.md) | ~0.01 | sync | Start here when you have a topic or keyword (for example ashtray, Prusa MINI spool holder). |
| [`printful/get-product`](../models/printful/get-product.md) | ~0.002 | sync | Retrieving SKU variants, base fulfillment pricing, stock availability, and print techniques for a Printful product ID. |
| [`printful/list-categories`](../models/printful/list-categories.md) | ~0.002 | sync | Discovering top-level and sub-category IDs in Printful's print-on-demand catalog. |
| [`printful/list-countries`](../models/printful/list-countries.md) | ~0.001 | sync | Checking supported Printful shipping destination country codes, regions, and state counts. |
| [`printful/search-products`](../models/printful/search-products.md) | ~0.002 | sync | Finding Printful product IDs, brands, models, techniques, and variant counts by keyword, category, brand, or product… |
| [`printify/list-brands`](../models/printify/list-brands.md) | ~0.001 | sync | List Printify blank product brands with names, IDs, slugs, and catalog URLs. Filter results by brand name substring… |
| [`printify/list-categories`](../models/printify/list-categories.md) | ~0.001 | sync | Browsing Printify apparel, accessories, and home-living catalog category paths. |
| [`printify/list-print-providers`](../models/printify/list-print-providers.md) | ~0.002 | sync | Discovering Printify print provider IDs, slugs, names, and profile URLs. |
| [`printify/search-blueprints`](../models/printify/search-blueprints.md) | ~0.002 | sync | Finding Printify blueprint IDs, blank brands, product slugs, and catalog URLs by keyword or brand. |
| [`prioritypass/get-airport-guide`](../models/prioritypass/get-airport-guide.md) | ~0.01 | sync | Terminal-level guidance for an airport that has a Priority Pass guide. |
| [`prioritypass/get-article`](../models/prioritypass/get-article.md) | ~0.01 | sync | Read a press release or blog post found through list_articles. |
| [`prioritypass/get-lounge`](../models/prioritypass/get-lounge.md) | ~0.01 | sync | Full detail for a lounge or restaurant from list_airport_lounges. |
| [`prioritypass/list-airport-lounges`](../models/prioritypass/list-airport-lounges.md) | ~0.01 | sync | List the lounges and restaurants at an airport; feed lounge_slug into get_lounge. |
| [`prioritypass/list-articles`](../models/prioritypass/list-articles.md) | ~0.01 | sync | Discover Priority Pass announcements and launches; feed slug into get_article. |
| [`prioritypass/list-country-airports`](../models/prioritypass/list-country-airports.md) | ~0.01 | sync | Enumerate the airports of a country before listing lounges per airport. |
| [`prioritypass/search-airports`](../models/prioritypass/search-airports.md) | ~0.01 | sync | Turn an airport or city name into country_slug and airport_slug before listing lounges. |
| [`prisjagt-dk/get-product`](../models/prisjagt-dk/get-product.md) | ~0.01 | sync | The current lowest price and full offer list for one known product id or product URL. |
| [`prisjagt-dk/list-category`](../models/prisjagt-dk/list-category.md) | ~0.01 | sync | Browse a whole category rather than search by text. |
| [`prisjagt-dk/price-history`](../models/prisjagt-dk/price-history.md) | ~0.01 | sync | Past prices of a known product id, to judge whether today's lowest price is a good one. |
| [`prisjagt-dk/product-reviews`](../models/prisjagt-dk/product-reviews.md) | ~0.01 | sync | What buyers say about a known product id. |
| [`prisjagt-dk/search-products`](../models/prisjagt-dk/search-products.md) | ~0.01 | sync | Search Prisjagt.dk product listings by text query and brand. Get product cards with lowest DKK prices, merchant offer… |
| [`prisjagt-dk/suggest`](../models/prisjagt-dk/suggest.md) | ~0.01 | sync | Resolve an ambiguous or partial product name to candidate product ids before search_products or get_product. |
| [`prisjakt-nu/get-price-history`](../models/prisjakt-nu/get-price-history.md) | ~0.01 | sync | Judging whether a current price is a good deal or when a product was cheapest. |
| [`prisjakt-nu/get-product`](../models/prisjakt-nu/get-product.md) | ~0.01 | sync | Comparing retailer offers and prices, or reading the specification table, for a product found with search_products or… |
| [`prisjakt-nu/get-product-reviews`](../models/prisjakt-nu/get-product-reviews.md) | ~0.01 | sync | Reading what Swedish buyers say about a product; combine with get_product for prices. |
| [`prisjakt-nu/get-store`](../models/prisjakt-nu/get-store.md) | ~0.01 | sync | Checking a retailer seen in get_product offers before buying. |
| [`prisjakt-nu/list-category`](../models/prisjakt-nu/list-category.md) | ~0.01 | sync | Browsing a category's products ranked by popularity or price instead of searching by keyword. |
| [`prisjakt-nu/search-products`](../models/prisjakt-nu/search-products.md) | ~0.01 | sync | Finding Swedish products and their lowest prices by keyword, model code or EAN; take `product_id` from `product` items… |
| [`prisjakt-nu/suggest`](../models/prisjakt-nu/suggest.md) | ~0.01 | sync | Resolving a vague or partial product name to concrete product ids or a better search phrase before searching. |
| [`product-hunt/category-posts`](../models/product-hunt/category-posts.md) | example: 0.045 | sync | List recent product launches for a specific Product Hunt category. Requires a valid category slug and accepts an… |
| [`product-hunt/comments`](../models/product-hunt/comments.md) | examples: 0.002084–0.006252 | sync | List discussion comments and threads from a Product Hunt post or product page. Supply a target Product Hunt URL and… |
| [`product-hunt/leaderboard`](../models/product-hunt/leaderboard.md) | example: 0.037188 | sync | Get the top 50 Product Hunt launches for a specific week, month, or year. Accepts an optional date string and period… |
| [`product-hunt/post-detail`](../models/product-hunt/post-detail.md) | example: 0.001 | sync | Get the current vote count, status, and metadata for an individual Product Hunt launch using its numeric post ID. |
| [`product-hunt/profile`](../models/product-hunt/profile.md) | example: 0.004167 | sync | Get profile metadata, launch details, and community ratings for a Product Hunt listing using its page URL. |
| [`product-hunt/reviews`](../models/product-hunt/reviews.md) | examples: 0.002084–0.006252 | sync | Retrieve star ratings, user feedback, pros, and cons for products on Product Hunt using a product URL. |
| [`product-hunt/trending`](../models/product-hunt/trending.md) | examples: 0.002084–0.004168 | sync | List trending products from Product Hunt over a selectable lookback window up to 30 days. Results include product… |
| [`product-recalls/eu-recall-detail`](../models/product-recalls/eu-recall-detail.md) | example: 0.001917 | sync | Get details for an individual EU Safety Gate product recall using its alert number. It returns product identifiers,… |
| [`product-recalls/eu-recall-stats`](../models/product-recalls/eu-recall-stats.md) | example: 0.0045 | sync | List aggregate counts of European Union Safety Gate product safety alerts grouped by category, origin, country, or… |
| [`product-recalls/eu-recalls`](../models/product-recalls/eu-recalls.md) | example: 0.004188 | sync | List safety alerts for non-food consumer products from the European Safety Gate system. Filter records by product… |
| [`product-recalls/identifier-search`](../models/product-recalls/identifier-search.md) | example: 0.002396 | sync | Look up US, UK, and EU product safety recalls using an Amazon ASIN, UPC, EAN barcode, SKU, or model number. |
| [`product-recalls/recall-totals`](../models/product-recalls/recall-totals.md) | example: 0.0045 | sync | Get total notice counts, recent recall numbers, and latest record dates across US, UK, and EU safety databases without… |
| [`product-recalls/search`](../models/product-recalls/search.md) | example: 0.004188 | sync | Search consumer product safety recalls across the United States, United Kingdom, and European Union using keywords or… |
| [`product-recalls/uk-recall-detail`](../models/product-recalls/uk-recall-detail.md) | example: 0.001917 | sync | Look up detailed safety recall records for a specific UK product notice using its official report link. |
| [`product-recalls/uk-recalls`](../models/product-recalls/uk-recalls.md) | example: 0.004188 | sync | List UK product recalls, safety reports, and safety alerts from the Office for Product Safety and Standards with… |
| [`product-recalls/us-recall-detail`](../models/product-recalls/us-recall-detail.md) | example: 0.001 | sync | Get detailed information about a United States Consumer Product Safety Commission recall using a recall number or… |
| [`product-recalls/us-recalls`](../models/product-recalls/us-recalls.md) | example: 0.001 | sync | List US consumer product safety recalls with details on hazards, affected units, and remedies. Filter notices by… |
| [`producthunt/get-leaderboard`](../models/producthunt/get-leaderboard.md) | ~0.01 | sync | Pull ranked Product Hunt launches, upvote totals, comment counts, and maker profiles filtered by date, time period,… |
| [`producthunt/list-category-products`](../models/producthunt/list-category-products.md) | ~0.01 | sync | List products, review counts, and category metadata from Product Hunt by category slug or URL with optional sorting… |
| [`producthunt/search-products`](../models/producthunt/search-products.md) | ~0.01 | sync | Search Product Hunt products by keyword query. Get names, taglines, website URLs, review metrics, and follower counts… |
| [`promocodes/list-top-coupons`](../models/promocodes/list-top-coupons.md) | ~0.01 | sync | For trending or popular promo codes without a specific store. |
| [`promocodes/search-stores`](../models/promocodes/search-stores.md) | ~0.01 | sync | To find the store slug for get_store_coupons when the user names a store. |
| [`psauction-se/get-filters`](../models/psauction-se/get-filters.md) | ~0.01 | sync | Before search_items, to turn a category name or a town into the item_type_ids or location slug the search takes, or to… |
| [`psauction-se/get-item`](../models/psauction-se/get-item.md) | ~0.01 | sync | After search_items or list_auction_items returned an item_number, or when given a… |
| [`psauction-se/list-auction-items`](../models/psauction-se/list-auction-items.md) | ~0.01 | sync | Walking a whole auction from list_auctions, or reading an auction's closed results. |
| [`psauction-se/list-auctions`](../models/psauction-se/list-auctions.md) | ~0.01 | sync | Discovering which auctions (bankruptcy estates, divestments, surplus sales) are open or recently closed on… |
| [`psauction-se/search-items`](../models/psauction-se/search-items.md) | ~0.01 | sync | Search auction lots and metadata from PS Auction using text queries, category IDs, location slugs, reserve status, and… |
| [`psauction-se/suggest`](../models/psauction-se/suggest.md) | ~0.01 | sync | Turning a vague or misspelled product word into better search_items queries and categories, or a quick 'what is on… |
| [`ptt/board-categories`](../models/ptt/board-categories.md) | example: 0.0045 | sync | List one level of PTT's board directory hierarchy, starting at the root level or inside a specified folder. Input an… |
| [`ptt/board-posts`](../models/ptt/board-posts.md) | example: 0.019188 | sync | List posts from a specified PTT board in reverse chronological order. It takes a board name or link and returns post… |

Page 36 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-35.md) · [Next page](api-37.md)
