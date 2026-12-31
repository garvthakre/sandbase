# SandBase data APIs · `wikidata/fulltext-search` to `xiaohongshu/app-v2/product-reviews`

Page 49 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-48.md) · [Next page](api-50.md)

[Search all data APIs](https://sandbaseai.github.io/cli/catalog/#filters=type=api) · [Compare USD per call (1881 of 7678)](https://sandbaseai.github.io/cli/catalog/#filters=type=api&sort=call) · [Check free API quota](https://sandbaseai.github.io/cli/api-quota/) · [查询免费额度](https://sandbaseai.github.io/cli/zh/api-quota/)

Snapshot prices in USD. ~ marks a reference price. [Check current pricing](https://sandbaseai.github.io/cli/#inspect) before running a request.

[Browse by platform](../platforms/README.md) · [Search offline](../guides/offline-catalog.md)

| name | price (USD) | modes | description |
|---|---|---|---|
| [`wikidata/fulltext-search`](../models/wikidata/fulltext-search.md) | ~0.01 | sync | Search Wikidata items using text keywords and statement operators. Get matching entity lists with text snippets, page… |
| [`wikidata/get-claims`](../models/wikidata/get-claims.md) | ~0.01 | sync | Read a statement group in detail after `get_entity` or `search_entities`: headquarters (P159), founders (P112),… |
| [`wikidata/get-entity`](../models/wikidata/get-entity.md) | ~0.01 | sync | Entity facts for a company or brand: the Wikidata item, official website, identifiers (LEI, CIK, X/LinkedIn/Facebook… |
| [`wikidata/search-entities`](../models/wikidata/search-entities.md) | ~0.01 | sync | Find the Wikidata id (Q-number) of a company, brand, person or concept from its name, or a property id (P-number) from… |
| [`wikidata/sparql`](../models/wikidata/sparql.md) | ~0.01 | sync | Graph questions no other function answers: all companies headquartered in a city, every item with a given identifier… |
| [`wikipedia/article`](../models/wikipedia/article.md) | example: 0.001791 | sync | Look up full content, metadata, sections, categories, and references for a Wikipedia article using its page link. |
| [`wikipedia/article-search`](../models/wikipedia/article-search.md) | example: 0.11975 | sync | Search Wikipedia articles matching a keyword across language editions and get snippets, URLs, word counts, and… |
| [`wikipedia/category-members`](../models/wikipedia/category-members.md) | example: 0.129583 | sync | List articles and subcategories belonging to a specified Wikipedia category. |
| [`wikipedia/langlinks`](../models/wikipedia/langlinks.md) | example: 0.001062 | sync | List all alternate language editions of a given Wikipedia article along with their localized titles, URLs, and… |
| [`wikipedia/reference-languages`](../models/wikipedia/reference-languages.md) | ~0.001 | sync | List the language codes Wikimedia projects use, with names and writing direction, to choose the language option or… |
| [`wikipedia/reference-projects`](../models/wikipedia/reference-projects.md) | ~0.001 | sync | List the Wikimedia projects available for lookup, to find the project identifier for a language and project type, such… |
| [`wikipedia/summary`](../models/wikipedia/summary.md) | example: 0.001 | sync | Get the opening summary, descriptive metadata, coordinates, and preview images for a Wikipedia article using its URL. |
| [`wikipedia/wikidata-item`](../models/wikipedia/wikidata-item.md) | ~0.002 | sync | Read a Wikidata item by QID: labels, descriptions and aliases in every language, all statements (property values with… |
| [`wikipedia/wikidata-labels`](../models/wikipedia/wikidata-labels.md) | ~0.002 | sync | Get the name of a Wikidata item or property in every language, keyed by language code. |
| [`wikipedia/wikidata-property`](../models/wikipedia/wikidata-property.md) | ~0.002 | sync | Read a Wikidata property by PID: its labels, descriptions, datatype and statements. |
| [`wildberries/product-detail`](../models/wildberries/product-detail.md) | example: 0.001249 | sync | Look up listing information, specifications, image URLs, and sizing tables for a Wildberries product using its numeric… |
| [`wildberries/questions`](../models/wildberries/questions.md) | example: 0.007249 | sync | List customer questions and seller answers for a specific Wildberries item using its product ID or URL. |
| [`wildberries/reviews`](../models/wildberries/reviews.md) | example: 0.007249 | sync | List customer reviews for a Wildberries item using its product identifier or URL. Returns review scores, text… |
| [`wildberries/seller-info`](../models/wildberries/seller-info.md) | example: 0.00275 | sync | Look up a Wildberries merchant's legal name, trademark, and store link using their seller ID or storefront URL. |
| [`willhaben-at/filter-values`](../models/willhaben-at/filter-values.md) | ~0.001 | sync | Before a search that needs a code you do not have. |
| [`willhaben-at/listing`](../models/willhaben-at/listing.md) | ~0.004 | sync | Checking one listing found with a search or pasted as a willhaben.at link: is it still available, and its price,… |
| [`willhaben-at/search-goods`](../models/willhaben-at/search-goods.md) | ~0.004 | sync | Finding or pricing used goods in Austria: electronics, furniture, clothing, sports gear and so on. |
| [`willhaben-at/search-homes`](../models/willhaben-at/search-homes.md) | ~0.004 | sync | Finding homes to rent or buy in an Austrian town, district or state. |
| [`willhaben-at/search-vehicles`](../models/willhaben-at/search-vehicles.md) | ~0.004 | sync | Finding or comparing cars, caravans and motorhomes for sale in Austria. |
| [`wipo/get-coverage`](../models/wipo/get-coverage.md) | ~0.01 | sync | To list the office codes accepted by search_trademarks and see how fresh each collection is. |
| [`wipo/get-database-stats`](../models/wipo/get-database-stats.md) | ~0.01 | sync | For the size of the database and the distribution of records by office or country. |
| [`wipo/get-trademark`](../models/wipo/get-trademark.md) | ~0.01 | sync | After search_trademarks, with a result's st13. |
| [`wipo/search-trademarks`](../models/wipo/search-trademarks.md) | ~0.01 | sync | Start here to find trademark records and their st13 identifiers; pass an st13 to get_trademark for the full record. |
| [`wipo/suggest-terms`](../models/wipo/suggest-terms.md) | ~0.01 | sync | To expand a goods/services keyword before search_trademarks. |
| [`wongnai/categories`](../models/wongnai/categories.md) | ~0.01 | sync | Search Wongnai restaurant categories, hierarchy groups, localized Thai and English names, and active business counts… |
| [`wongnai/menu-item`](../models/wongnai/menu-item.md) | ~0.01 | sync | For the detail of a dish whose `id` came from restaurant_menu or restaurant (`favourite_menus`). |
| [`wongnai/regions`](../models/wongnai/regions.md) | ~0.01 | sync | List Thai provinces, cities, districts, and region IDs with coordinates and venue counts. Filter by city slug or… |
| [`wongnai/restaurant`](../models/wongnai/restaurant.md) | ~0.01 | sync | After search_restaurants, for the full profile of one restaurant. |
| [`wongnai/restaurant-menu`](../models/wongnai/restaurant-menu.md) | ~0.01 | sync | For current menu prices and menu photos of a restaurant found with search_restaurants. |
| [`wongnai/restaurant-photos`](../models/wongnai/restaurant-photos.md) | ~0.01 | sync | For dish and venue photos with dates for a restaurant found with search_restaurants; restaurant_menu covers… |
| [`wongnai/restaurant-reviews`](../models/wongnai/restaurant-reviews.md) | ~0.01 | sync | For review texts and dates of a restaurant found with search_restaurants. |
| [`wongnai/search-restaurants`](../models/wongnai/search-restaurants.md) | ~0.01 | sync | Start here to find restaurants in a Thai city (Bangkok 1 or 9681, Chiang Mai 373, Phuket 843; see regions) and get the… |
| [`wongnai/suggest`](../models/wongnai/suggest.md) | ~0.01 | sync | Before search_restaurants when the exact Thai keyword or category is unknown. |
| [`woocommerce/get-product`](../models/woocommerce/get-product.md) | ~0.01 | sync | Pull product descriptions, pricing, stock, images, and variations from WooCommerce stores using a product URL or store… |
| [`woot/list-category-offers`](../models/woot/list-category-offers.md) | ~0.01 | sync | Browse what Woot currently sells in a department, or its biggest discounts. |
| [`woot/list-daily-deals`](../models/woot/list-daily-deals.md) | ~0.01 | sync | The user asks what Woot's deal of the day is, or what is featured on Woot today. |
| [`woot/search-offers`](../models/woot/search-offers.md) | ~0.01 | sync | Search Woot offers by keyword. Retrieve matching items with pricing, discount rates, condition, and reviews using… |
| [`wordpress/get-core-releases`](../models/wordpress/get-core-releases.md) | ~0.002 | sync | Checking the latest stable WordPress Core version, security branches, download ZIP URLs, and runtime PHP/MySQL… |
| [`wordpress/get-plugin`](../models/wordpress/get-plugin.md) | ~0.002 | sync | Checking version, active installs, WordPress/PHP compatibility, support resolution metrics, tags, and download link… |
| [`wordpress/get-theme`](../models/wordpress/get-theme.md) | ~0.002 | sync | Inspecting a WordPress theme's version, author, downloads, rating, preview URL, tags, and PHP/WP requirements. |
| [`wordpress/search-plugins`](../models/wordpress/search-plugins.md) | ~0.002 | sync | Discovering WordPress plugins by keyword, tag, or curated browse feed (popular, featured, updated, new) with install… |
| [`wordpress/search-themes`](../models/wordpress/search-themes.md) | ~0.002 | sync | Finding WordPress themes by keyword, tag, or browse feed (popular, featured, new, updated) with version, rating,… |
| [`workable/board-job`](../models/workable/board-job.md) | ~0.01 | sync | Full text of a posting found with search. |
| [`workable/company-jobs`](../models/workable/company-jobs.md) | ~0.01 | sync | List every board posting of an employer found through search (pass its company.id) or from a pasted… |
| [`workable/employer`](../models/workable/employer.md) | ~0.01 | sync | Resolve a careers URL or slug to the employer and learn which country/city, worktype and workplace values… |
| [`workable/employer-job`](../models/workable/employer-job.md) | ~0.01 | sync | Full text, application link and application questions for a job listed by employer_jobs. |
| [`workable/employer-jobs`](../models/workable/employer-jobs.md) | ~0.01 | sync | List an employer's open roles when you know its Workable account slug or careers URL. |
| [`workable/search`](../models/workable/search.md) | ~0.002 | sync | Discovery across employers. |
| [`workday-jobs/get-job`](../models/workday-jobs/get-job.md) | ~0.01 | sync | With a pasted Workday posting URL, or career_site plus an external_path from search_jobs. |
| [`workday/job`](../models/workday/job.md) | ~0.0004 | sync | Get full details for a single job opening from a Workday careers site link, including the title, company, locations,… |
| [`workday/jobs`](../models/workday/jobs.md) | ~0.0008 | sync | List open job postings from a company's Workday career site using its portal URL and optional keyword filters. |
| [`world-bank/concept-values`](../models/world-bank/concept-values.md) | ~0.01 | sync | Get valid dimension values, including series codes and time periods, for any World Bank database using its source… |
| [`world-bank/countries`](../models/world-bank/countries.md) | ~0.01 | sync | Resolve country codes for `data`, or enumerate the members of a region or income group. |
| [`world-bank/country`](../models/world-bank/country.md) | ~0.01 | sync | Confirm a code and read its region, income level and lending type before querying data. |
| [`world-bank/data`](../models/world-bank/data.md) | ~0.01 | sync | Fetch the actual numbers once you know the indicator id(s) and country code(s). |
| [`world-bank/indicator`](../models/world-bank/indicator.md) | ~0.01 | sync | You have an indicator id and need its definition or its source before calling `data`. |
| [`world-bank/indicators`](../models/world-bank/indicators.md) | ~0.01 | sync | Discover indicator ids for `indicator` and `data`; browse a topic (see `reference` kind topic) or a database. |
| [`world-bank/metadata`](../models/world-bank/metadata.md) | ~0.01 | sync | Read the definition, license or methodology notes behind a series, or an economy's statistical profile. |
| [`world-bank/reference`](../models/world-bank/reference.md) | ~0.01 | sync | Find valid `topic_id`, `region`, `income_level` or `lending_type` codes. |
| [`world-bank/source-concepts`](../models/world-bank/source-concepts.md) | ~0.01 | sync | Before `concept_values` or `source_data` on an unfamiliar source. |
| [`world-bank/source-data`](../models/world-bank/source-data.md) | ~0.01 | sync | Use for IDS (source 6) series, or when you want the dimension-keyed form of a series from any source. |
| [`world-bank/sources`](../models/world-bank/sources.md) | ~0.01 | sync | Start here to find the source id of a database (2 WDI, 6 IDS, 15 GEM) or to read its vintage. |
| [`world-openfoodfacts/product`](../models/world-openfoodfacts/product.md) | ~0.01 | sync | You have a barcode (or a world.openfoodfacts.org product URL) and want its nutrition facts, ingredients, allergens or… |
| [`world-openfoodfacts/search`](../models/world-openfoodfacts/search.md) | ~0.01 | sync | Search food products by query, brand, category, or Nutri-Score. Retrieve matching barcodes, nutrition facts per 100g,… |
| [`world-openfoodfacts/suggest`](../models/world-openfoodfacts/suggest.md) | ~0.01 | sync | Resolve a category, brand, label or country name the user typed into the taxonomy id before filtering with `search`. |
| [`worldbank/get-project`](../models/worldbank/get-project.md) | ~0.002 | sync | Looking up full commitment, borrower, implementing agency, approval date, and status for a known World Bank project ID. |
| [`worldbank/search-documents`](../models/worldbank/search-documents.md) | ~0.002 | sync | Finding World Bank economic research, policy reports, country diagnostics, and downloadable PDF documents. |
| [`worldbank/search-news`](../models/worldbank/search-news.md) | ~0.002 | sync | Monitoring World Bank announcements, funding press releases, and policy news. |
| [`worldbank/search-projects`](../models/worldbank/search-projects.md) | ~0.002 | sync | Finding World Bank loans, grants, and infrastructure/energy/climate projects by topic, country, or status. |
| [`worldtabletennis/event-results`](../models/worldtabletennis/event-results.md) | ~0.01 | sync | Official match results for one WTT/ITTF event, identified by its numeric event id (from `events`). |
| [`worldtabletennis/events`](../models/worldtabletennis/events.md) | ~0.01 | sync | Search the WTT/ITTF tournament calendar (2022 to date, including scheduled events). |
| [`worldtabletennis/match`](../models/worldtabletennis/match.md) | ~0.01 | sync | One match card by event id and WTT document code (as listed by `event_results`): competitors with ITTF ids and… |
| [`worldtabletennis/ranking-weeks`](../models/worldtabletennis/ranking-weeks.md) | ~0.01 | sync | Published ITTF senior ranking weeks (year, week number, publication date), newest first. |
| [`worldtabletennis/rankings`](../models/worldtabletennis/rankings.md) | ~0.01 | sync | Current ITTF world ranking list. |
| [`wowhead/blue-tracker`](../models/wowhead/blue-tracker.md) | ~0.01 | sync | Official Blizzard community communication (hotfixes, dev notes, forum replies). |
| [`wowhead/blue-tracker-news`](../models/wowhead/blue-tracker-news.md) | ~0.01 | sync | Read a Blizzard news article mirrored by Wowhead Blue Tracker. |
| [`wowhead/blue-tracker-topic`](../models/wowhead/blue-tracker-topic.md) | ~0.01 | sync | Read the full Blizzard replies of a topic listed by `blue_tracker` (kind `topic`). |
| [`wowhead/comment-replies`](../models/wowhead/comment-replies.md) | ~0.01 | sync | Retrieve the complete public reply array for a comment from comments_list, including replies omitted from the page… |
| [`wowhead/comments-list`](../models/wowhead/comments-list.md) | ~0.01 | sync | Read public comments from a Wowhead guide, news article or database page. |
| [`wowhead/forum-topic`](../models/wowhead/forum-topic.md) | ~0.01 | sync | Read a thread found through forum_topics, a pasted topic URL or a last_post link. |
| [`wowhead/forum-topics`](../models/wowhead/forum-topics.md) | ~0.01 | sync | Browse or collect community discussion on a board, then read threads with forum_topic. |
| [`wowhead/guide-get`](../models/wowhead/guide-get.md) | ~0.01 | sync | Read a public Wowhead guide (class, build, leveling or any other category) with its complete authored body markup,… |
| [`wowhead/guides-search`](../models/wowhead/guides-search.md) | ~0.01 | sync | Discover public WoW guides by branch, category, title query, class and specialization. |
| [`wowhead/news-article`](../models/wowhead/news-article.md) | ~0.01 | sync | Read a news post found through `news_feed`, `news_list` or `search_suggest` (type 162) in full. |
| [`wowhead/news-feed`](../models/wowhead/news-feed.md) | ~0.01 | sync | The quickest way to get recent Wowhead news for a game branch with exact timestamps and source links (for example WoW… |
| [`wowhead/news-list`](../models/wowhead/news-list.md) | ~0.01 | sync | Browse or page through Wowhead news beyond the RSS window, or filter by news type. |
| [`wowhead/tooltip`](../models/wowhead/tooltip.md) | ~0.01 | sync | Look up a game entity's name and tooltip by id (ids come from `search_suggest`). |
| [`www-10jqka-com-cn/get-daily-kline`](../models/www-10jqka-com-cn/get-daily-kline.md) | ~0.002 | sync | Fetching recent daily price bars, trading volume, and turnover history for an A-share security. |
| [`www-10jqka-com-cn/get-financial-indicators`](../models/www-10jqka-com-cn/get-financial-indicators.md) | ~0.002 | sync | Analyzing fundamental performance and key financial ratios of a mainland China A-share company by 6-digit code. |
| [`www-10jqka-com-cn/get-financial-statement`](../models/www-10jqka-com-cn/get-financial-statement.md) | ~0.002 | sync | Inspecting line-item balance sheet, income statement, or cash flow statement data for a mainland China A-share stock. |
| [`www-10jqka-com-cn/search-stocks`](../models/www-10jqka-com-cn/search-stocks.md) | ~0.002 | sync | Resolving a company name, pinyin abbreviation, or partial ticker into a 10jqka stock code before fetching financial… |
| [`www-21st/get-component`](../models/www-21st/get-component.md) | ~0.001 | sync | Get metadata for a specific 21st.dev UI component by URL or slug. Retrieve author details, description, framework… |
| [`www-21st/list-categories`](../models/www-21st/list-categories.md) | ~0.001 | sync | Use to discover valid category slugs for search_components. |
| [`www-21st/search-components`](../models/www-21st/search-components.md) | ~0.002 | sync | Start here to discover 21st.dev UI components and obtain username/slug identifiers for get_component. |
| [`x-ai/consumer-plans`](../models/x-ai/consumer-plans.md) | ~0.01 | sync | To compare SuperGrok and X plans, find what a plan includes (Grok Bot, Imagine video, API access, usage multiple) or… |
| [`x-ai/get-bot-listing`](../models/x-ai/get-bot-listing.md) | ~0.01 | sync | To read what a marketplace bot does and how to import it, or check a Grok Bot plugin's publisher, marketplace link and… |
| [`x-ai/get-model`](../models/x-ai/get-model.md) | ~0.01 | sync | To answer what a specific Grok model supports (modalities, tools, reasoning, context, regions, rate limits) or costs. |
| [`x-ai/get-news-post`](../models/x-ai/get-news-post.md) | ~0.01 | sync | To read an xAI announcement such as a model launch, a compute partnership or a Grok Bot change, with its exact date. |
| [`x-ai/get-page`](../models/x-ai/get-page.md) | ~0.01 | sync | To read official Grok API guidance such as rate limit tiers, prompt caching rules, structured outputs or the REST API… |
| [`x-ai/get-site-page`](../models/x-ai/get-site-page.md) | ~0.01 | sync | Get page titles, outlines, links, and stripped Markdown content from x.ai, grok.com, and spacexsi.com by providing a… |
| [`x-ai/list-changelog`](../models/x-ai/list-changelog.md) | ~0.01 | sync | To see what shipped in a Grok Bot or Grok Build release, when a feature landed, or what changed recently. |
| [`x-ai/list-marketplace-bots`](../models/x-ai/list-marketplace-bots.md) | ~0.01 | sync | To find ready-made Grok Bots for a job or browse a marketplace category before reading one with get_bot_listing. |
| [`x-ai/list-models`](../models/x-ai/list-models.md) | ~0.01 | sync | To list current Grok API models, compare context windows and prices, or find which model xAI recommends for a task. |
| [`x-ai/list-news`](../models/x-ai/list-news.md) | ~0.01 | sync | To find xAI announcements (model launches, Grok Bot, compute partnerships, Colossus) and their dates before reading… |
| [`x-ai/list-pages`](../models/x-ai/list-pages.md) | ~0.01 | sync | To browse what the docs cover, list every Grok Bot or Grok Build page, or find the model-capabilities guides, before… |
| [`x-ai/model-pricing`](../models/x-ai/model-pricing.md) | ~0.01 | sync | To answer what a Grok model, tool call, batch request or storage costs. |
| [`x-ai/release-notes`](../models/x-ai/release-notes.md) | ~0.01 | sync | To find when a Grok model, API feature, price or deprecation shipped, or what changed recently. |
| [`x-ai/search-docs`](../models/x-ai/search-docs.md) | ~0.01 | sync | To find the docs.grok.com page for a Grok API topic (prompt caching, function calling, structured outputs, Batch API,… |
| [`x-rates/24h-percent-changes`](../models/x-rates/24h-percent-changes.md) | 0.03 / call | sync | Extracts the 'Percent Change in the Last 24 Hours' widget data for major currency pairs from the homepage. Returns ~8… |
| [`x-rates/convert-currency`](../models/x-rates/convert-currency.md) | 0.03 / call | sync | Performs a currency conversion from one currency to another for a given amount. Returns the converted value and a text… |
| [`x-rates/current-rates-table`](../models/x-rates/current-rates-table.md) | 0.03 / call | sync | Fetches the current exchange rates table for a given base currency against all other supported currencies. Returns… |
| [`x-rates/graph-data`](../models/x-rates/graph-data.md) | 0.03 / call | sync | Returns exchange rate trend data points for a currency pair for the current year, suitable for generating graphs. Each… |
| [`x-rates/historical-rates-table`](../models/x-rates/historical-rates-table.md) | 0.03 / call | sync | Fetches historical exchange rates for a base currency against all supported currencies on a specific date. The date… |
| [`x-rates/monthly-average`](../models/x-rates/monthly-average.md) | 0.03 / call | sync | Retrieves monthly average exchange rates for a specific currency pair for a given year. Returns up to 12 monthly data… |
| [`x-rates/supported-currencies`](../models/x-rates/supported-currencies.md) | 0.03 / call | sync | Retrieves the full list of supported currencies and their codes from x-rates.com. Returns approximately 54 currencies… |
| [`xe/all-rates`](../models/xe/all-rates.md) | 0.06 / call | sync | Get all mid-market exchange rates relative to USD. Returns a timestamp and a rates object mapping every supported… |
| [`xe/convert`](../models/xe/convert.md) | ~0.01 | sync | A single pair's current rate or a converted amount. |
| [`xe/convert-currency`](../models/xe/convert-currency.md) | 0.03 / call | sync | Convert a specific amount from source to target currency. Returns the same structure as get_live_exchange_rate with… |
| [`xe/currency-details`](../models/xe/currency-details.md) | 0.03 / call | sync | Get the ISO 2-letter country code associated with a specific currency. Useful for mapping currencies to their issuing… |
| [`xe/currency-profile`](../models/xe/currency-profile.md) | ~0.01 | sync | Reference facts about a currency. |
| [`xe/currency-symbols`](../models/xe/currency-symbols.md) | 0.03 / call | sync | Get metadata and classification for all supported currencies. Each currency includes flags for obsolete status, crypto… |
| [`xe/historical-chart-data`](../models/xe/historical-chart-data.md) | 0.03 / call | sync | Retrieve historical exchange rate data points for a currency pair. Returns multiple time-series batches at different… |
| [`xe/historical-table`](../models/xe/historical-table.md) | ~0.01 | sync | What a rate was on a given day, or a whole day's table. |
| [`xe/list-currencies`](../models/xe/list-currencies.md) | ~0.01 | sync | Discover valid codes and slugs before calling the other functions. |
| [`xe/live-exchange-rate`](../models/xe/live-exchange-rate.md) | 0.03 / call | sync | Get the live mid-market exchange rate for a specific currency pair. Computes the cross-rate from USD-based rates. When… |
| [`xe/live-rates`](../models/xe/live-rates.md) | ~0.01 | sync | Many rates against one base in one call. |
| [`xe/popular-currency-pairings`](../models/xe/popular-currency-pairings.md) | 0.03 / call | sync | Get popular currency pairings for a base currency with real-time rates and trend data including rate change,… |
| [`xe/rate-history`](../models/xe/rate-history.md) | ~0.01 | sync | Charting or trend analysis of one pair. |
| [`xianyu/channel-feed`](../models/xianyu/channel-feed.md) | example: 0.045 | sync | List items featured in specific Xianyu home-page category channels such as digital goods, fashion, or anime… |
| [`xianyu/home-feed`](../models/xianyu/home-feed.md) | example: 0.002979 | sync | List current recommended items from the Xianyu home feed, with an optional count limit. |
| [`xianyu/item/detail`](../models/xianyu/item/detail.md) | 0.028571 / call | sync | Get a Xianyu (Goofish) second-hand listing by item ID: title, price, description, images, seller and location. |
| [`xianyu/search-suggest`](../models/xianyu/search-suggest.md) | example: 0.0045 | sync | Get autocomplete suggestions displayed in the Xianyu search box for a specified keyword. |
| [`xianyu/search/items`](../models/xianyu/search/items.md) | 0.028571 / call | sync | Search Xianyu (Goofish) second-hand listings by keyword, sorted by activity, recency, seller credit or price. |
| [`xianyu/seller-info`](../models/xianyu/seller-info.md) | example: 0.004791 | sync | Get public profile details, reputation scores, and listing metrics for a specific Xianyu seller using their seller ID… |
| [`xianyu/seller-items`](../models/xianyu/seller-items.md) | example: 0.002979 | sync | List active items currently on sale for a specific Xianyu seller using their seller ID or profile URL. |
| [`xianyu/seller-reviews`](../models/xianyu/seller-reviews.md) | example: 0.024 | sync | List reviews received by a Xianyu seller along with author details, impression tags, and review tab counts using a… |
| [`xianyu/trending-searches`](../models/xianyu/trending-searches.md) | example: 0.001209 | sync | List current rotating suggested search keywords from the Xianyu search box alongside their rank order using an… |
| [`xiaohongshu/app-v2/creator-hot-inspiration-feed`](../models/xiaohongshu/app-v2/creator-hot-inspiration-feed.md) | 0.01 / call | sync | Retrieves creator center hot inspiration feed items with topic titles, popularity scores, and deeplinks. Supports… |
| [`xiaohongshu/app-v2/creator-inspiration-feed`](../models/xiaohongshu/app-v2/creator-inspiration-feed.md) | 0.01 / call | sync | Returns recommended inspiration feed items and trending topics from Xiaohongshu (RED). Supports cursor-based… |
| [`xiaohongshu/app-v2/image-note-detail`](../models/xiaohongshu/app-v2/image-note-detail.md) | 0.01 / call | sync | Returns detailed information for a Xiaohongshu image note. Queries accept a specific note identifier or a post sharing… |
| [`xiaohongshu/app-v2/note-comments`](../models/xiaohongshu/app-v2/note-comments.md) | 0.01 / call | sync | Get the comments on a Xiaohongshu note: comment text, time, likes, reply counts and location, with sorting and cursor… |
| [`xiaohongshu/app-v2/product-detail`](../models/xiaohongshu/app-v2/product-detail.md) | 0.01 / call | sync | Returns detailed product information for a specified SKU on Xiaohongshu (RED). Supply a product SKU identifier along… |
| [`xiaohongshu/app-v2/product-recommendations`](../models/xiaohongshu/app-v2/product-recommendations.md) | 0.01 / call | sync | Returns a list of recommended products based on a specified product SKU ID. Supports region-based filtering and cursor… |
| [`xiaohongshu/app-v2/product-review-overview`](../models/xiaohongshu/app-v2/product-review-overview.md) | 0.01 / call | sync | Returns product review statistics and feedback details for a specific item on Xiaohongshu (RED), filtered by SKU… |
| [`xiaohongshu/app-v2/product-reviews`](../models/xiaohongshu/app-v2/product-reviews.md) | 0.01 / call | sync | Returns customer reviews for a specified Xiaohongshu e-commerce SKU. Supports pagination, sorting strategy selection,… |

Page 49 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-48.md) · [Next page](api-50.md)
