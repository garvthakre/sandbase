# SandBase data APIs · `successfactors/get-job` to `the-numbers/search-movies`

Page 42 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-41.md) · [Next page](api-43.md)

[Search all data APIs](https://sandbaseai.github.io/cli/catalog/#filters=type=api) · [Compare USD per call (1882 of 7680)](https://sandbaseai.github.io/cli/catalog/#filters=type=api&sort=call) · [Check free API quota](https://sandbaseai.github.io/cli/api-quota/) · [查询免费额度](https://sandbaseai.github.io/cli/zh/api-quota/)

Snapshot prices in USD. ~ marks a reference price. [Check current pricing](https://sandbaseai.github.io/cli/#inspect) before running a request.

[Browse by platform](../platforms/README.md) · [Search offline](../guides/offline-catalog.md)

| name | price (USD) | modes | description |
|---|---|---|---|
| [`successfactors/get-job`](../models/successfactors/get-job.md) | ~0.01 | sync | With a pasted SuccessFactors posting URL (https://{site}/[...]/job/{slug}/{id}/), or career_site plus a search_jobs… |
| [`successfactors/search-jobs`](../models/successfactors/search-jobs.md) | ~0.01 | sync | Start here with any career-site URL running on SAP SuccessFactors / jobs2web (rmkcdn.successfactors.com assets,… |
| [`sunat-gob-pe/get-daily-exchange-rate`](../models/sunat-gob-pe/get-daily-exchange-rate.md) | ~0.002 | sync | Getting today's official Peruvian tax exchange rate (Tipo de Cambio SUNAT) for accounting, invoicing, or customs… |
| [`sunat-gob-pe/list-monthly-exchange-rates`](../models/sunat-gob-pe/list-monthly-exchange-rates.md) | ~0.002 | sync | Retrieving historical monthly SUNAT exchange rate tables for Peruvian tax reconciliation and financial reporting. |
| [`sunat-gob-pe/list-notices`](../models/sunat-gob-pe/list-notices.md) | ~0.002 | sync | Monitoring SUNAT operational advisories, filing notices, service updates, and tax announcements. |
| [`sunat-gob-pe/list-tax-calendar`](../models/sunat-gob-pe/list-tax-calendar.md) | ~0.002 | sync | Checking official monthly Peruvian tax declaration due dates (Cronograma de Obligaciones Mensuales) by RUC digit. |
| [`sunat-gob-pe/list-uit-values`](../models/sunat-gob-pe/list-uit-values.md) | ~0.002 | sync | Looking up Peru's official annual UIT reference amount for tax brackets, fines, and statutory thresholds. |
| [`sunbiz/entity`](../models/sunbiz/entity.md) | ~0.01 | sync | Look up a Florida corporate registration by document number. |
| [`sunbiz/fictitious-name`](../models/sunbiz/fictitious-name.md) | ~0.01 | sync | Resolve a DBA registration number from fictitious_names or fictitious_names_by_owner to its owning entity or individual. |
| [`sunbiz/fictitious-name-events`](../models/sunbiz/fictitious-name-events.md) | ~0.01 | sync | Inspect the amendments filed against a DBA registration; the detail function's events_filed says whether any exist. |
| [`sunbiz/fictitious-names`](../models/sunbiz/fictitious-names.md) | ~0.01 | sync | Find a Florida trade name / DBA and the registration number behind it; then call fictitious_name for the owner entity. |
| [`sunbiz/fictitious-names-by-owner`](../models/sunbiz/fictitious-names-by-owner.md) | ~0.01 | sync | Reverse lookup: from a Florida entity (document number or FEI/EIN) to the trade names it operates under. |
| [`sunbiz/search`](../models/sunbiz/search.md) | ~0.01 | sync | Browse the official alphabetical entity name list from a query. |
| [`support-apple/article`](../models/support-apple/article.md) | ~0.01 | sync | Read the full text of a support article by numeric id (from `search`, `product_docs` or a pasted support.apple.com URL). |
| [`support-apple/docs-products`](../models/support-apple/docs-products.md) | ~0.01 | sync | List Apple products, IDs, image URLs, and documentation links by category slug and locale. Group models, accessories,… |
| [`support-apple/product-docs`](../models/support-apple/product-docs.md) | ~0.01 | sync | Given a docs product_id (from `docs_products`), get the tech_specs article_id and the official document links for that… |
| [`support-apple/repair-pricing`](../models/support-apple/repair-pricing.md) | ~0.01 | sync | Repair or battery/screen replacement cost for an Apple device. |
| [`support-apple/search`](../models/support-apple/search.md) | ~0.01 | sync | Start here to find an article_id (numeric docid) for `article` or `tech_specs`. |
| [`support-apple/suggest`](../models/support-apple/suggest.md) | ~0.01 | sync | Cheap query expansion before `search`; quick links often point straight at the relevant article or repair page. |
| [`support-apple/tech-specs`](../models/support-apple/tech-specs.md) | ~0.01 | sync | Official specifications for one Apple product: capacity, size and weight, display, power and battery (fast-charge… |
| [`supremecourt/get-docket`](../models/supremecourt/get-docket.md) | ~0.002 | sync | Get U.S. Supreme Court docket records, party names, lower court details, and proceeding timelines using a case docket… |
| [`supremecourt/list-argument-transcripts`](../models/supremecourt/list-argument-transcripts.md) | ~0.002 | sync | Use when retrieving oral argument transcript PDFs, argument dates, and docket numbers for a Supreme Court term. |
| [`supremecourt/list-orders`](../models/supremecourt/list-orders.md) | ~0.002 | sync | Use when retrieving Supreme Court order lists, miscellaneous orders, and PDF links for a term. |
| [`supremecourt/list-slip-opinions`](../models/supremecourt/list-slip-opinions.md) | ~0.002 | sync | Use when retrieving Supreme Court slip opinions, citations, authoring justices, decision dates, and PDF links for a… |
| [`szse-cn/get-market-overview`](../models/szse-cn/get-market-overview.md) | ~0.002 | sync | Getting a daily snapshot of the Shenzhen Stock Exchange market summary and benchmark index levels. |
| [`szse-cn/list-indices`](../models/szse-cn/list-indices.md) | ~0.002 | sync | Discovering official Shenzhen Stock Exchange index codes and metadata. |
| [`szse-cn/list-stocks`](../models/szse-cn/list-stocks.md) | ~0.002 | sync | Looking up Shenzhen-listed A-share equities by 6-digit stock code, company short name, or browsing the SZSE stock… |
| [`szse-cn/search-announcements`](../models/szse-cn/search-announcements.md) | ~0.002 | sync | Retrieving official SZSE corporate filings, annual/quarterly reports, board resolutions, and material announcements… |
| [`szukajwarchiwach-gov-pl/find-by-reference`](../models/szukajwarchiwach-gov-pl/find-by-reference.md) | ~0.004 | sync | Turning a citation such as 39/1/0/4/18512 or 11/739/0 into the unit_id or fonds_id that unit, fonds and list_units take. |
| [`szukajwarchiwach-gov-pl/fonds`](../models/szukajwarchiwach-gov-pl/fonds.md) | ~0.004 | sync | Understanding a collection before going through it, and getting its series ids. |
| [`szukajwarchiwach-gov-pl/list-units`](../models/szukajwarchiwach-gov-pl/list-units.md) | ~0.004 | sync | Going through a fonds: every register of a parish, or the files of an office for given years. |
| [`szukajwarchiwach-gov-pl/search`](../models/szukajwarchiwach-gov-pl/search.md) | ~0.004 | sync | Finding records by a person, place or subject: wills, notarial deeds, probate and court files, maps, photographs. |
| [`szukajwarchiwach-gov-pl/search-civil-registers`](../models/szukajwarchiwach-gov-pl/search-civil-registers.md) | ~0.004 | sync | Finding where the birth, marriage and death records of a town or parish are kept and whether they are scanned. |
| [`szukajwarchiwach-gov-pl/unit`](../models/szukajwarchiwach-gov-pl/unit.md) | ~0.004 | sync | Getting the scan list and image links of a file or register, or its full metadata. |
| [`talentsforever/builds`](../models/talentsforever/builds.md) | ~0.01 | sync | Answer which talent build a WoW Forever class or spec should take at 60 or at the level 30 cap. |
| [`talentsforever/leveling`](../models/talentsforever/leveling.md) | ~0.01 | sync | Answer which talents a leveling WoW Forever character should have at its level ("level 20 Arms warrior"): pass class,… |
| [`talentsforever/talents`](../models/talentsforever/talents.md) | ~0.01 | sync | Answer what a WoW Forever talent does, what a class's trees hold, or exactly which talents a shared build link takes. |
| [`taobao/category-products`](../models/taobao/category-products.md) | example: 0.028791 | sync | List the top 20 items featured on a Taobao category page using a category identifier or page link. |
| [`taobao/item-sales`](../models/taobao/item-sales.md) | 0.028571 / call | sync | Get the 30-day sales count for a specific Taobao item using its product ID. |
| [`taobao/item/description-images`](../models/taobao/item/description-images.md) | 0.021429 / call | sync | Get the description HTML and the list of description images for a Taobao or Tmall product by item ID, for catalog… |
| [`taobao/item/detail`](../models/taobao/item/detail.md) | 0.021429 / call | sync | Get a Taobao or Tmall product by item ID: title, images, price, SKU options, delivery and seller details. |
| [`taobao/item/detail-v2`](../models/taobao/item/detail-v2.md) | 0.02 / call | sync | Get a Taobao or Tmall product by item ID: title, images, video, prices, attributes, SKU options with stock, shop and… |
| [`taobao/item/questions`](../models/taobao/item/questions.md) | 0.021429 / call | sync | Get buyer questions and answers for a Taobao or Tmall product by item ID, page by page. |
| [`taobao/item/reviews`](../models/taobao/item/reviews.md) | 0.028571 / call | sync | Get Taobao and Tmall product reviews by item ID with pagination, sorted by latest or default, for customer feedback… |
| [`taobao/search/items`](../models/taobao/search/items.md) | 0.028571 / call | sync | Search Taobao and Tmall products by keyword with titles, prices, images, sales and shop info. Sort by sales or price,… |
| [`taobao/shop-item-list`](../models/taobao/shop-item-list.md) | 0.028571 / call | sync | Get products from a Taobao or Tmall shop using both seller or user ID and shop ID, with page-based pagination and… |
| [`taobao/shop/detail`](../models/taobao/shop/detail.md) | 0.021429 / call | sync | Get a Taobao or Tmall shop's homepage info, shop categories and default product listing by seller ID and shop ID. Use… |
| [`taobao/shop/items`](../models/taobao/shop/items.md) | 0.021429 / call | sync | List products in a Taobao or Tmall shop by seller ID and shop ID, with optional keyword search, shop-category filter,… |
| [`taobao/trending-searches`](../models/taobao/trending-searches.md) | example: 0.0045 | sync | List trending search queries from the Taobao home page search box, with an optional limit parameter to cap the number… |
| [`taptap/app-detail`](../models/taptap/app-detail.md) | example: 0.002313 | sync | Look up comprehensive metadata for a specific TapTap game listing using its numeric ID or page link. |
| [`taptap/reviews`](../models/taptap/reviews.md) | example: 0.022563 | sync | Get player reviews for a TapTap game by providing a game ID or page link. Returns review text, scores, playtime,… |
| [`taptap/top-chart`](../models/taptap/top-chart.md) | example: 0.012063 | sync | List top-ranking games from TapTap charts based on hot downloads, pre-registrations, player count, or new releases. |
| [`target/product`](../models/target/product.md) | ~0.00085 | sync | Fetch a Target.com product by URL and get title, price, brand, rating, description, and images in one normalized… |
| [`target/reviews`](../models/target/reviews.md) | ~0.00085 | sync | Pull a page of 10 customer reviews for any Target.com product by URL, newest first or by helpfulness or rating:… |
| [`target/search`](../models/target/search.md) | 0.015 / call | async | Search Target products by keyword with TCIN, brand, price, sale price, rating, reviews and pickup, delivery and… |
| [`tavily/extract`](../models/tavily/extract.md) | ~0.0016 | sync | Extracts clean text content from specified web pages using their URLs. Supports basic or advanced extraction depth and… |
| [`tavily/map`](../models/tavily/map.md) | ~0.04 | sync | Discovers the URL structure of a target website without extracting full page content. Accepts a starting URL, maximum… |
| [`tavily/search`](../models/tavily/search.md) | examples: 0.008–0.016 | sync | AI-optimized web search for agents and RAG: ranked results with titles, URLs and relevant content, depth control, news… |
| [`tcgplayer/listings`](../models/tcgplayer/listings.md) | ~0.01 | sync | After product or search_products, to see who sells a productId and at what price. |
| [`tcgplayer/price-history`](../models/tcgplayer/price-history.md) | ~0.01 | sync | Trend for a known productId. |
| [`tcgplayer/product`](../models/tcgplayer/product.md) | ~0.01 | sync | One known productId (from search_products, suggest, set_price_guide) or a tcgplayer.com/product/{id} URL. |
| [`tcgplayer/product-lines`](../models/tcgplayer/product-lines.md) | ~0.01 | sync | To find the product_line url name for search_products and suggest, or the product_line_id for sets. |
| [`tcgplayer/recent-sales`](../models/tcgplayer/recent-sales.md) | ~0.01 | sync | Actual transaction prices for a known productId, newest first. |
| [`tcgplayer/search-products`](../models/tcgplayer/search-products.md) | ~0.01 | sync | Start here to find a productId by name. |
| [`tcgplayer/set-price-guide`](../models/tcgplayer/set-price-guide.md) | ~0.01 | sync | Whole-set pricing for a set_id from sets or the set_id of a product. |
| [`tcgplayer/sets`](../models/tcgplayer/sets.md) | ~0.01 | sync | To find a set_id for set_price_guide or a set url name for search_products. |
| [`tcgplayer/suggest`](../models/tcgplayer/suggest.md) | ~0.01 | sync | Quick name-to-productId resolution or typeahead. |
| [`teamtailor/application-form`](../models/teamtailor/application-form.md) | ~0.01 | sync | To see what an applicant must provide for a job (fields, CV requirement, screening questions, consents) or to verify… |
| [`teamtailor/facets`](../models/teamtailor/facets.md) | ~0.01 | sync | To discover the exact department, role, country and location values jobs accepts, and the number of openings, before… |
| [`teamtailor/job`](../models/teamtailor/job.md) | ~0.01 | sync | When you have a job id from jobs or a pasted job URL and need the full description, the employment type, remote… |
| [`teamtailor/jobs`](../models/teamtailor/jobs.md) | ~0.01 | sync | Start here with a tenant to enumerate or filter an employer's openings with id, title, URL, publication date,… |
| [`ted-europa-eu/get-notice`](../models/ted-europa-eu/get-notice.md) | ~0.01 | sync | After search_notices, or when a user gives a TED publication number or pastes a ted.europa.eu/…/notice/… link. |
| [`ted-europa-eu/search-notices`](../models/ted-europa-eu/search-notices.md) | ~0.01 | sync | Find EU public tenders, awards or prior information notices by country, sector (CPV), keyword or date; take a… |
| [`telegram/group`](../models/telegram/group.md) | example: 0.001 | sync | Look up public group metadata, member counts, and configured administrator bots for a specified Telegram group. |
| [`telegram/members`](../models/telegram/members.md) | examples: 0.001–0.05 | sync | List visible members of a public Telegram group using its username or link. |
| [`telegram/search`](../models/telegram/search.md) | examples: 0.001–0.005 | sync | Search public Telegram channel messages matching a keyword query. Returns matching posts along with channel metadata,… |
| [`telegram/user-profile`](../models/telegram/user-profile.md) | example: 0.001 | sync | Get public profile details for a Telegram personal account or bot using a username or profile link. |
| [`telegram/web/batch-channel-info`](../models/telegram/web/batch-channel-info.md) | 0.008 / call | sync | Returns basic channel profile details including title, description, and verified status for multiple public Telegram… |
| [`telegram/web/channel-info`](../models/telegram/web/channel-info.md) | 0.001 / call | sync | Returns public metadata for a Telegram channel, including title, description, verified status, and username, using the… |
| [`telegram/web/channel-posts`](../models/telegram/web/channel-posts.md) | 0.001 / call (free quota) | sync | Get a public Telegram channel's recent posts: text, media, forwards, replies, link previews, reactions, views and… |
| [`telegram/web/channel-search`](../models/telegram/web/channel-search.md) | 0.001 / call | sync | Returns messages matching a search keyword from a specific Telegram channel. Filter results using channel username,… |
| [`telegram/web/post-comments`](../models/telegram/web/post-comments.md) | 0.001 / call (free quota) | sync | Returns comments from the linked discussion group of a specified Telegram channel post. Filters include the channel… |
| [`telegram/web/post-detail`](../models/telegram/web/post-detail.md) | 0.001 / call | sync | Retrieves details for a single public Telegram channel post parsed from the web embed view. Provide the channel… |
| [`telegram/web/similar-channels`](../models/telegram/web/similar-channels.md) | 0.001 / call | sync | Returns Telegram's official similar channel recommendations based on a specified channel username for channel… |
| [`temu/batch-get-products`](../models/temu/batch-get-products.md) | 0.03 / call | sync | Batch fetch product data for multiple product IDs in one call (up to 40). For each product ID, returns both raw API… |
| [`temu/batch-get-stores`](../models/temu/batch-get-stores.md) | 0.03 / call | sync | Batch fetch store products for multiple mall IDs in one call (up to 20). |
| [`temu/continue-batch-store-session`](../models/temu/continue-batch-store-session.md) | 0.03 / call | sync | Continue paginated store sessions started by batch_get_stores. Accepts an array of opaque session tokens (from… |
| [`temu/continue-search-session`](../models/temu/continue-search-session.md) | 0.03 / call | sync | Continue a paginated search session started by start_search_session. |
| [`temu/homepage-featured`](../models/temu/homepage-featured.md) | 0.03 / call | sync | Retrieve featured/trending products from the Temu homepage. |
| [`temu/product-details`](../models/temu/product-details.md) | 0.03 / call | sync | Retrieve product details for a specific product by its numeric ID, including variant/SKU data. |
| [`temu/product-images`](../models/temu/product-images.md) | 0.03 / call | sync | Retrieve product image URLs for one or more products by their numeric IDs (up to 40 per request). |
| [`temu/search-products`](../models/temu/search-products.md) | 0.03 / call | sync | Full-text search over Temu's product catalog by keyword. |
| [`temu/start-search-session`](../models/temu/start-search-session.md) | 0.03 / call | sync | Start a paginated search session over Temu's product catalog. |
| [`temu/store-products`](../models/temu/store-products.md) | 0.03 / call | sync | Retrieve products listed by a specific store/seller on Temu, identified by mall_id. |
| [`tencent-huxuan/finder-publisher-detail`](../models/tencent-huxuan/finder-publisher-detail.md) | 0.071429 / call | sync | Look up account metrics and profile information for a Tencent Video Account creator using their unique app ID. |
| [`tencent-huxuan/finder-publisher-rank-finder-content`](../models/tencent-huxuan/finder-publisher-rank-finder-content.md) | 0.042857 / call | sync | List QQ Huxuan hot Video Account content by month and creator category, with six descending sort metrics and… |
| [`tencent-huxuan/finder-publisher-search`](../models/tencent-huxuan/finder-publisher-search.md) | 0.071429 / call | sync | Search or browses QQ Huxuan Video Account creators by optional nickname keyword with page-number pagination. Use it to… |
| [`tencent-huxuan/finder-publisher-videos`](../models/tencent-huxuan/finder-publisher-videos.md) | 0.071429 / call | sync | List recent videos from a Tencent Huxuan Video Account creator across a selected date range and content category. |
| [`tencent-huxuan/finder-video-detail`](../models/tencent-huxuan/finder-video-detail.md) | 0.071429 / call | sync | Get performance metrics for an individual QQ Huxuan video using its export identifier. |
| [`tencent-huxuan/mp-article-detail`](../models/tencent-huxuan/mp-article-detail.md) | 0.071429 / call | sync | Get detailed content and metadata for a single QQ Huxuan official account article using its unique article identifier. |
| [`tencent-huxuan/mp-publisher-articles`](../models/tencent-huxuan/mp-publisher-articles.md) | 0.071429 / call | sync | List articles associated with a Tencent Huxuan Official Account creator across a specified date range. Filter results… |
| [`tencent-huxuan/mp-publisher-detail`](../models/tencent-huxuan/mp-publisher-detail.md) | 0.071429 / call | sync | Look up profile metrics and account information for a Tencent Huxuan Official Account using its unique app ID. |
| [`tencent-huxuan/mp-publisher-search`](../models/tencent-huxuan/mp-publisher-search.md) | 0.071429 / call | sync | Search or browses QQ Huxuan Official Account creators by optional nickname or account keyword with page-number… |
| [`tendata/company/search`](../models/tendata/company/search.md) | example: 0 | async | Fuzzy-match a company name to trade company IDs, optionally filtered by ISO3 country code, for use in other customs… |
| [`tendata/trade/destination-countries`](../models/tendata/trade/destination-countries.md) | ~0.016 | async | Break down the customs records that match a trade query by destination country, with weight, USD value and shipment… |
| [`tendata/trade/exporter-names`](../models/tendata/trade/exporter-names.md) | ~0.0016 | async | List the names of exporters that match a customs trade query, without aggregates, as a low-cost way to build a… |
| [`tendata/trade/exporters`](../models/tendata/trade/exporters.md) | ~0.019 | async | Rank exporters that match a customs trade query (HS code, product, countries, ports, date window), with aggregated… |
| [`tendata/trade/exporters-summary`](../models/tendata/trade/exporters-summary.md) | ~0.064 | async | Get one aggregate summary of the exporters that match a customs trade query: exporter count, total weight, USD value… |
| [`tendata/trade/hs-codes`](../models/tendata/trade/hs-codes.md) | ~0.016 | async | Break down the customs records that match a trade query by HS code, with weight, USD value and shipment count for each… |
| [`tendata/trade/importer-names`](../models/tendata/trade/importer-names.md) | ~0.0016 | async | List the names of importers that match a customs trade query, without aggregates, as a low-cost way to build a… |
| [`tendata/trade/importers`](../models/tendata/trade/importers.md) | ~0.019 | async | Rank importers that match a customs trade query (HS code, product, countries, ports, date window), with aggregated… |
| [`tendata/trade/importers-summary`](../models/tendata/trade/importers-summary.md) | ~0.064 | async | Get one aggregate summary of the importers that match a customs trade query: importer count, total weight, USD value… |
| [`tendata/trade/origin-countries`](../models/tendata/trade/origin-countries.md) | ~0.016 | async | Break down the customs records that match a trade query by country of origin, with weight, USD value and shipment… |
| [`tendata/trade/record-count`](../models/tendata/trade/record-count.md) | example: 0 | async | Count the customs records that match a trade query before paying for rows, to check that filters are narrow enough. |
| [`tendata/trade/volume-trend`](../models/tendata/trade/volume-trend.md) | ~0.019 | async | Get the weight, USD value and shipment count of the customs records that match a trade query for each month or year in… |
| [`tenderboard-gov-bh/get-opened-bids`](../models/tenderboard-gov-bh/get-opened-bids.md) | ~0.01 | sync | After search_opened_bids. |
| [`tenderboard-gov-bh/get-tender`](../models/tenderboard-gov-bh/get-tender.md) | ~0.01 | sync | When you have a Tender Board number from search_tenders or search_opened_bids (or a pasted /TenderDetails/?id= URL). |
| [`tenderboard-gov-bh/list-award-reports`](../models/tenderboard-gov-bh/list-award-reports.md) | ~0.01 | sync | To locate the award report covering a tender's award month (for T78717(20) that is the April 2025 report). |
| [`tenderboard-gov-bh/list-purchasing-authorities`](../models/tenderboard-gov-bh/list-purchasing-authorities.md) | ~0.01 | sync | To get the exact 'ministry' string for search_tenders and search_opened_bids. |
| [`tenderboard-gov-bh/search-opened-bids`](../models/tenderboard-gov-bh/search-opened-bids.md) | ~0.01 | sync | To find who bid on a tender and at what price: search here, then call get_opened_bids with the row's tender_id… |
| [`tenderboard-gov-bh/search-tenders`](../models/tenderboard-gov-bh/search-tenders.md) | ~0.01 | sync | Start here to find a tender by keyword or purchasing authority; archived covers tenders whose closing date has passed. |
| [`tenderned-nl/get-notice`](../models/tenderned-nl/get-notice.md) | ~0.01 | sync | Pass `publication_id` from a search_notices row or the public URL. |
| [`tenderned-nl/get-notice-documents`](../models/tenderned-nl/get-notice-documents.md) | ~0.01 | sync | After get_notice, when the caller needs the tender documents. |
| [`tenderned-nl/get-notice-questions`](../models/tenderned-nl/get-notice-questions.md) | ~0.01 | sync | After get_notice for notices with an open or completed question round. |
| [`tenderned-nl/get-planned-procurement`](../models/tenderned-nl/get-planned-procurement.md) | ~0.01 | sync | Pass `id` from a list_planned_procurements row. |
| [`tenderned-nl/list-nuts-codes`](../models/tenderned-nl/list-nuts-codes.md) | ~0.01 | sync | To translate a municipality or region name into the `nuts_codes` value search_notices expects (a NUTS3 code such as… |
| [`tenderned-nl/list-planned-procurements`](../models/tenderned-nl/list-planned-procurements.md) | ~0.01 | sync | To see upcoming (not yet published) procurements. |
| [`tenderned-nl/lookup-contracting-authorities`](../models/tenderned-nl/lookup-contracting-authorities.md) | ~0.01 | sync | To resolve a buyer name (`gemeente Utrecht`, `Rijkswaterstaat`) to `authority_id` values for… |
| [`tenderned-nl/search-notices`](../models/tenderned-nl/search-notices.md) | ~0.01 | sync | Start here. |
| [`tenders-gov-au/atm-search`](../models/tenders-gov-au/atm-search.md) | ~0.01 | sync | Search Australian open procurement opportunities using keyword queries with page and sort controls to retrieve current… |
| [`tenders-gov-au/contract-detail`](../models/tenders-gov-au/contract-detail.md) | ~0.01 | sync | Pass a `cn_id` such as `CN4279555` (amendments like `CN4111658-A1` are their own ids). |
| [`tenders-gov-au/contracts-by-date`](../models/tenders-gov-au/contracts-by-date.md) | ~0.01 | sync | Use for 'what was published/started/ends between X and Y'. |
| [`tenders-wa-gov-au/get-contract`](../models/tenders-wa-gov-au/get-contract.md) | ~0.01 | sync | After list_contracts, search_contracts or get_tender (awarded), to read who won, for how much and for how long. |
| [`tenders-wa-gov-au/get-tender`](../models/tenders-wa-gov-au/get-tender.md) | ~0.01 | sync | After list_tenders or search_tenders, to read one notice in full: closing time, briefing requirement, documents,… |
| [`tenders-wa-gov-au/list-contracts`](../models/tenders-wa-gov-au/list-contracts.md) | ~0.01 | sync | To see recently awarded WA government contracts without a keyword. |
| [`tenders-wa-gov-au/list-tenders`](../models/tenders-wa-gov-au/list-tenders.md) | ~0.01 | sync | To see what is currently open, new, recently closed or awarded across all WA agencies without a keyword. |
| [`tenders-wa-gov-au/lookups`](../models/tenders-wa-gov-au/lookups.md) | ~0.01 | sync | To resolve an agency or region name to the id search_tenders / search_contracts expect. |
| [`tenders-wa-gov-au/search-contracts`](../models/tenders-wa-gov-au/search-contracts.md) | ~0.01 | sync | Search awarded WA government contracts by keywords, values, dates, or agency IDs. Get summaries with award dates,… |
| [`tenders-wa-gov-au/search-tenders`](../models/tenders-wa-gov-au/search-tenders.md) | ~0.01 | sync | Search Western Australian government tender notices by keywords, dates, region, agency, or UNSPSC code to retrieve… |
| [`terabyteshop-com-br/get-product`](../models/terabyteshop-com-br/get-product.md) | ~0.01 | sync | Current price and stock of a known product by product_id (from search_products or list_category) or by pasted… |
| [`terabyteshop-com-br/get-product-reviews`](../models/terabyteshop-com-br/get-product-reviews.md) | ~0.01 | sync | Reviews beyond the five embedded in get_product, or all reviews from offset 0. |
| [`terabyteshop-com-br/list-category`](../models/terabyteshop-com-br/list-category.md) | ~0.01 | sync | Browse a category or department when the caller has a category path or a pasted category URL rather than a search term. |
| [`terabyteshop-com-br/search-products`](../models/terabyteshop-com-br/search-products.md) | ~0.01 | sync | Find products by name, model or MPN and get their product_id and slug for get_product and get_product_reviews. |
| [`tesco/product`](../models/tesco/product.md) | 0.01 / call | sync | Retrieve product specifications, pricing, nutrition facts, and customer reviews from Tesco stores using a product… |
| [`tesco/search`](../models/tesco/search.md) | 0.01 / call | sync | Search Tesco grocery stores across multiple regions to retrieve product listings, current prices, promotional offers,… |
| [`the-numbers/box-office-chart`](../models/the-numbers/box-office-chart.md) | ~0.01 | sync | Questions about what topped the box office on a date or weekend. |
| [`the-numbers/get-franchise`](../models/the-numbers/get-franchise.md) | ~0.01 | sync | Compare the films of a series (Avatar, Star Wars, Marvel Cinematic Universe). |
| [`the-numbers/get-movie`](../models/the-numbers/get-movie.md) | ~0.01 | sync | You have a movie slug (from search_movies, a chart or a top list) or a the-numbers.com movie URL and want its money:… |
| [`the-numbers/release-schedule`](../models/the-numbers/release-schedule.md) | ~0.01 | sync | What opens in theaters this weekend or this month, or what was released in a given year. |
| [`the-numbers/search-movies`](../models/the-numbers/search-movies.md) | ~0.01 | sync | Start here when you have a title, not a slug. |

Page 42 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-41.md) · [Next page](api-43.md)
