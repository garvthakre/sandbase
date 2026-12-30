# SandBase data APIs · `twitter/web/user-live-status` to `vast/get-doc`

Page 46 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-45.md) · [Next page](api-47.md)

[Search all data APIs](https://sandbaseai.github.io/cli/catalog/#filters=type=api) · [Compare USD per call (1882 of 7680)](https://sandbaseai.github.io/cli/catalog/#filters=type=api&sort=call) · [Check free API quota](https://sandbaseai.github.io/cli/api-quota/) · [查询免费额度](https://sandbaseai.github.io/cli/zh/api-quota/)

Snapshot prices in USD. ~ marks a reference price. [Check current pricing](https://sandbaseai.github.io/cli/#inspect) before running a request.

[Browse by platform](../platforms/README.md) · [Search offline](../guides/offline-catalog.md)

| name | price (USD) | modes | description |
|---|---|---|---|
| [`twitter/web/user-live-status`](../models/twitter/web/user-live-status.md) | 0.001 / call | sync | Check user live status on Twitter. Returns the platform data as structured JSON. |
| [`twitter/web/user-media`](../models/twitter/web/user-media.md) | 0.001 / call | sync | Returns media posts and timeline items for a specified user profile, queried by screen name or user ID. Supports… |
| [`twitter/web/user-post-tweet`](../models/twitter/web/user-post-tweet.md) | 0.001 / call (free quota) | sync | Returns posts and tweets from a specified Twitter (X) user timeline. Users can be identified by either their screen… |
| [`twitter/web/user-profile`](../models/twitter/web/user-profile.md) | 0.001 / call (free quota) | sync | Get a Twitter / X user profile by screen name or user ID: name, bio, follower and following counts, post and media… |
| [`twitter/web/user-profiles-by-rest-ids`](../models/twitter/web/user-profiles-by-rest-ids.md) | 0.001 / call | sync | Get profiles by rest ids on Twitter. Returns the platform data as structured JSON. |
| [`twitter/web/user-tweet-replies`](../models/twitter/web/user-tweet-replies.md) | 0.001 / call | sync | Returns a timeline of replies posted by a specific Twitter user. Filter by username and paginate through responses… |
| [`twse-com-tw/daily-prices`](../models/twse-com-tw/daily-prices.md) | ~0.01 | sync | Historical daily execution prices for a stock or ETF. |
| [`twse-com-tw/etf-daily-summary`](../models/twse-com-tw/etf-daily-summary.md) | ~0.01 | sync | Whole-ETF-market snapshot for one date; empty on non-trading days. |
| [`twse-com-tw/etf-splits`](../models/twse-com-tw/etf-splits.md) | ~0.01 | sync | Corporate actions that change an ETF's raw price level; join on code and resume_date with daily_prices rows marked **. |
| [`twse-com-tw/ex-dividends`](../models/twse-com-tw/ex-dividends.md) | ~0.01 | sync | Dividend and rights events with the exchange's reference prices; filter by stock_no for one security. |
| [`twse-com-tw/list-etfs`](../models/twse-com-tw/list-etfs.md) | ~0.01 | sync | Enumerate ETF codes, or find which index an ETF tracks. |
| [`twse-com-tw/monthly-prices`](../models/twse-com-tw/monthly-prices.md) | ~0.01 | sync | Month-by-month summary for a security; one call per year. |
| [`twse-com-tw/search-securities`](../models/twse-com-tw/search-securities.md) | ~0.01 | sync | Resolve a company or ETF name to its TWSE security code before calling a per-security function; also validates that a… |
| [`twse-com-tw/trading-calendar`](../models/twse-com-tw/trading-calendar.md) | ~0.01 | sync | Check whether a date is a TWSE trading day for the published year. |
| [`twse-com-tw/upcoming-corporate-actions`](../models/twse-com-tw/upcoming-corporate-actions.md) | ~0.01 | sync | What corporate actions are scheduled next; no parameters. |
| [`twse-com-tw/yearly-prices`](../models/twse-com-tw/yearly-prices.md) | ~0.01 | sync | Long-run annual summary for a security in one call. |
| [`txsmartbuy/get-award`](../models/txsmartbuy/get-award.md) | ~0.01 | sync | Reading a buy-order award returned by search_awards. |
| [`txsmartbuy/get-grant`](../models/txsmartbuy/get-grant.md) | ~0.01 | sync | Reading a grant opportunity returned by search_grants. |
| [`txsmartbuy/get-solicitation`](../models/txsmartbuy/get-solicitation.md) | ~0.01 | sync | Reading the full notice and attachment links for an id returned by search_solicitations or found in an ESBD URL. |
| [`txsmartbuy/list-agencies`](../models/txsmartbuy/list-agencies.md) | ~0.01 | sync | Resolving an agency name to the agency_number search_solicitations and search_awards take. |
| [`txsmartbuy/list-nigp-codes`](../models/txsmartbuy/list-nigp-codes.md) | ~0.01 | sync | Validating or completing a NIGP code for the nigp_code filter. |
| [`txsmartbuy/search-awards`](../models/txsmartbuy/search-awards.md) | ~0.01 | sync | Finding Texas agency buy-order awards and vendors; follow with get_award for notes and attachments. |
| [`txsmartbuy/search-grants`](../models/txsmartbuy/search-grants.md) | ~0.01 | sync | Finding Texas state grant opportunities and their grant numbers before calling get_grant; the facets in the output… |
| [`txsmartbuy/search-solicitations`](../models/txsmartbuy/search-solicitations.md) | ~0.01 | sync | Finding Texas state procurement opportunities and their public ids before calling get_solicitation. |
| [`uber-eats/search`](../models/uber-eats/search.md) | 0.01 / call | sync | Search for restaurants and retail stores on Uber Eats using query terms and geographic locations. Returns store… |
| [`ubuntu/cve`](../models/ubuntu/cve.md) | ~0.01 | sync | You need to know whether a CVE is fixed in Ubuntu, in which release and package version, or why it is still open. |
| [`ubuntu/cves`](../models/ubuntu/cves.md) | ~0.01 | sync | Search Ubuntu security vulnerabilities, CVSS scores, and fixing USNs by package, release, priority, or status to… |
| [`ubuntu/notice`](../models/ubuntu/notice.md) | ~0.01 | sync | You have a USN or LSN id (or its URL) and need which packages and versions fix it on which Ubuntu releases. |
| [`ubuntu/notices`](../models/ubuntu/notices.md) | ~0.01 | sync | Search Ubuntu Security and Livepatch notices by CVE, package, release, or date. Retrieve affected releases, patched… |
| [`uhaul/get-location`](../models/uhaul/get-location.md) | ~0.01 | sync | You have an `entity_id` from `list_locations` (or a pasted uhaul.com/Locations/.../{id}/ URL) and need the location's… |
| [`uhaul/get-location-reviews`](../models/uhaul/get-location-reviews.md) | ~0.01 | sync | You have a location `entity_id` and want its customer feedback. |
| [`uhaul/search-truck-rates`](../models/uhaul/search-truck-rates.md) | ~0.01 | sync | The caller wants truck sizes, prices or availability for a move between two places or around one place on a date. |
| [`uhaul/suggest-locations`](../models/uhaul/suggest-locations.md) | ~0.01 | sync | Normalise a free-text place into the exact `pickup_location` / `dropoff_location` string before calling… |
| [`ulta/get-product`](../models/ulta/get-product.md) | ~0.01 | sync | Price, shades, ingredients or rating summary of a known Ulta product. |
| [`ulta/search-products`](../models/ulta/search-products.md) | ~0.01 | sync | Find Ulta products for a keyword, brand or need and compare prices and ratings. |
| [`un-comtrade/data-availability`](../models/un-comtrade/data-availability.md) | ~0.01 | sync | Before pulling data: which years/months exist for a reporter, how many records each dataset has, when it was first and… |
| [`un-comtrade/dataset-metadata`](../models/un-comtrade/dataset-metadata.md) | ~0.01 | sync | How a reporter's figures for a year were compiled (CIF vs FOB, general vs special trade system, source agency note,… |
| [`un-comtrade/mbs-series`](../models/un-comtrade/mbs-series.md) | ~0.01 | sync | Headline total imports/exports of a country over time (back to 1946) in one call, rather than summing commodity rows;… |
| [`un-comtrade/recent-releases`](../models/un-comtrade/recent-releases.md) | ~0.01 | sync | What was published or revised in the last days, or whether a given country's new annual or monthly data has landed. |
| [`un-comtrade/reference-codes`](../models/un-comtrade/reference-codes.md) | ~0.01 | sync | Resolve a country or product name to the numeric/HS code the other functions need (China -> 156, 'static converters'… |
| [`un-comtrade/tariffline-data`](../models/un-comtrade/tariffline-data.md) | ~0.01 | sync | Pull national tariff-line trade records and shipment volumes by reporting country code and period, with optional… |
| [`un-comtrade/trade-data`](../models/un-comtrade/trade-data.md) | ~0.01 | sync | Pull international trade values, net weights, and quantities by reporter country code and time period, with optional… |
| [`un-comtrade/world-share`](../models/un-comtrade/world-share.md) | ~0.01 | sync | How large a reporter is in world goods or services trade in a year or month, and whether its figures for that period… |
| [`ungm/get-contract-award`](../models/ungm/get-contract-award.md) | ~0.01 | sync | After search_contract_awards, with a row's `contract_award_id`, or when given a… |
| [`ungm/get-notice`](../models/ungm/get-notice.md) | ~0.01 | sync | After search_notices, with a row's `notice_id`, or when given a `https://www.ungm.org/Public/Notice/<id>` URL. |
| [`ungm/search-contract-awards`](../models/ungm/search-contract-awards.md) | ~0.01 | sync | To find who won UN contracts, by supplier name, agency, country or award window; pass a row's `contract_award_id` to… |
| [`ungm/search-notices`](../models/ungm/search-notices.md) | ~0.01 | sync | Search active and expired UN procurement notices by agency, country, keyword, and UNSPSC code. Retrieve tender… |
| [`ungm/search-unspsc`](../models/ungm/search-unspsc.md) | ~0.01 | sync | To turn a product or service keyword (`solar`, `vaccines`, `consulting`) into UNSPSC node ids before filtering… |
| [`uniprot/get`](../models/uniprot/get.md) | ~0.01 | sync | After `search` or `map_ids` gives an accession, or when you have one: where a protein is located in the cell and on… |
| [`uniprot/map-ids`](../models/uniprot/map-ids.md) | ~0.01 | sync | Look up UniProtKB accessions from external database IDs or gene symbols. Pass source types, organism filters, and ID… |
| [`uniprot/search`](../models/uniprot/search.md) | ~0.01 | sync | Start here to find the UniProt accession of a protein or gene ("human CD52", "insulin receptor", `gene_exact:TP53`),… |
| [`unity/get-doc-index`](../models/unity/get-doc-index.md) | ~0.002 | sync | Listing Markdown documentation guides and URLs within a specific Unity documentation product. |
| [`unity/get-package`](../models/unity/get-package.md) | ~0.002 | sync | Inspecting a Unity UPM package's latest version, compatible Unity version, dependencies, keywords, and documentation… |
| [`unity/list-doc-products`](../models/unity/list-doc-products.md) | ~0.002 | sync | List Unity documentation products, descriptions, and LLM index URLs. Filter documentation catalog entries by search… |
| [`unity/list-releases`](../models/unity/list-releases.md) | ~0.002 | sync | Checking the latest Unity 6 / LTS / Beta Editor versions, release dates, release notes URLs, and supported platforms. |
| [`unpaywall/get`](../models/unpaywall/get.md) | ~0.002 | sync | Use when you have a scholarly DOI and need its open-access status (gold, green, hybrid, bronze, closed), direct PDF… |
| [`unsplash/get-collection`](../models/unsplash/get-collection.md) | ~0.01 | sync | Reading a pasted https://unsplash.com/collections/{id}/{slug} URL. |
| [`unsplash/get-photo`](../models/unsplash/get-photo.md) | ~0.01 | sync | Reading a pasted https://unsplash.com/photos/{slug} URL, or details for a photo id from search_photos. |
| [`unsplash/get-topic`](../models/unsplash/get-topic.md) | ~0.01 | sync | Reading a pasted https://unsplash.com/t/{slug} URL. |
| [`unsplash/get-user`](../models/unsplash/get-user.md) | ~0.01 | sync | Creator details for attribution or to check whether a photographer is for hire. |
| [`unsplash/list-topics`](../models/unsplash/list-topics.md) | ~0.01 | sync | Discovering topic slugs for get_topic. |
| [`unsplash/related-photos`](../models/unsplash/related-photos.md) | ~0.01 | sync | More photos like a given one (id, slug or https://unsplash.com/photos/{slug} URL). |
| [`unsplash/search-photos`](../models/unsplash/search-photos.md) | ~0.0033 | sync | Search Unsplash for free stock photos by keyword. Returns image URLs in several sizes, dimensions, alt text, the… |
| [`upcitemdb/get-upc-page`](../models/upcitemdb/get-upc-page.md) | ~0.002 | sync | Reading a product's registration details, attributes table, and retailer price listings directly from upcitemdb.com… |
| [`upcitemdb/lookup-upc`](../models/upcitemdb/lookup-upc.md) | ~0.002 | sync | Resolving a UPC/EAN/GTIN barcode to product title, brand, category, specifications, and retailer offers. |
| [`upcitemdb/search-products`](../models/upcitemdb/search-products.md) | ~0.002 | sync | Finding UPC/EAN barcodes and price ranges for products matching a keyword or brand. |
| [`upspring/ads-breakdown`](../models/upspring/ads-breakdown.md) | ~0.05 | sync | Use for how a market advertises: the share of hooks, personas, offers or formats across a vertical, brand or filter. |
| [`upspring/ads-browse`](../models/upspring/ads-browse.md) | ~0.05 | sync | Use to list a brand's or a vertical's ads by filter: what an advertiser is running now (advertiser_id +… |
| [`upspring/ads-detail`](../models/upspring/ads-detail.md) | ~0.1 | sync | Use for everything about one ad: its scored creative dimensions, hook, offer, landing page URL and product data. |
| [`upspring/ads-landing-page`](../models/upspring/ads-landing-page.md) | ~0.1 | sync | Use for one landing page in full, with comparable pages from other brands. |
| [`upspring/ads-landing-pages`](../models/upspring/ads-landing-pages.md) | ~0.05 | sync | Use to find the landing pages brands return their Meta ads to, by type, market or language. |
| [`upspring/ads-search`](../models/upspring/ads-search.md) | ~0.05 | sync | Use to find Meta ads matching a free-text idea, relevance-ranked across Upspring's competitor ad corpus, optionally in… |
| [`upspring/ads-similar`](../models/upspring/ads-similar.md) | ~0.05 | sync | Use to find ads creatively like one ad, from the same brand and from its competitors. |
| [`upspring/advertisers-brief`](../models/upspring/advertisers-brief.md) | ~0.1 | sync | Use for a brand's ad strategy at a glance: size grades, Facebook and Instagram followers, Reddit sentiment, its… |
| [`upspring/advertisers-by-domain`](../models/upspring/advertisers-by-domain.md) | ~0.1 | sync | Use when all you have is a company's website: resolves it to one advertiser and returns the same brief as… |
| [`upspring/advertisers-request`](../models/upspring/advertisers-request.md) | ~0.001 | sync | Use when advertisers/brief answers not found or status unavailable for an advertiser id you know exists: asks Upspring… |
| [`upspring/advertisers-search`](../models/upspring/advertisers-search.md) | ~0.05 | sync | Use to find a brand's advertiser id by name, website or Facebook page, or to list and rank the advertisers in a… |
| [`upspring/advertisers-similar`](../models/upspring/advertisers-similar.md) | ~0.05 | sync | Use for lookalike advertisers in one country: a brand's direct competitors (match_on=competitors), or brands built… |
| [`upspring/taxonomy-vertical`](../models/upspring/taxonomy-vertical.md) | ~0.001 | sync | Use, free, before filtering ads by persona, hook or another dimension: lists the valid ids in one vertical. |
| [`upspring/taxonomy-verticals`](../models/upspring/taxonomy-verticals.md) | ~0.001 | sync | Use first, free, to learn the vertical and category ids the ads and advertiser filters accept. |
| [`upwork/freelancers`](../models/upwork/freelancers.md) | examples: 0.002084–0.04168 | sync | Search Upwork freelancer profiles by keyword, continent, and rating status. Returns profile summaries, hourly rates,… |
| [`upwork/job-detail`](../models/upwork/job-detail.md) | example: 0.001188 | sync | Get detailed information about a single public Upwork job posting using its URL or job ID. |
| [`upwork/jobs`](../models/upwork/jobs.md) | ~0.007 | sync | Search Upwork job postings by keyword, with up to 25 fresh listings per request. |
| [`us-forums-blizzard/get-post`](../models/us-forums-blizzard/get-post.md) | ~0.01 | sync | Fetch a single post found through search_posts, latest_posts or a user's activity. |
| [`us-forums-blizzard/get-topic`](../models/us-forums-blizzard/get-topic.md) | ~0.01 | sync | Read a discussion found through list_topics or search_posts; page through long threads with `page` (and a smaller… |
| [`us-forums-blizzard/get-user`](../models/us-forums-blizzard/get-user.md) | ~0.01 | sync | Who is behind a post, and what else they wrote on this forum. |
| [`us-forums-blizzard/latest-posts`](../models/us-forums-blizzard/latest-posts.md) | ~0.01 | sync | A firehose of what is being said right now on a forum (news-style monitoring); filter by category_id or topic on the… |
| [`us-forums-blizzard/list-categories`](../models/us-forums-blizzard/list-categories.md) | ~0.01 | sync | Discovery: find the category ids to pass to list_topics (for example the WoW: Forever categories on en/wow) or to read… |
| [`us-forums-blizzard/list-topics`](../models/us-forums-blizzard/list-topics.md) | ~0.01 | sync | List forum topics from Blizzard US discussion boards with excerpts, view counters, and links by filtering on site,… |
| [`us-forums-blizzard/search-posts`](../models/us-forums-blizzard/search-posts.md) | ~0.01 | sync | Search Blizzard US forums by query keywords with filters for site, category, and date range. Get matching posts,… |
| [`us-regulations/agencies`](../models/us-regulations/agencies.md) | example: 0.0045 | sync | List and search federal agencies cataloged in the Federal Register by keyword. Results include agency names,… |
| [`us-regulations/agency-stats`](../models/us-regulations/agency-stats.md) | example: 0.045 | sync | List document counts and rankings for federal agencies with optional keyword and date filters. |
| [`us-regulations/cfr-part`](../models/us-regulations/cfr-part.md) | example: 0.031667 | sync | Get ordered regulatory section text within a specified Code of Federal Regulations title and part. |
| [`us-regulations/cfr-section`](../models/us-regulations/cfr-section.md) | example: 0.002876 | sync | Get the text and heading of a specific Code of Federal Regulations section using its title number and section… |
| [`us-regulations/document-detail`](../models/us-regulations/document-detail.md) | example: 0.001667 | sync | Look up metadata, regulatory citations, and full-text links for a single Federal Register filing using its document… |
| [`us-regulations/open-comments`](../models/us-regulations/open-comments.md) | example: 0.033584 | sync | List federal regulatory documents whose public comment periods remain open, with optional filtering by agency slug or… |
| [`us-regulations/presidential-documents`](../models/us-regulations/presidential-documents.md) | example: 0.033584 | sync | List presidential executive orders, proclamations, determinations, and memoranda with optional filters for president,… |
| [`us-regulations/public-inspection`](../models/us-regulations/public-inspection.md) | example: 0.033584 | sync | List documents filed for public inspection ahead of printing in the Federal Register, with optional filters for… |
| [`us-regulations/publication-trend`](../models/us-regulations/publication-trend.md) | example: 0.045 | sync | Get counts of Federal Register documents grouped by day or month across a specified date range. Filter results by… |
| [`us-regulations/sanctions-detail`](../models/us-regulations/sanctions-detail.md) | example: 0.002396 | sync | Look up full details for a specific OFAC sanctions entry using its numeric identifier. Returns complete alias,… |
| [`us-regulations/sanctions-vessels`](../models/us-regulations/sanctions-vessels.md) | example: 0.002501 | sync | List and search OFAC-sanctioned vessels and aircraft by name, flag country, call sign, or sanctions program. |
| [`us-regulations/search`](../models/us-regulations/search.md) | example: 0.033584 | sync | Search Federal Register documents across agencies, document categories, CFR titles, keywords, and publication dates.… |
| [`usajobs/get-announcement`](../models/usajobs/get-announcement.md) | ~0.01 | sync | You have a USAJOBS control number or a https://www.usajobs.gov/job/<id> link and need the posting's salary, grade,… |
| [`usajobs/lookup-agencies`](../models/usajobs/lookup-agencies.md) | ~0.01 | sync | You need the agency or department code for search_announcements or salary_summary, for example the code for the… |
| [`usajobs/lookup-occupational-series`](../models/usajobs/lookup-occupational-series.md) | ~0.01 | sync | You need the series code for an occupation (for example 'nurse' or 'cybersecurity') before searching announcements or… |
| [`usajobs/salary-summary`](../models/usajobs/salary-summary.md) | ~0.01 | sync | You need typical federal salary for an occupation, for example the salary range of 2210 IT jobs posted in 2025,… |
| [`usajobs/search-announcements`](../models/usajobs/search-announcements.md) | ~0.01 | sync | You need federal job postings for an occupation, agency or time window, for example 2210 IT jobs at an agency,… |
| [`usaspending/agencies-agency`](../models/usaspending/agencies-agency.md) | ~0.01 | sync | Toptier agency overview for a fiscal year by CGAC/FREC code (097 Department of Defense, 075 Health and Human Services,… |
| [`usaspending/awards-award`](../models/usaspending/awards-award.md) | ~0.01 | sync | One USAspending prime award by generated_unique_award_id (CONT_AWD_…, CONT_IDV_…, ASST_NON_…, ASST_AGG_…) or numeric… |
| [`usaspending/awards-award-search`](../models/usaspending/awards-award-search.md) | ~0.01 | sync | Search US federal contract awards and other USAspending prime awards (who won a federal contract, tender or RFP, for… |
| [`usaspending/awards-idv-children`](../models/usaspending/awards-idv-children.md) | ~0.01 | sync | Awards issued under an indefinite delivery vehicle: child awards (orders), child IDVs or grandchild awards, newest… |
| [`usaspending/awards-subawards`](../models/usaspending/awards-subawards.md) | ~0.01 | sync | Subawards reported under one prime award (FSRS data), newest first: subaward number, sub-recipient name, amount,… |
| [`usaspending/awards-transactions`](../models/usaspending/awards-transactions.md) | ~0.01 | sync | Transactions (individual actions and modifications) of one award, newest action first: obligation per action (negative… |
| [`usaspending/recipients-recipient`](../models/usaspending/recipients-recipient.md) | ~0.01 | sync | Recipient profile by USAspending recipient_id (hash with -C/-P/-R level) or 12-character UEI: names, identifiers,… |
| [`usda-fooddata/get-food`](../models/usda-fooddata/get-food.md) | ~0.01 | sync | After `search_foods` or `search_foods_by_nutrient` returned an FDC id, or when the user pastes a food-details URL. |
| [`usda-fooddata/list-food-categories`](../models/usda-fooddata/list-food-categories.md) | ~0.01 | sync | To see how FoodData Central groups foods of a data type, or to resolve a category code. |
| [`usda-fooddata/list-nutrients`](../models/usda-fooddata/list-nutrients.md) | ~0.01 | sync | To find a nutrient id or unit before `search_foods_by_nutrient`, or to see which nutrients the database tracks at all. |
| [`usda-fooddata/search-foods`](../models/usda-fooddata/search-foods.md) | ~0.01 | sync | Start here to find FDC ids by name, brand, UPC or to enumerate a data type; then call `get_food` for the full record. |
| [`usda-fooddata/search-foods-by-nutrient`](../models/usda-fooddata/search-foods-by-nutrient.md) | ~0.01 | sync | To find which foods have data for a specific nutrient, or the richest sources of it; `get_food` then gives the full… |
| [`uspto/assignments`](../models/uspto/assignments.md) | ~0.01 | sync | You need who owns or has a security interest in a patent or trademark, or the reel/frame of a recorded assignment. |
| [`uspto/patent-document`](../models/uspto/patent-document.md) | ~0.01 | sync | You have a patent number, publication number or ppubs guid and need the record itself. |
| [`uspto/patent-search`](../models/uspto/patent-search.md) | ~0.01 | sync | Start here to find patents or publications by title, number, assignee, inventor or classification; pass… |
| [`uspto/trademark-search`](../models/uspto/trademark-search.md) | ~0.01 | sync | Find trademark serial numbers by mark text; for brand screening use `match: phrase` with `status` and `classes` to… |
| [`uspto/trademark-status`](../models/uspto/trademark-status.md) | ~0.01 | sync | You have a serial or registration number and need the current status and parties of the mark. |
| [`ustaxcourt/list-judges`](../models/ustaxcourt/list-judges.md) | ~0.001 | sync | Finding current US Tax Court judges, their titles, and official biography profile URLs. |
| [`ustr/get-document`](../models/ustr/get-document.md) | ~0.002 | sync | Reading the full text of a specific ustr.gov press release, trade agreement overview, or tariff action page. |
| [`ustr/list-free-trade-agreements`](../models/ustr/list-free-trade-agreements.md) | ~0.002 | sync | Listing bilateral and regional US Free Trade Agreements such as USMCA, KORUS, and CAFTA-DR. |
| [`ustr/list-press-releases`](../models/ustr/list-press-releases.md) | ~0.002 | sync | Tracking latest Office of the US Trade Representative press releases, tariff announcements, and trade policy statements. |
| [`v2ex/comments`](../models/v2ex/comments.md) | example: 0.045 | sync | Get all replies from a specific V2EX discussion topic in chronological order using a topic URL or numeric ID. |
| [`v2ex/node-posts`](../models/v2ex/node-posts.md) | example: 0.012 | sync | List the newest topics from a specific V2EX node using its short name identifier. |
| [`v2ex/post-detail`](../models/v2ex/post-detail.md) | example: 0.001188 | sync | Get detailed metadata and body text for a single V2EX topic using its URL or numeric identifier. |
| [`v2ex/profile`](../models/v2ex/profile.md) | example: 0.009 | sync | Look up public profile information for a V2EX member using their username or profile URL. |
| [`v2ex/search`](../models/v2ex/search.md) | example: 0.025022 | sync | Search V2EX forum topics by keyword across all nodes or within a specific category. Returns matching threads with text… |
| [`v2ex/trending`](../models/v2ex/trending.md) | example: 0.010791 | sync | List current hot discussions on V2EX including titles, post text, node categories, author profiles, and comment… |
| [`valyu/clinical-trials-search`](../models/valyu/clinical-trials-search.md) | ~0.1 | sync | Find clinical study registrations with their protocols, status, and outcomes in natural language. |
| [`valyu/crypto-search`](../models/valyu/crypto-search.md) | ~0.12 | sync | Find cryptocurrency price and market data in natural language. |
| [`valyu/economic-indicators-search`](../models/valyu/economic-indicators-search.md) | ~0.1 | sync | Find US Bureau of Labor Statistics series and World Bank indicators in natural language. |
| [`valyu/filings-search`](../models/valyu/filings-search.md) | ~0.17 | sync | Search the text of US SEC filings (10-K, 10-Q, 8-K and others) in natural language and read the matching passages with… |
| [`valyu/forex-search`](../models/valyu/forex-search.md) | ~0.12 | sync | Find currency-pair exchange rates and their history in natural language. |
| [`valyu/health-references-search`](../models/valyu/health-references-search.md) | ~0.06 | sync | Find FDA drug labels and WHO Global Health Observatory statistics in natural language. |
| [`valyu/insider-trades-search`](../models/valyu/insider-trades-search.md) | ~0.17 | sync | Find reported insider transactions at US-listed companies in natural language. |
| [`valyu/market-movers-search`](../models/valyu/market-movers-search.md) | ~0.17 | sync | Find commodity prices and the day's top US stock gainers, losers, and most active names in natural language. |
| [`valyu/papers-search`](../models/valyu/papers-search.md) | ~0.1 | sync | Search the text of arXiv, PubMed, medRxiv, bioRxiv, and ChemRxiv papers in natural language and read the matching… |
| [`valyu/prediction-markets-search`](../models/valyu/prediction-markets-search.md) | ~0.1 | sync | Find Polymarket and Kalshi events with their current prices in natural language. |
| [`valyu/stocks-search`](../models/valyu/stocks-search.md) | ~0.12 | sync | Find stock price data for companies on global exchanges in natural language. |
| [`vaquill/count`](../models/vaquill/count.md) | 0.01 / call | async | Count the law sections in a jurisdiction, corpus, code, title, chapter, or part. |
| [`vaquill/coverage`](../models/vaquill/coverage.md) | example: 0 | async | List which US law corpora are queryable in each jurisdiction, with live section counts. |
| [`vaquill/divisions`](../models/vaquill/divisions.md) | 0.01 / call | async | Walk a US legal code level by level: titles, chapters, parts, then sections. |
| [`vaquill/resolve`](../models/vaquill/resolve.md) | ~0.02 | async | Resolve up to 50 Bluebook citation strings to the exact US law sections they name. |
| [`vast/get-doc`](../models/vast/get-doc.md) | ~0.002 | sync | Reading a specific Vast.ai guide, CLI reference, or REST API specification page. |

Page 46 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-45.md) · [Next page](api-47.md)
