# SandBase data APIs · `gov-pl/search` to `hongguo/danmaku-stats`

Page 23 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-22.md) · [Next page](api-24.md)

[Search all data APIs](https://sandbaseai.github.io/cli/catalog/#filters=type=api) · [Compare USD per call (1881 of 7678)](https://sandbaseai.github.io/cli/catalog/#filters=type=api&sort=call) · [Check free API quota](https://sandbaseai.github.io/cli/api-quota/) · [查询免费额度](https://sandbaseai.github.io/cli/zh/api-quota/)

Snapshot prices in USD. ~ marks a reference price. [Check current pricing](https://sandbaseai.github.io/cli/#inspect) before running a request.

[Browse by platform](../platforms/README.md) · [Search offline](../guides/offline-catalog.md)

| name | price (USD) | modes | description |
|---|---|---|---|
| [`gov-pl/search`](../models/gov-pl/search.md) | ~0.002 | sync | Finding Polish government services, legal guides, or ministry announcements by keyword. |
| [`gov-uk/get-manual`](../models/gov-uk/get-manual.md) | ~0.01 | sync | To browse an HMRC internal manual or a guidance manual's contents, find the section to read with get_page, or see what… |
| [`gov-uk/get-page`](../models/gov-uk/get-page.md) | ~0.01 | sync | To read an official GOV.UK page verbatim with its dates and documents: a publication or consultation and its PDFs, a… |
| [`gov-uk/list-organisations`](../models/gov-uk/list-organisations.md) | ~0.01 | sync | To find an organisation's slug for search's organisation filter, or to see which body superseded a closed one. |
| [`gov-uk/list-product-safety-alerts`](../models/gov-uk/list-product-safety-alerts.md) | ~0.01 | sync | Find UK product safety alerts, reports, and recalls filtered by keyword, product category, risk level, alert type, and… |
| [`gov-uk/search`](../models/gov-uk/search.md) | ~0.01 | sync | Search GOV.UK documents, consultations, and guidance by keyword, department, or date range. Retrieve document titles,… |
| [`govinfo/browse-collection`](../models/govinfo/browse-collection.md) | ~0.01 | sync | Walk the U.S. |
| [`govinfo/collections`](../models/govinfo/collections.md) | ~0.01 | sync | Discover collection codes for `search`'s `collections` filter or `browse_collection`. |
| [`govinfo/document-details`](../models/govinfo/document-details.md) | ~0.01 | sync | After `search`, `uscode_section`, `uscode_section_versions` or `browse_collection` returned a `package_id` (and… |
| [`govinfo/document-text`](../models/govinfo/document-text.md) | ~0.01 | sync | Read the official text of a section, bill, law or other document after `uscode_section`, `uscode_section_versions`,… |
| [`govinfo/search`](../models/govinfo/search.md) | ~0.01 | sync | Find documents when you do not have an identifier yet. |
| [`govinfo/uscode-section`](../models/govinfo/uscode-section.md) | ~0.01 | sync | Look up metadata, document links, and granule IDs for a specific US Code citation by title and section number, with… |
| [`govinfo/uscode-section-versions`](../models/govinfo/uscode-section-versions.md) | ~0.01 | sync | Trace how a section's codified text location evolved across editions, or pick an edition year before calling… |
| [`govtribe/get-award`](../models/govtribe/get-award.md) | ~0.01 | sync | You have a govtribe.com/award/... |
| [`govtribe/get-opportunity`](../models/govtribe/get-opportunity.md) | ~0.01 | sync | You have a govtribe.com/opportunity/... |
| [`govtribe/get-vendor`](../models/govtribe/get-vendor.md) | ~0.01 | sync | You have a govtribe.com/vendors/... |
| [`govtribe/list-opportunities`](../models/govtribe/list-opportunities.md) | ~0.01 | sync | Browse current federal opportunities or recent awards in an industry (NAICS), product or service category (PSC) or… |
| [`gpai/get-announcement`](../models/gpai/get-announcement.md) | ~0.01 | sync | Reading the terms of an announced auction event. |
| [`gpai/get-asset-lot`](../models/gpai/get-asset-lot.md) | ~0.01 | sync | Reading the full terms and current state of a lot found with search_asset_lots or pasted as a zc/detail URL. |
| [`gpai/get-rule`](../models/gpai/get-rule.md) | ~0.01 | sync | Get full text and metadata for 公拍网 platform rules and help articles by rule ID or URL. Returns HTML content, plain… |
| [`gpai/list-announcements`](../models/gpai/list-announcements.md) | ~0.01 | sync | Upcoming auction events across houses; the announcement_id feeds get_announcement. |
| [`gpai/list-rules`](../models/gpai/list-rules.md) | ~0.01 | sync | Discovering which trading rules the platform posts before reading them with get_rule. |
| [`gpai/search-asset-lots`](../models/gpai/search-asset-lots.md) | ~0.01 | sync | Finding lots to bid on or to monitor; the item_id it returns feeds get_asset_lot. |
| [`gpai/search-judicial-lots`](../models/gpai/search-judicial-lots.md) | ~0.01 | sync | Court-ordered disposals (vehicles, property, equity). |
| [`graded-cards/graded-cert`](../models/graded-cards/graded-cert.md) | ~0.00338 | sync | Look up trading card details, grades, population counts, valuation estimates, and recent sales by certificate number… |
| [`graded-cards/population`](../models/graded-cards/population.md) | ~0.00338 | sync | Get graded card population counts, gem rates, and grade distributions across grading companies using a card ID. |
| [`graded-cards/population-search`](../models/graded-cards/population-search.md) | ~0.00225 | sync | Search graded trading cards across major grading services using descriptive text to find card identifiers, overall… |
| [`grants/detail`](../models/grants/detail.md) | ~0.01 | sync | Full Grants.gov opportunity record by stable numeric ID: eligibility, funding amounts, deadlines, amendments,… |
| [`grants/facets`](../models/grants/facets.md) | ~0.01 | sync | Filter vocabularies with live hit counts: statuses, agency codes (with sub-agencies), eligibility codes, funding… |
| [`grants/search`](../models/grants/search.md) | ~0.01 | sync | Search Grants.gov funding opportunities by keyword, agency, status, eligibility, funding category, assistance listing… |
| [`greenhouse/board`](../models/greenhouse/board.md) | ~0.01 | sync | To confirm a board token exists on Greenhouse and read the employer's name and blurb before listing its openings with… |
| [`greenhouse/departments`](../models/greenhouse/departments.md) | ~0.01 | sync | To discover department ids for search or to see how openings spread across departments. |
| [`greenhouse/job`](../models/greenhouse/job.md) | ~0.01 | sync | When you have a job post id from jobs or search, or a pasted job page URL, and need the description, departments or… |
| [`greenhouse/jobs`](../models/greenhouse/jobs.md) | ~0.01 | sync | Start here with a board token to enumerate every opening with id, title, location, requisition id, dates and the… |
| [`greenhouse/offices`](../models/greenhouse/offices.md) | ~0.01 | sync | To discover office ids for search or to see where an employer is hiring. |
| [`greenhouse/search`](../models/greenhouse/search.md) | ~0.01 | sync | When you need Greenhouse's own keyword search or a department/office filter, or the department of each post. |
| [`grokipedia/article`](../models/grokipedia/article.md) | example: 0.001791 | sync | Retrieve full text, table of contents, internal links, and external references for a Grokipedia page using its URL. |
| [`ground-travel/search`](../models/ground-travel/search.md) | ~0.00085 | sync | Search train and bus connections between European cities for a designated departure date. Returns scheduled operators,… |
| [`gsa/search-ceiling-rates`](../models/gsa/search-ceiling-rates.md) | ~0.002 | sync | Search GSA MAS awarded labor category hourly ceiling rates, vendor details, and contracts by keyword, education level,… |
| [`guba/post-detail`](../models/guba/post-detail.md) | example: 0.025001 | sync | Get complete text and engagement statistics for a single Eastmoney Guba forum post using its web link. |
| [`guba/stock-posts`](../models/guba/stock-posts.md) | example: 0.045 | sync | List user discussions and metrics from a specific Eastmoney Guba stock forum using a stock or index code. |
| [`guinnessworldrecords/get-record`](../models/guinnessworldrecords/get-record.md) | ~0.002 | sync | Reading the official holder, measurement, location, date, and description of a specific Guinness World Record. |
| [`guinnessworldrecords/list-categories`](../models/guinnessworldrecords/list-categories.md) | ~0.002 | sync | Discovering official Guinness World Records categories and how many records exist per category. |
| [`guinnessworldrecords/search-records`](../models/guinnessworldrecords/search-records.md) | ~0.002 | sync | Finding official world record titles, slugs, URLs, and statuses matching a topic or keyword. |
| [`gupy/company`](../models/gupy/company.md) | ~0.01 | sync | To confirm a Gupy employer subdomain exists and inspect its branding, description, total open jobs, and hiring… |
| [`gupy/company-jobs`](../models/gupy/company-jobs.md) | ~0.01 | sync | To enumerate open positions at a known Gupy employer subdomain, optionally filtered by keyword, workplace mode, city,… |
| [`gupy/job`](../models/gupy/job.md) | ~0.01 | sync | To read the complete job description, requirements, hiring stages, and deadlines for a specific Gupy posting obtained… |
| [`gupy/search-jobs`](../models/gupy/search-jobs.md) | ~0.01 | sync | To discover open jobs across Gupy Brazil by keyword, workplace mode (remote, hybrid, on-site), or Brazilian state, and… |
| [`gutenberg-gutendex/get-book`](../models/gutenberg-gutendex/get-book.md) | ~0.004 | sync | Fetch full metadata and download links for a specific Project Gutenberg book id. |
| [`gutenberg-gutendex/search-books`](../models/gutenberg-gutendex/search-books.md) | ~0.004 | sync | Discover Project Gutenberg book ids and download links by title, author, topic, or language. |
| [`hacker-news/ask-stories`](../models/hacker-news/ask-stories.md) | example: 0.00625 | sync | List the newest Ask HN submissions from Hacker News with engagement metrics and author details. |
| [`hacker-news/front-page`](../models/hacker-news/front-page.md) | example: 0.008166 | sync | List the stories currently ranked on the Hacker News front page along with their scores, submission URLs, and comment… |
| [`hacker-news/profile`](../models/hacker-news/profile.md) | ~0.0015 | sync | Get a Hacker News user's public profile by username - karma, bio, and account details as clean JSON. |
| [`hacker-news/search`](../models/hacker-news/search.md) | ~0.0015 | sync | Search Hacker News by keyword - matching stories with title, link, author, points, and comment count as clean JSON. |
| [`hacker-news/show-stories`](../models/hacker-news/show-stories.md) | example: 0.00625 | sync | List the newest Show HN posts on Hacker News with ranks, vote counts, links, and submission details using cursor-based… |
| [`hacker-news/story`](../models/hacker-news/story.md) | ~0.0015 | sync | Get a Hacker News story by id - title, link, author, points, and comment count as clean JSON. |
| [`hacker-news/story-comments`](../models/hacker-news/story-comments.md) | ~0.0015 | sync | List the comments on a Hacker News story by id - text, author, and timestamp as clean JSON. |
| [`hal-science/get-document`](../models/hal-science/get-document.md) | ~0.002 | sync | Use when you have a HAL identifier (such as hal-03950000) or a hal.science document URL and need its complete metadata. |
| [`hal-science/search-authors`](../models/hal-science/search-authors.md) | ~0.002 | sync | Use when resolving researcher names, idHAL handles, or ORCID IDs in HAL. |
| [`hal-science/search-documents`](../models/hal-science/search-documents.md) | ~0.002 | sync | Use when searching HAL (hal.science) for academic articles, preprints, conference papers, theses, or open-access… |
| [`hal-science/search-structures`](../models/hal-science/search-structures.md) | ~0.002 | sync | Use when looking up research organizations, French/international labs, acronyms, or ROR IDs in HAL. |
| [`haraj-com-sa/category-counts`](../models/haraj-com-sa/category-counts.md) | ~0.002 | sync | Comparing cities before a search, or sizing a category. |
| [`haraj-com-sa/filter-values`](../models/haraj-com-sa/filter-values.md) | ~0.001 | sync | Before a search that needs a category or city name you do not have. |
| [`haraj-com-sa/listing`](../models/haraj-com-sa/listing.md) | ~0.004 | sync | Checking one ad found with search or pasted as a haraj.com.sa link: is it still up, what does the seller ask, and what… |
| [`haraj-com-sa/search`](../models/haraj-com-sa/search.md) | ~0.004 | sync | Finding or pricing used vehicles, motorcycles, goods, property, services or business offers in Saudi Arabia. |
| [`haraj-com-sa/seller-ads`](../models/haraj-com-sa/seller-ads.md) | ~0.004 | sync | Seeing everything one advertiser offers, or checking which cities they advertise in. |
| [`hemkop-se/get-category-tree`](../models/hemkop-se/get-category-tree.md) | ~0.01 | sync | Discover category paths for list_category_products when you do not have one from a product breadcrumb. |
| [`hemkop-se/get-product`](../models/hemkop-se/get-product.md) | ~0.01 | sync | One known product from search_products, list_category_products, list_store_offers or a pasted hemkop.se/produkt/ URL. |
| [`hemkop-se/get-recipe`](../models/hemkop-se/get-recipe.md) | ~0.01 | sync | Full recipe from a search_recipes id or a hemkop.se/recept/ URL slug. |
| [`hemkop-se/get-store`](../models/hemkop-se/get-store.md) | ~0.01 | sync | Details for a store id from search_stores. |
| [`hemkop-se/list-category-products`](../models/hemkop-se/list-category-products.md) | ~0.01 | sync | Browse an assortment (all milk, all coffee) instead of searching by keyword. |
| [`hemkop-se/list-store-offers`](../models/hemkop-se/list-store-offers.md) | ~0.01 | sync | What is on offer this week at a given store. |
| [`hemkop-se/search-products`](../models/hemkop-se/search-products.md) | ~0.01 | sync | Start here for a Swedish grocery price lookup: find a product code, then get_product for full details. |
| [`hemkop-se/search-recipes`](../models/hemkop-se/search-recipes.md) | ~0.01 | sync | Find a recipe id for get_recipe. |
| [`hemkop-se/search-stores`](../models/hemkop-se/search-stores.md) | ~0.01 | sync | Get a store_id for list_store_offers or get_store. |
| [`hetzner/cloud-servers`](../models/hetzner/cloud-servers.md) | ~0.01 | sync | Compare Hetzner Cloud VM prices across locations or find the cheapest type with a given vCPU count. |
| [`hetzner/dedicated-servers`](../models/hetzner/dedicated-servers.md) | ~0.01 | sync | Compare dedicated bare-metal servers or find the product key for a model before calling dedicated_server or… |
| [`hetzner/product-price`](../models/hetzner/product-price.md) | ~0.01 | sync | Price a product key returned by dedicated_servers, or any ROBOT_/CLOUD_ id seen on hetzner.com. |
| [`hetzner/server-auction`](../models/hetzner/server-auction.md) | ~0.01 | sync | Find available servers in the Hetzner Server Auction by CPU, RAM, and datacenter to return hardware specs, pricing,… |
| [`hetzner/tax-rates`](../models/hetzner/tax-rates.md) | ~0.01 | sync | Turn a net Hetzner price into the gross price for a customer country. |
| [`hibid/auction`](../models/hibid/auction.md) | ~0.01 | sync | After `search_auctions` or `search_lots`, or when given a hibid.com/catalog/{id} URL. |
| [`hibid/auctioneers`](../models/hibid/auctioneers.md) | ~0.01 | sync | To find an auctioneer_id for `search_auctions`, or to resolve an auctioneer subdomain (its site id) to the company… |
| [`hibid/lot`](../models/hibid/lot.md) | ~0.01 | sync | After `search_lots`, or when given a hibid.com/lot/{id} URL. |
| [`hibid/lot-bids`](../models/hibid/lot-bids.md) | ~0.01 | sync | To see how a lot is being bid on. |
| [`hibid/search-auctions`](../models/hibid/search-auctions.md) | ~0.01 | sync | Search active and archived HiBid auctions by keyword, location, auctioneer, or date. Returns event dates, locations,… |
| [`hibid/search-lots`](../models/hibid/search-lots.md) | ~0.01 | sync | Start here to find lot ids (for `lot` and `lot_bids`) and auction ids, or to list one auction's catalog (auction_id,… |
| [`higgsfield/get-blog-post`](../models/higgsfield/get-blog-post.md) | ~0.01 | sync | Get Markdown text, metadata, headings, and structured FAQs from a Higgsfield blog post URL, with an optional character… |
| [`higgsfield/get-changelog`](../models/higgsfield/get-changelog.md) | ~0.01 | sync | To see what Higgsfield shipped recently, when a model became available, or whether a feature is on Higgsfield MCP. |
| [`higgsfield/get-help-article`](../models/higgsfield/get-help-article.md) | ~0.01 | sync | Pull Higgsfield help-center articles in Markdown using a target URL. Retrieve structured metadata, body text, section… |
| [`higgsfield/get-pricing`](../models/higgsfield/get-pricing.md) | ~0.01 | sync | To answer what Higgsfield costs, which plan includes a model, how many credits a Kling, Seedance, Veo or Nano Banana… |
| [`higgsfield/list-blog-posts`](../models/higgsfield/list-blog-posts.md) | ~0.01 | sync | List Higgsfield blog post metadata including titles, URLs, and dates. Filter articles by category or search terms with… |
| [`himalayas/list-jobs`](../models/himalayas/list-jobs.md) | ~0.002 | sync | Listing recent remote jobs on Himalayas with cursor pagination. |
| [`himalayas/search-jobs`](../models/himalayas/search-jobs.md) | ~0.002 | sync | Searching remote tech roles on Himalayas by skill, title, or company keyword. |
| [`hipcamp/autocomplete`](../models/hipcamp/autocomplete.md) | ~0.01 | sync | Turn a place name into coordinates for search_lands, or find a land or public campground by name. |
| [`hipcamp/land`](../models/hipcamp/land.md) | ~0.01 | sync | After search_lands or a pasted hipcamp.com/land URL. |
| [`hipcamp/land-calendar`](../models/hipcamp/land-calendar.md) | ~0.01 | sync | Calendar view of what is already booked or closed for a land or a single site. |
| [`hipcamp/land-reviews`](../models/hipcamp/land-reviews.md) | ~0.01 | sync | Read reviews for a land from search_lands or land; pass next_cursor to continue. |
| [`hipcamp/land-sites`](../models/hipcamp/land-sites.md) | ~0.01 | sync | Dated availability check and price breakdown for a land found by search_lands or land. |
| [`hipcamp/public-campground-availability`](../models/hipcamp/public-campground-availability.md) | ~0.01 | sync | After autocomplete returns a campground_public result; pass its numeric id. |
| [`hipcamp/search-lands`](../models/hipcamp/search-lands.md) | ~0.01 | sync | Start here to find lands near a place; use autocomplete first to turn a place name into coordinates. |
| [`hirebase/companies-get`](../models/hirebase/companies-get.md) | ~0.008 | sync | One company's profile from its Hirebase slug: size, industries, headquarters, funding, culture and services. |
| [`hirebase/companies-jobs`](../models/hirebase/companies-jobs.md) | ~0.4 | sync | List one company's open jobs from its Hirebase slug, optionally by category or source board. |
| [`hirebase/companies-search`](../models/hirebase/companies-search.md) | ~0.2 | sync | Find companies by name, website, LinkedIn page, description, industry, headquarters, funding or technology, and get… |
| [`hirebase/insights-company`](../models/hirebase/insights-company.md) | ~0.168 | sync | One company's hiring aggregates: salary percentiles, remote share, top roles and technologies across its jobs. |
| [`hirebase/insights-market`](../models/hirebase/insights-market.md) | ~0.168 | sync | Aggregate a job market in one call: which companies hire most, salary percentiles, remote share and top technologies… |
| [`hirebase/insights-salary-benchmark`](../models/hirebase/insights-salary-benchmark.md) | ~0.336 | sync | Benchmark a role's posted salary against comparable postings: percentiles, sample size, trend and where a proposed… |
| [`hirebase/jobs-lookup`](../models/hirebase/jobs-lookup.md) | ~0.4 | sync | Get the Hirebase records for job posting URLs you already have. |
| [`hirebase/jobs-neural-search`](../models/hirebase/jobs-neural-search.md) | ~0.08 | sync | Find jobs by meaning from a free-text description, from jobs you already have, or from a resume, optionally with hard… |
| [`hirebase/jobs-search`](../models/hirebase/jobs-search.md) | ~0.4 | sync | Use to see which companies are hiring for a role right now, a hiring signal for sales prospecting and recruiting: each… |
| [`hkexnews-hk/get-document`](../models/hkexnews-hk/get-document.md) | ~0.01 | sync | Download (part of) a document URL returned by search_announcements, list_latest, list_ipo_applications or… |
| [`hkexnews-hk/list-ipo-applications`](../models/hkexnews-hk/list-ipo-applications.md) | ~0.01 | sync | Who has applied to list on HKEX, and where their application proof or PHIP documents are. |
| [`hkexnews-hk/list-latest`](../models/hkexnews-hk/list-latest.md) | ~0.01 | sync | What was published on HKEX today or this week, without a stock filter. |
| [`hkexnews-hk/lookup-stock`](../models/hkexnews-hk/lookup-stock.md) | ~0.01 | sync | Before search_announcements when you know a stock code or company name but not the HKEXnews stock_id. |
| [`hkexnews-hk/search-announcements`](../models/hkexnews-hk/search-announcements.md) | ~0.01 | sync | Announcements, prospectuses, circulars, results or any disclosure for a specific stock or headline category within a… |
| [`hkexnews-hk/search-fulltext`](../models/hkexnews-hk/search-fulltext.md) | ~0.01 | sync | Search HKEXnews filing text using keywords or exact phrases. Get document URLs, match summaries, file sizes, and… |
| [`hm/new-arrivals`](../models/hm/new-arrivals.md) | 0.03 / call | sync | Fetch new arrivals for a category. Returns recently added products with pricing and availability. Uses the same… |
| [`hm/product-detail`](../models/hm/product-detail.md) | 0.03 / call | sync | Fetch product details including pricing, availability, color variants, and images for a given article code or product… |
| [`hm/product-details-kr`](../models/hm/product-details-kr.md) | 0.03 / call | sync | Get full product details for a Korean H&M product including all color variants, size-level online availability, images… |
| [`hm/product-listing`](../models/hm/product-listing.md) | 0.03 / call | sync | Fetch paginated product listings for a specific category path. Returns product hits with pricing, images, swatches,… |
| [`hm/products-kr`](../models/hm/products-kr.md) | 0.03 / call | sync | List Korean H&M products by category path. Returns paginated products with Korean names, KRW prices, member prices,… |
| [`hm/related-products-kr`](../models/hm/related-products-kr.md) | 0.03 / call | sync | Get styling and pairing recommendations for a Korean H&M product. |
| [`hm/sale-products`](../models/hm/sale-products.md) | 0.03 / call | sync | Fetch sale/discounted products for a category. Returns products with both regular and discounted prices, discount… |
| [`hm/search-products`](../models/hm/search-products.md) | 0.03 / call | sync | Search for products by keyword. Returns matching products with pricing, images, facets, and pagination. Uses H&M's… |
| [`hm/search-products-kr`](../models/hm/search-products-kr.md) | 0.03 / call | sync | Search Korean H&M products by keyword. |
| [`hm/similar-items`](../models/hm/similar-items.md) | 0.03 / call | sync | Fetch similar product recommendations for a given article code. Returns multiple recommendation lists (style_with,… |
| [`hm/size-guide`](../models/hm/size-guide.md) | 0.03 / call | sync | Return the H&M size guide shown on a product page: measurement tables (chest, waist, hip, inside leg, etc. |
| [`hm/store-finder`](../models/hm/store-finder.md) | 0.03 / call | sync | Fetch physical H&M store locations in the US. Optionally filter by city name using case-insensitive substring… |
| [`home-assistant/get-integration`](../models/home-assistant/get-integration.md) | ~0.001 | sync | Look up a Home Assistant integration by domain slug to retrieve metadata, IoT class, quality scale rating, and… |
| [`home-assistant/get-registry-summary`](../models/home-assistant/get-registry-summary.md) | ~0.001 | sync | When you want aggregate statistics across all Home Assistant integrations. |
| [`home-assistant/search-integrations`](../models/home-assistant/search-integrations.md) | ~0.002 | sync | Search the Home Assistant registry for integration records and count totals filtered by keyword query, integration… |
| [`home-depot/product`](../models/home-depot/product.md) | 0.015 / call | async | Get a Home Depot product by product ID: title, brand, model number, UPC, price, specifications, images, fulfillment… |
| [`home-depot/product-reviews`](../models/home-depot/product-reviews.md) | 0.015 / call | async | Get Home Depot product reviews by product ID: overall rating, ratings histogram, recommendation counts, and reviews… |
| [`home-depot/search`](../models/home-depot/search.md) | 0.015 / call | async | Search Home Depot products by keyword with price, brand, model number, rating, delivery and pickup availability,… |
| [`home-treasury/bill-rates`](../models/home-treasury/bill-rates.md) | ~0.002 | sync | Pull daily U.S. Treasury bill yields, bank discount rates, and CUSIPs for 4-week to 52-week tenors by date, month,… |
| [`home-treasury/long-term-rates`](../models/home-treasury/long-term-rates.md) | ~0.002 | sync | Long-term Treasury rates or the real long-term average on a day, a month or a year. |
| [`home-treasury/par-yield-curve`](../models/home-treasury/par-yield-curve.md) | ~0.002 | sync | Pull daily U.S. Treasury par yield curve rates for 1-month to 30-year maturities from 1990 to present. Filter curves… |
| [`home-treasury/real-yield-curve`](../models/home-treasury/real-yield-curve.md) | ~0.002 | sync | Get U.S. Treasury daily par real yield curve rates for 5 to 30-year maturities. Query TIPS yields by date, month,… |
| [`homes-co-jp/get-building`](../models/homes-co-jp/get-building.md) | ~0.01 | sync | After search_buildings, with the building_id (or the pasted /archive/b-{id}/ URL). |
| [`homes-co-jp/get-rental`](../models/homes-co-jp/get-rental.md) | ~0.01 | sync | With a room_hash from get_building's listed_rooms or a pasted https://www.homes.co.jp/chintai/room/{hash}/ URL. |
| [`homes-co-jp/get-unit`](../models/homes-co-jp/get-unit.md) | ~0.01 | sync | After get_building, with a unit_id from its units[] (or the pasted /archive/b-{id}/u-{unit}/ URL), when you need one… |
| [`homes-co-jp/search-buildings`](../models/homes-co-jp/search-buildings.md) | ~0.01 | sync | Search buildings in Japan by address or name keyword. Get building identifiers, transit access, year built, layout… |
| [`homes-com/search`](../models/homes-com/search.md) | 0.00015 / call | async | Get Homes.com listings from a search results URL with address, price, beds, baths, size and listing link. |
| [`hongguo/categories`](../models/hongguo/categories.md) | example: 0.002396 | sync | List genre categories for Hongguo short dramas, optionally filtered by production type such as live-action, animated,… |
| [`hongguo/category-series`](../models/hongguo/category-series.md) | example: 0.012 | sync | List Hongguo short drama series filtered by genre, production type, target audience, and release window. Returns… |
| [`hongguo/comment-replies`](../models/hongguo/comment-replies.md) | example: 0.012 | sync | List replies under a Hongguo series review or episode comment using its comment ID. Returns up to 20 replies per page… |
| [`hongguo/community-feed`](../models/hongguo/community-feed.md) | example: 0.045 | sync | List recommended community posts and fan-made videos from Hongguo Short Drama with optional content type filtering. |
| [`hongguo/community-video`](../models/hongguo/community-video.md) | example: 0.002396 | sync | Look up metadata and metrics for a single Hongguo fan-made video using its ID or community web link. |
| [`hongguo/community-videos`](../models/hongguo/community-videos.md) | example: 0.012 | sync | Retrieve fan-made videos from the Hongguo Short Drama community recommendation feed using optional pagination tokens. |
| [`hongguo/danmaku`](../models/hongguo/danmaku.md) | example: 0.012 | sync | List timed on-screen bullet comments for a specific episode of a Hongguo short drama series using its series ID or URL. |
| [`hongguo/danmaku-stats`](../models/hongguo/danmaku-stats.md) | example: 0.002396 | sync | Get bullet-comment counts, 30-second timeline distributions, and durations for a Hongguo short drama episode using a… |

Page 23 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-22.md) · [Next page](api-24.md)
