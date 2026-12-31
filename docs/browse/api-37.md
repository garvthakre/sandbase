# SandBase data APIs · `ptt/comments` to `reddit/app/user-trophies`

Page 37 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-36.md) · [Next page](api-38.md)

[Search all data APIs](https://sandbaseai.github.io/cli/catalog/#filters=type=api) · [Compare USD per call (1881 of 7678)](https://sandbaseai.github.io/cli/catalog/#filters=type=api&sort=call) · [Check free API quota](https://sandbaseai.github.io/cli/api-quota/) · [查询免费额度](https://sandbaseai.github.io/cli/zh/api-quota/)

Snapshot prices in USD. ~ marks a reference price. [Check current pricing](https://sandbaseai.github.io/cli/#inspect) before running a request.

[Browse by platform](../platforms/README.md) · [Search offline](../guides/offline-catalog.md)

| name | price (USD) | modes | description |
|---|---|---|---|
| [`ptt/comments`](../models/ptt/comments.md) | example: 0.001 | sync | List comments on a specific PTT post in floor order. Filter entries by sentiment category or specific author username. |
| [`ptt/hot-boards`](../models/ptt/hot-boards.md) | example: 0.0045 | sync | List PTT boards with the highest current user activity, sorted by active online count. Filter results by category or… |
| [`ptt/post-detail`](../models/ptt/post-detail.md) | example: 0.001 | sync | Get the full text, interaction scores, and complete comment thread for a specific PTT post using its URL. |
| [`ptt/search`](../models/ptt/search.md) | example: 0.019188 | sync | Search for posts within a specified PTT board using title keywords or platform operators. |
| [`pub/get-package`](../models/pub/get-package.md) | ~0.001 | sync | Inspecting a specific pub.dev package by name or package URL. |
| [`pub/get-package-versions`](../models/pub/get-package-versions.md) | ~0.001 | sync | Checking recent releases, archive hashes, or SDK compatibility across versions of a pub.dev package. |
| [`pub/search-packages`](../models/pub/search-packages.md) | ~0.002 | sync | Finding Dart or Flutter packages by keyword, topic, or sort order before fetching details with get_package. |
| [`pubchem-ncbi-nlm-nih/bioassays`](../models/pubchem-ncbi-nlm-nih/bioassays.md) | ~0.01 | sync | Which assays a compound was tested in and what they found, across all PubChem depositors including high-throughput… |
| [`pubchem-ncbi-nlm-nih/get`](../models/pubchem-ncbi-nlm-nih/get.md) | ~0.01 | sync | Read a compound's identity and computed properties once you have a CID, name or structure, or to map between CAS,… |
| [`pubchem-ncbi-nlm-nih/patents`](../models/pubchem-ncbi-nlm-nih/patents.md) | ~0.01 | sync | Which patents mention a compound, how its patenting spreads across offices, or a list of publication numbers to read… |
| [`pubchem-ncbi-nlm-nih/search`](../models/pubchem-ncbi-nlm-nih/search.md) | ~0.01 | sync | Start here to turn a drug, chemical or structure into a PubChem CID for get, similar, bioassays, targets and patents. |
| [`pubchem-ncbi-nlm-nih/similar`](../models/pubchem-ncbi-nlm-nih/similar.md) | ~0.01 | sync | Find analogues, derivatives, salts-free relatives or scaffold matches of a known compound. |
| [`pubchem-ncbi-nlm-nih/targets`](../models/pubchem-ncbi-nlm-nih/targets.md) | ~0.01 | sync | What a compound hits: its primary and off-targets across all PubChem depositors, for target profiling or selectivity. |
| [`publicpurchase/get-agency`](../models/publicpurchase/get-agency.md) | ~0.01 | sync | Resolve an agency id (or a pasted agency page URL) to the agency's identity and links. |
| [`publicpurchase/list-agencies`](../models/publicpurchase/list-agencies.md) | ~0.01 | sync | Find an agency's `agency_id` for `list_agency_open_bids` or `get_agency`, or enumerate the agencies of a state or… |
| [`publicpurchase/list-agency-open-bids`](../models/publicpurchase/list-agency-open-bids.md) | ~0.01 | sync | Get the currently open solicitations of one agency found through `list_agencies`. |
| [`publicpurchase/list-regions`](../models/publicpurchase/list-regions.md) | ~0.01 | sync | Start here when you need the exact region codes; otherwise pass a known state or province code straight to… |
| [`pubmed/article`](../models/pubmed/article.md) | ~0.01 | sync | After `search` or `resolve_ids`, to read the abstract, MeSH indexing, affiliations, funding or references of one… |
| [`pubmed/full-text`](../models/pubmed/full-text.md) | ~0.01 | sync | Read the body of an open-access paper once you have its PMCID (from `search` with `db=pmc`, `summaries`, `article`… |
| [`pubmed/related`](../models/pubmed/related.md) | ~0.01 | sync | Expand from one paper to its neighbourhood: reviews on the same topic (`similar`), later work building on it… |
| [`pubmed/resolve-ids`](../models/pubmed/resolve-ids.md) | ~0.01 | sync | Turn a DOI into a PMID before calling `article`, or a PMID into a PMCID before calling `full_text`. |
| [`pubmed/search`](../models/pubmed/search.md) | ~0.01 | sync | Start here to find PMIDs (or PMCIDs with `db=pmc`) for a topic, author or journal; then call `article` for the… |
| [`pubmed/summaries`](../models/pubmed/summaries.md) | ~0.01 | sync | Batch lookup of bibliographic metadata for known ids (from `search`, `related`, a reference list or a DOI resolved… |
| [`purchasing-alberta-ca/get-posting`](../models/purchasing-alberta-ca/get-posting.md) | ~0.01 | sync | After search_postings, or when a user pastes a https://purchasing.alberta.ca/posting/AB-YYYY-NNNNN link. |
| [`purchasing-alberta-ca/list-codes`](../models/purchasing-alberta-ca/list-codes.md) | ~0.01 | sync | Pull lookup code tables and filter values used across the Alberta Purchasing Connection platform by specifying a… |
| [`purchasing-alberta-ca/list-organizations`](../models/purchasing-alberta-ca/list-organizations.md) | ~0.01 | sync | Find the exact organization name or id to filter search_postings, or to resolve a posting's contracting_organization_id. |
| [`purchasing-alberta-ca/search-postings`](../models/purchasing-alberta-ca/search-postings.md) | ~0.01 | sync | Discover tenders, notices and awards; take `reference_number` into `get_posting`. |
| [`purchasing-alberta-ca/search-unspsc-codes`](../models/purchasing-alberta-ca/search-unspsc-codes.md) | ~0.01 | sync | Find UNSPSC codes for a product or service area before filtering search_postings, or expand a code seen in a posting. |
| [`pypi/changelog`](../models/pypi/changelog.md) | ~0.01 | sync | Incrementally track everything that changes on PyPI: poll with the last seen serial. |
| [`pypi/files`](../models/pypi/files.md) | ~0.01 | sync | Enumerate all files across all versions of a package (for mirroring, hash pinning or compatibility scans), or get the… |
| [`pypi/project`](../models/pypi/project.md) | ~0.01 | sync | Look up a Python package by name or pasted pypi.org URL: what it is, who posts it, which Python versions and… |
| [`pypi/provenance`](../models/pypi/provenance.md) | ~0.01 | sync | Verify where a specific wheel or sdist was built and published from (GitHub/GitLab Trusted Publishing) before trusting… |
| [`pypi/recent-releases`](../models/pypi/recent-releases.md) | ~0.01 | sync | Watch for new versions of a package, or discover what was just released or created on PyPI. |
| [`pypi/release`](../models/pypi/release.md) | ~0.01 | sync | Check a specific version: dependency pins, Python compatibility, wheels/sdist available with hashes, whether it was… |
| [`pypi/stats`](../models/pypi/stats.md) | ~0.01 | sync | Size PyPI as a whole or see which projects dominate its storage. |
| [`pypi/user-projects`](../models/pypi/user-projects.md) | ~0.01 | sync | Find every package published or maintained by a given PyPI username (from a project's ownership or maintainer links). |
| [`qasa/areas`](../models/qasa/areas.md) | ~0.01 | sync | Resolve a Swedish city into the source search area. |
| [`qasa/rental-listing`](../models/qasa/rental-listing.md) | ~0.01 | sync | Read a Swedish rental listing by ID, including rent and service fee, source UTC dates, description, amenities and… |
| [`qasa/rental-search`](../models/qasa/rental-search.md) | ~0.01 | sync | Search Swedish rental listings by city, SEK monthly cost, rooms, furnishing, pets and contract type; paginated results. |
| [`querit/search`](../models/querit/search.md) | ~0.0048 | sync | Search the web with Querit and get ranked results with title, URL, snippet and optional page content chunks for AI… |
| [`quince/product`](../models/quince/product.md) | ~0.01 | sync | Check a Quince item's price, size or colour availability, materials or return policy, for a handle from `search` or a… |
| [`quince/search`](../models/quince/search.md) | ~0.01 | sync | Find Quince items by keyword (`cashmere sweater`, `gold hoop earrings`, `down jacket`) and pick a `handle` for… |
| [`quintoandar-com-br/get-listing`](../models/quintoandar-com-br/get-listing.md) | ~0.002 | sync | Inspecting complete pricing, floor/room counts, amenities, address coordinates, and photos for a specific QuintoAndar… |
| [`quintoandar-com-br/get-market-insights`](../models/quintoandar-com-br/get-market-insights.md) | ~0.002 | sync | Analyzing real estate price benchmarks, price distributions, and neighborhood comparisons in Brazilian cities. |
| [`quintoandar-com-br/list-cities`](../models/quintoandar-com-br/list-cities.md) | ~0.001 | sync | Discovering valid QuintoAndar city slugs before searching rental/sale listings or pulling market insights. |
| [`quintoandar-com-br/search-listings`](../models/quintoandar-com-br/search-listings.md) | ~0.002 | sync | Finding apartments, houses, condos, or studios for rent or sale in Brazilian cities and neighborhoods. |
| [`quiverquant/congress-trades`](../models/quiverquant/congress-trades.md) | ~0.01 | sync | Start here for 'what did Congress buy or sell recently'. |
| [`quiverquant/insider-trades-recent`](../models/quiverquant/insider-trades-recent.md) | ~0.01 | sync | Market-wide 'what did insiders buy or sell today'. |
| [`quiverquant/institution-leaderboard`](../models/quiverquant/institution-leaderboard.md) | ~0.01 | sync | Find a fund's exact 13F filer name and ranking, or list top-performing institutions. |
| [`quiverquant/politician-search`](../models/quiverquant/politician-search.md) | ~0.01 | sync | Resolve a name like 'Pelosi' to a bioguide_id before calling politician_trades. |
| [`quiverquant/politician-trades`](../models/quiverquant/politician-trades.md) | ~0.01 | sync | Everything one member traded; key is the bioguide_id from politician_search or congress_trades. |
| [`quiverquant/stock-analyst-targets`](../models/quiverquant/stock-analyst-targets.md) | ~0.01 | sync | Street expectations for a stock. |
| [`quiverquant/stock-exec-compensation`](../models/quiverquant/stock-exec-compensation.md) | ~0.01 | sync | How much a company's executives were paid. |
| [`quiverquant/stock-financials`](../models/quiverquant/stock-financials.md) | ~0.01 | sync | Fundamentals for a company; pass `statement` to get one statement only. |
| [`quiverquant/stock-insider-trades`](../models/quiverquant/stock-insider-trades.md) | ~0.01 | sync | Who inside a company bought or sold its stock. |
| [`quiverquant/stock-institutional-holders`](../models/quiverquant/stock-institutional-holders.md) | ~0.01 | sync | Who owns a stock institutionally; fund names key into institution_leaderboard and the site's institution pages. |
| [`quiverquant/stock-price-history`](../models/quiverquant/stock-price-history.md) | ~0.01 | sync | Price series for charts or return calculations. |
| [`quiverquant/stock-quote`](../models/quiverquant/stock-quote.md) | ~0.01 | sync | A quick quote; for history use stock_price_history. |
| [`quora/answers`](../models/quora/answers.md) | examples: 0.002084–0.02084 | sync | Search Quora answers matching specific keywords. Returns answer text, author profiles, question links, and engagement… |
| [`quora/posts`](../models/quora/posts.md) | examples: 0.002084–0.02084 | sync | Search Quora posts by keyword and retrieve matching posts with engagement metrics, author metadata, and content… |
| [`quora/profiles`](../models/quora/profiles.md) | examples: 0.002084–0.02084 | sync | Search Quora user profiles by keyword to retrieve account details, credentials, and follower counts. |
| [`quora/questions`](../models/quora/questions.md) | examples: 0.002084–0.02084 | sync | Search for Quora questions matching specific keywords and retrieve engagement metrics like answer counts and follower… |
| [`quora/search`](../models/quora/search.md) | examples: 0.002084–0.02084 | sync | Search Quora for questions, answers, posts, profiles, and spaces matching a target keyword. Retrieve engagement… |
| [`quora/topics`](../models/quora/topics.md) | examples: 0.002084–0.02084 | sync | Search for Quora topics by keyword to retrieve topic names, identifiers, URLs, and follower counts. |
| [`qwen/get-research-article`](../models/qwen/get-research-article.md) | ~0.002 | sync | Reading the full technical details, benchmarks, and usage notes of a Qwen research post returned by list_research. |
| [`qwen/list-latest-releases`](../models/qwen/list-latest-releases.md) | ~0.002 | sync | Monitoring the most recent Qwen model launches and research announcements. |
| [`qwen/list-models`](../models/qwen/list-models.md) | ~0.002 | sync | Checking the currently available Qwen flagship and multimodal models on Qwen Chat. |
| [`qwen/list-research`](../models/qwen/list-research.md) | ~0.002 | sync | Searching Qwen's published research catalog by keyword or tag (Research, Open-Source, Release) and retrieving article… |
| [`railway/get-blog-post`](../models/railway/get-blog-post.md) | ~0.01 | sync | To read a Railway blog post in full, such as an incident report, an engineering deep dive or a launch announcement. |
| [`railway/get-changelog-entry`](../models/railway/get-changelog-entry.md) | ~0.01 | sync | To read the details of a Railway changelog entry: the features announced that week and the fixes and improvements list. |
| [`railway/get-doc-page`](../models/railway/get-doc-page.md) | ~0.01 | sync | To read primary Railway documentation: deployments, builds, variables, volumes, databases, networking, domains, the… |
| [`railway/get-incident`](../models/railway/get-incident.md) | ~0.01 | sync | Pull Railway incident timelines, component impact levels, and chronological status changes using an incident code slug… |
| [`railway/get-pricing`](../models/railway/get-pricing.md) | ~0.01 | sync | To answer what Railway costs: plan fees (Free, Hobby, Pro, Enterprise), what is included, per-GB and per-vCPU rates,… |
| [`railway/get-site-page`](../models/railway/get-site-page.md) | ~0.01 | sync | To read a railway.com company, product or legal page such as the careers page (values, perks, how to apply) or the… |
| [`railway/get-status`](../models/railway/get-status.md) | ~0.01 | sync | To check whether Railway (API, dashboard, builds, deployments, networking, databases, a specific region) is… |
| [`railway/get-template`](../models/railway/get-template.md) | ~0.01 | sync | To see what a Railway template deploys and what it needs before deploying it, or to get the exact `railway deploy… |
| [`railway/list-blog-posts`](../models/railway/list-blog-posts.md) | ~0.01 | sync | To find Railway engineering reports, incident reports, product announcements and deployment guides. |
| [`railway/list-category-templates`](../models/railway/list-category-templates.md) | ~0.01 | sync | To browse or watch a template category such as AI or storage; read one template with get_template. |
| [`railway/list-changelog`](../models/railway/list-changelog.md) | ~0.01 | sync | To find when a Railway feature shipped or what changed in a given week. |
| [`railway/list-docs`](../models/railway/list-docs.md) | ~0.01 | sync | To find which Railway docs page covers a topic (cron jobs, volumes, private networking, config as code, the CLI, the… |
| [`railway/list-incidents`](../models/railway/list-incidents.md) | ~0.01 | sync | List recent Railway status page incidents ordered newest first. Filter records by resolution state, title search… |
| [`railway/search-templates`](../models/railway/search-templates.md) | ~0.01 | sync | To find a template that deploys a given piece of software on Railway (Postgres, n8n, Redis, Ghost, Strapi). |
| [`rakuten-jp/search`](../models/rakuten-jp/search.md) | ~0.004 | sync | Search Rakuten Ichiba, Japan's largest online mall, by keyword or JAN code: products with tax-included yen price and… |
| [`ravenol-shop-de/find-vehicle-types`](../models/ravenol-shop-de/find-vehicle-types.md) | ~0.01 | sync | Search vehicle entries by text query and category to get matching brands, models, production year ranges, and unique… |
| [`ravenol-shop-de/get-product`](../models/ravenol-shop-de/get-product.md) | ~0.01 | sync | Get specifications, datasheets, pack sizes, and availability for lubricants from ravenol-shop.de using an article ID,… |
| [`ravenol-shop-de/get-vehicle-oil-recommendations`](../models/ravenol-shop-de/get-vehicle-oil-recommendations.md) | ~0.01 | sync | After find_vehicle_types: which RAVENOL oils and fluids the shop recommends for a specific engine type, with fill… |
| [`ravenol-shop-de/list-category`](../models/ravenol-shop-de/list-category.md) | ~0.01 | sync | List products, packaging options, and breadcrumb structures from ravenol-shop.de category pages using a category URL… |
| [`ravenol-shop-de/related-products`](../models/ravenol-shop-de/related-products.md) | ~0.01 | sync | Alternatives or companions for a product you already have the detail URL of (same category or often-bought-together… |
| [`ravenol-shop-de/search-products`](../models/ravenol-shop-de/search-products.md) | ~0.01 | sync | Start here to find a RAVENOL product by name, oil type, viscosity (`5W-30`) or specification and get its detail URL /… |
| [`ravenol-shop-de/suggest-terms`](../models/ravenol-shop-de/suggest-terms.md) | ~0.01 | sync | Turn a partial or uncertain product name into the terms the shop's own search suggests, then call search_products. |
| [`rba-gov-au/get-page`](../models/rba-gov-au/get-page.md) | ~0.002 | sync | Reading the full text of a specific RBA media release, monetary policy decision, or speech. |
| [`rba-gov-au/get-statistical-table`](../models/rba-gov-au/get-statistical-table.md) | ~0.002 | sync | Reading structured RBA macroeconomic time-series data such as the Australian cash rate target, money market yields, or… |
| [`rba-gov-au/list-feed`](../models/rba-gov-au/list-feed.md) | ~0.002 | sync | Monitoring latest RBA media releases, monetary policy statements, speeches, or statistical updates. |
| [`rbi-org-in/get-current-rates`](../models/rbi-org-in/get-current-rates.md) | ~0.001 | sync | Checking current RBI monetary policy rates, CRR/SLR ratios, or official INR reference exchange rates. |
| [`rbi-org-in/get-document`](../models/rbi-org-in/get-document.md) | ~0.001 | sync | Reading the full text of a specific RBI circular, notification, or press release returned by list_feed. |
| [`rbi-org-in/list-feed`](../models/rbi-org-in/list-feed.md) | ~0.002 | sync | Listing latest RBI notifications, master directions, press releases, speeches, or tenders with optional keyword… |
| [`rcc-acis/station-daily-history`](../models/rcc-acis/station-daily-history.md) | ~0.01 | sync | Actual gauge readings near a field rather than the gridded estimate; a rain total from the nearest CoCoRaHS or airport… |
| [`rdap-verisign/check-registration-status`](../models/rdap-verisign/check-registration-status.md) | ~0.01 | sync | Screening several candidate .com/.net names for availability. |
| [`rdap-verisign/domain-lookup`](../models/rdap-verisign/domain-lookup.md) | ~0.01 | sync | Start here for any question about one specific .com/.net/.cc/.name domain. |
| [`rdap-verisign/nameserver-lookup`](../models/rdap-verisign/nameserver-lookup.md) | ~0.01 | sync | Resolve the nameservers[] returned by domain_lookup to their registry glue addresses. |
| [`rdap-verisign/registrar-lookup`](../models/rdap-verisign/registrar-lookup.md) | ~0.01 | sync | Follow registrar.iana_id from domain_lookup to the registrar's published contact details. |
| [`realtor-ca/get-listing`](../models/realtor-ca/get-listing.md) | ~0.01 | sync | After search_listings (or from a pasted REALTOR.ca listing URL) to read the full description, the Property Summary /… |
| [`realtor-ca/resolve-location`](../models/realtor-ca/resolve-location.md) | ~0.01 | sync | Before search_listings when you need the GeoId or the viewport of a city, neighbourhood or region, or to disambiguate… |
| [`realtor-ca/search-listings`](../models/realtor-ca/search-listings.md) | ~0.01 | sync | Discovery of Canadian for-sale or rental listings by city, neighbourhood, map area or MLS number. |
| [`realtor/listing-search`](../models/realtor/listing-search.md) | ~0.042 | sync | Search real estate listings on Realtor.com by location with optional filters for price, beds, baths, and property… |
| [`realtor/property`](../models/realtor/property.md) | 0.00015 / call | async | Get a Realtor.com property by listing URL with price, history, beds, baths, size, lot, year built, schools, agent and… |
| [`realtor/search`](../models/realtor/search.md) | 0.00015 / call | async | Get Realtor.com listings from a search results URL with address, price, beds, baths, size, status and listing link. |
| [`recherche-entreprises/get-company`](../models/recherche-entreprises/get-company.md) | ~0.01 | sync | Due diligence or M&A screening on one French company: SIREN, headcount band, revenue and executives in one call. |
| [`recherche-entreprises/search-companies`](../models/recherche-entreprises/search-companies.md) | ~0.01 | sync | Search French legal units across Sirene and RNE by name, NAF code, or location. Get corporate profiles with… |
| [`recherche-entreprises/search-near-point`](../models/recherche-entreprises/search-near-point.md) | ~0.01 | sync | Find French companies and establishments within a radius of latitude and longitude coordinates. Filter results by NAF… |
| [`reclame-aqui/company`](../models/reclame-aqui/company.md) | ~0.01 | sync | Look up a company's reputation and identity when you know its shortname (from search_companies or a pasted profile URL). |
| [`reclame-aqui/company-complaints`](../models/reclame-aqui/company-complaints.md) | ~0.01 | sync | List or paginate a company's complaints. |
| [`reclame-aqui/complaint`](../models/reclame-aqui/complaint.md) | ~0.01 | sync | Read one complaint's text, the company reply and the consumer's evaluation. |
| [`reclame-aqui/search-companies`](../models/reclame-aqui/search-companies.md) | ~0.01 | sync | Start here to resolve a company's shortname and numeric id from a name or CNPJ before calling company,… |
| [`reclame-aqui/search-complaints`](../models/reclame-aqui/search-complaints.md) | ~0.01 | sync | Find complaints about a topic ('reembolso', a product name) across Reclame Aqui or within one company. |
| [`reclame-aqui/segment-ranking`](../models/reclame-aqui/segment-ranking.md) | ~0.01 | sync | Pull company rankings across industry segments. Retrieve reputation tiers, satisfaction scores, and resolution metrics… |
| [`reclame-aqui/segments`](../models/reclame-aqui/segments.md) | ~0.01 | sync | Discover the main_segment/sub_segment pair for segment_ranking or browse Reclame Aqui's category taxonomy. |
| [`reclameaqui/search`](../models/reclameaqui/search.md) | 0.01 / call | sync | Search ReclameAQUI for Brazilian company profiles and customer complaints using keywords, company names, or… |
| [`recreation/campground`](../models/recreation/campground.md) | ~0.01 | sync | Details, rules and prices for a campground_id from `search`. |
| [`recreation/campground-availability`](../models/recreation/campground-availability.md) | ~0.01 | sync | Which nights and which sites are open at a campground in a given month; distinguish reserved from closed and… |
| [`recreation/campsite`](../models/recreation/campsite.md) | ~0.01 | sync | Full detail and open nights for one campsite_id from `campsites` or `campground_availability`. |
| [`recreation/campsites`](../models/recreation/campsites.md) | ~0.01 | sync | List the sites of a campground_id, optionally filtered to a stay; then `campsite` for one site's full detail. |
| [`recreation/permit-availability`](../models/recreation/permit-availability.md) | ~0.01 | sync | Remaining permit quota per entry point/zone and date for a permit_id from `search` (entity_type permit). |
| [`recreation/reviews`](../models/recreation/reviews.md) | ~0.01 | sync | Read what visitors said about a campground_id or campsite_id. |
| [`recreation/search`](../models/recreation/search.md) | ~0.01 | sync | Start here to find a campground_id / permit_id / rec area id by name or place; then call `campground`, `campsites`,… |
| [`recreation/suggest`](../models/recreation/suggest.md) | ~0.01 | sync | Resolve a partial or ambiguous name to an entity id or to coordinates before `search`. |
| [`reddit/app/check-subreddit-muted`](../models/reddit/app/check-subreddit-muted.md) | 0.001 / call | sync | Checks whether a specified Reddit subreddit is muted by the current account using its ID. Supports an optional flag to… |
| [`reddit/app/comment-replies`](../models/reddit/app/comment-replies.md) | 0.001 / call | sync | Returns replies and nested sub-comments under a Reddit post comment using a continuation cursor. Supports custom… |
| [`reddit/app/community-highlights`](../models/reddit/app/community-highlights.md) | 0.001 / call | sync | Returns featured highlight content for a designated Reddit community, such as popular posts and announcements, by… |
| [`reddit/app/dynamic-search`](../models/reddit/app/dynamic-search.md) | 0.001 / call (free quota) | sync | Search Reddit posts, communities, comments, media and users with the Reddit app search. Sort by relevance, hot, top,… |
| [`reddit/app/games-feed`](../models/reddit/app/games-feed.md) | 0.001 / call | sync | Returns recommended gaming posts from Reddit app feeds. Supports filtering by sorting method and time range, with… |
| [`reddit/app/home-feed`](../models/reddit/app/home-feed.md) | 0.001 / call | sync | Returns Reddit mobile app home feed content including post metadata, author details, scores, and media links. Supports… |
| [`reddit/app/news-feed`](../models/reddit/app/news-feed.md) | 0.001 / call | sync | Returns news-related recommended content from the Reddit app, including current affairs discussions, with optional… |
| [`reddit/app/popular-feed`](../models/reddit/app/popular-feed.md) | 0.001 / call | sync | Returns trending and popular posts across Reddit with engagement metrics, subreddit details, and media metadata.… |
| [`reddit/app/post-comments`](../models/reddit/app/post-comments.md) | 0.001 / call (free quota) | sync | Returns comment trees for a specific Reddit post by its ID. Supports comment sorting by hot, new, top, best, or… |
| [`reddit/app/post-details`](../models/reddit/app/post-details.md) | 0.001 / call | sync | Returns detailed metadata for a Reddit post by ID, including engagement metrics, author info, and subreddit data.… |
| [`reddit/app/post-details-batch`](../models/reddit/app/post-details-batch.md) | 0.005 / call | sync | Returns detailed post data for up to five Reddit posts specified by ID. Supports optional comment context and… |
| [`reddit/app/post-details-batch-large`](../models/reddit/app/post-details-batch-large.md) | 0.025 / call | sync | Returns details for up to 30 Reddit posts in a single request using comma-separated post IDs. Supports optional… |
| [`reddit/app/search-typeahead`](../models/reddit/app/search-typeahead.md) | 0.001 / call | sync | Returns autocomplete suggestions for the Reddit search box based on typed input. Includes options to toggle adult… |
| [`reddit/app/subreddit-feed`](../models/reddit/app/subreddit-feed.md) | 0.001 / call | sync | Returns the post stream for a specified subreddit. Supports sorting methods, cursor pagination, and filters to exclude… |
| [`reddit/app/subreddit-info`](../models/reddit/app/subreddit-info.md) | 0.001 / call | sync | Returns detailed metadata for a Reddit subreddit, such as rules, descriptions, and app installations. Look up data by… |
| [`reddit/app/subreddit-post-channels`](../models/reddit/app/subreddit-post-channels.md) | 0.001 / call | sync | Returns post channel and flair details for a target subreddit. Supports custom sort methods and time range filters. |
| [`reddit/app/subreddit-settings`](../models/reddit/app/subreddit-settings.md) | 0.001 / call | sync | Returns settings and configuration details for a specified Reddit subreddit, including posting rules, flair settings,… |
| [`reddit/app/subreddit-style`](../models/reddit/app/subreddit-style.md) | 0.001 / call | sync | Returns rules, styling details, and moderator information for a designated Reddit subreddit. Accepts the subreddit… |
| [`reddit/app/trending-searches`](../models/reddit/app/trending-searches.md) | 0.001 / call | sync | Returns currently trending search queries and topics from the Reddit mobile application, with an option to clean and… |
| [`reddit/app/user-active-subreddits`](../models/reddit/app/user-active-subreddits.md) | 0.001 / call | sync | Returns a list of Reddit communities where a specified user participates most actively. Supports optional response… |
| [`reddit/app/user-comments`](../models/reddit/app/user-comments.md) | 0.001 / call | sync | Returns a list of comments submitted by a specified Reddit user. Supports multiple sorting options, customizable page… |
| [`reddit/app/user-posts`](../models/reddit/app/user-posts.md) | 0.001 / call | sync | Returns a list of posts submitted by a specified Reddit user. Results can be sorted by new, top, hot, or controversial… |
| [`reddit/app/user-profile`](../models/reddit/app/user-profile.md) | 0.001 / call | sync | Returns detailed profile information for a specified Reddit app user by username. Supports an optional flag to clean… |
| [`reddit/app/user-trophies`](../models/reddit/app/user-trophies.md) | 0.001 / call | sync | Returns a list of public trophies and achievements for a specified Reddit account. Users can supply a username and… |

Page 37 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-36.md) · [Next page](api-38.md)
