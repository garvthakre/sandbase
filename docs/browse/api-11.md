# SandBase data APIs · `crypto-market/whale-transfers` to `dataforseo/v3/ai_optimization/chat_gpt/llm_responses/live`

Page 11 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-10.md) · [Next page](api-12.md)

[Search all data APIs](https://sandbaseai.github.io/cli/catalog/#filters=type=api) · [Compare USD per call (1882 of 7680)](https://sandbaseai.github.io/cli/catalog/#filters=type=api&sort=call) · [Check free API quota](https://sandbaseai.github.io/cli/api-quota/) · [查询免费额度](https://sandbaseai.github.io/cli/zh/api-quota/)

Snapshot prices in USD. ~ marks a reference price. [Check current pricing](https://sandbaseai.github.io/cli/#inspect) before running a request.

[Browse by platform](../platforms/README.md) · [Search offline](../guides/offline-catalog.md)

| name | price (USD) | modes | description |
|---|---|---|---|
| [`crypto-market/whale-transfers`](../models/crypto-market/whale-transfers.md) | example: 0.045 | sync | List recent high-value cryptocurrency transactions across blockchains without requiring request parameters. |
| [`crypto-news/feed`](../models/crypto-news/feed.md) | examples: 0.007209–0.021627 | sync | List cryptocurrency news articles filtered by specific crypto projects or media outlets. |
| [`crypto-news/search`](../models/crypto-news/search.md) | examples: 0.007209–0.036045 | sync | Search cryptocurrency news articles by keyword, ordered from newest to oldest. Returns headlines, summaries, URLs,… |
| [`cslb-ca/find-contractors-by-location`](../models/cslb-ca/find-contractors-by-location.md) | ~0.01 | sync | You need licensed contractors of a given classification (B, C-10, C-53 ...) near a California ZIP code or in a city. |
| [`cslb-ca/get-license`](../models/cslb-ca/get-license.md) | ~0.01 | sync | You have a CSLB license number (from search_contractors_by_name, find_contractors_by_location, list_license_personnel… |
| [`cslb-ca/search-contractors-by-name`](../models/cslb-ca/search-contractors-by-name.md) | ~0.01 | sync | You know (the start of) a California contractor's business name and need the license number(s) to look up. |
| [`curated-design/get-site`](../models/curated-design/get-site.md) | ~0.01 | sync | After list_sites, list_shelf_sites or search_sites returned an id, or when the user pastes a curated.design/sites/s/… |
| [`curated-design/list-filters`](../models/curated-design/list-filters.md) | ~0.01 | sync | To pick a `category` for list_sites or a `slug` for list_shelf_sites, or to show what the gallery can be filtered by. |
| [`curated-design/list-shelf-sites`](../models/curated-design/list-shelf-sites.md) | ~0.01 | sync | The public route for the issue's 'filter by style' (dark, minimal, ...) or by tag (saas, ecommerce, ...). |
| [`curated-design/list-sites`](../models/curated-design/list-sites.md) | ~0.01 | sync | The default listing. |
| [`curated-design/search-sites`](../models/curated-design/search-sites.md) | ~0.01 | sync | Finding a specific featured site by name or topic. |
| [`cv-library-co-uk/browse-category`](../models/cv-library-co-uk/browse-category.md) | ~0.004 | sync | Listing UK jobs from a canonical CV-Library role or sector landing page. |
| [`cv-library-co-uk/get-job`](../models/cv-library-co-uk/get-job.md) | ~0.001 | sync | Reading the full description, employer, location, and salary of a specific CV-Library job posting. |
| [`cve/cna-lookup`](../models/cve/cna-lookup.md) | ~0.01 | sync | You need who issues CVEs for a vendor or project, where to report a vulnerability, or what a record's… |
| [`cve/cve-record`](../models/cve/cve-record.md) | ~0.01 | sync | You have a CVE id or a www.cve.org/CVERecord?id= URL and need the authoritative CNA record, affected versions, or… |
| [`cve/recent-changes`](../models/cve/recent-changes.md) | ~0.01 | sync | You need the CVEs published or changed recently (today, the last 24 hours, October 19 to 23), not one known id. |
| [`dafont/browse-fonts`](../models/dafont/browse-fonts.md) | ~0.002 | sync | Listing the most popular fonts, recently added fonts, or fonts in a specific DaFont theme category. |
| [`dafont/get-font`](../models/dafont/get-font.md) | ~0.002 | sync | Pull font metadata, licensing terms, download URLs, archive contents, and download statistics from DaFont by passing a… |
| [`dafont/list-categories`](../models/dafont/list-categories.md) | ~0.002 | sync | Discovering valid category_id values for browse_fonts. |
| [`dafont/search-fonts`](../models/dafont/search-fonts.md) | ~0.002 | sync | Finding downloadable fonts, authors, licenses, download counts, and categories matching a query. |
| [`dailymotion/channel`](../models/dailymotion/channel.md) | example: 0.002084 | sync | Get profile information, audience metrics, and recent video uploads for any Dailymotion channel using its page URL. |
| [`dailymotion/channel-videos`](../models/dailymotion/channel-videos.md) | examples: 0.002084–0.01042 | sync | List video uploads and metadata from a specified Dailymotion channel URL. |
| [`dailymotion/comments`](../models/dailymotion/comments.md) | examples: 0.002084–0.01042 | sync | List user comments from a Dailymotion video using its public URL. Returns comment text records alongside pagination… |
| [`dailymotion/playlist`](../models/dailymotion/playlist.md) | example: 0.002084 | sync | Retrieve metadata and video entries from a public Dailymotion playlist using its page URL. |
| [`dailymotion/related-videos`](../models/dailymotion/related-videos.md) | example: 0.004896 | sync | Get suggested videos associated with a specific Dailymotion video link or video ID. |
| [`dailymotion/search`](../models/dailymotion/search.md) | examples: 0.002084–0.02084 | sync | Search Dailymotion videos by keyword with optional filters for upload window and sorting criteria. |
| [`dailymotion/trending`](../models/dailymotion/trending.md) | example: 0.00575 | sync | List trending videos on Dailymotion filtered by country, language, or content category. |
| [`dailymotion/user-playlists`](../models/dailymotion/user-playlists.md) | example: 0.00575 | sync | List public playlists for a designated Dailymotion user using their profile URL, username, or channel ID. |
| [`dailymotion/video`](../models/dailymotion/video.md) | example: 0.002084 | sync | Get metadata, engagement metrics, and channel information for a Dailymotion video using its page URL. |
| [`data-bis/dataflows-list`](../models/data-bis/dataflows-list.md) | ~0.01 | sync | Start here to discover dataflow ids and bulk file URLs; every other function takes a dataflow id from this list. |
| [`data-bis/records-get`](../models/data-bis/records-get.md) | ~0.01 | sync | Look up one series such as Q.US.R.628 in WS_SPP, or one observation by its record id bis:<dataflow>:<series… |
| [`data-bis/records-list`](../models/data-bis/records-list.md) | ~0.01 | sync | Full collection of a dataflow (WS_SPP, WS_DPP, WS_CPP, ...). |
| [`data-bis/search`](../models/data-bis/search.md) | ~0.01 | sync | Find series keys by words ('commercial property prices Switzerland') or browse a topic's series (query '*' with topic… |
| [`data-bis/source-status`](../models/data-bis/source-status.md) | ~0.01 | sync | Before a records_list crawl, or to answer 'has WS_CPP changed since my last pull?': compare content_sha256 with the… |
| [`data-boston/building-permits-contractor-activity`](../models/data-boston/building-permits-contractor-activity.md) | ~0.01 | sync | Use to find the most active contractors in Boston, a ZIP or a trade (solar, roof, erect) for a period, or to size one… |
| [`data-boston/building-permits-get-permit`](../models/data-boston/building-permits-get-permit.md) | ~0.01 | sync | After search_permits, or when you have a Boston permit number (also the parent permit number of a zoning appeal), to… |
| [`data-boston/building-permits-search-permits`](../models/data-boston/building-permits-search-permits.md) | ~0.01 | sync | Use for permits at a Boston address or parcel, a contractor's permits, or new permits since a date: pass issued_since… |
| [`data-boston/code-violations-search-violations`](../models/data-boston/code-violations-search-violations.md) | ~0.01 | sync | Use to check a Boston property's code-enforcement history (address, or property_id from a permit) or to watch new open… |
| [`data-boston/zoning-appeals-search-zoning-appeals`](../models/data-boston/zoning-appeals-search-zoning-appeals.md) | ~0.01 | sync | Use for land-use decisions in Boston: upcoming hearings (hearing_since today, sort hearing_asc), decisions since a day… |
| [`data-brla/building-permits-contractor-activity`](../models/data-brla/building-permits-contractor-activity.md) | ~0.01 | sync | Who builds the most in Baton Rouge (overall, in a ZIP or for a permit type such as new building or re-roof), how… |
| [`data-brla/building-permits-get-permit`](../models/data-brla/building-permits-get-permit.md) | ~0.01 | sync | After search_permits, or when you have an East Baton Rouge permit number, to see every site and published column of… |
| [`data-brla/building-permits-search-permits`](../models/data-brla/building-permits-search-permits.md) | ~0.01 | sync | Use for permits at an address or in a ZIP, subdivision or community, work by a contractor, or new activity: to poll… |
| [`data-brla/code-enforcement-search-code-cases`](../models/data-brla/code-enforcement-search-code-cases.md) | ~0.01 | sync | Blight and condemnation history of a Baton Rouge address or ZIP, open condemnations awaiting demolition, demolition… |
| [`data-cincinnati-oh/contractor-activity`](../models/data-cincinnati-oh/contractor-activity.md) | ~0.01 | sync | Who is most active in Cincinnati for a permit type, ZIP or period; contractor market share; finding a contractor's… |
| [`data-cincinnati-oh/get-permit`](../models/data-cincinnati-oh/get-permit.md) | ~0.01 | sync | A permit number from search_permits, a CAGIS ezTrak link or a document, when every work item, status and contractor is… |
| [`data-cincinnati-oh/search-code-cases`](../models/data-cincinnati-oh/search-code-cases.md) | ~0.01 | sync | Violations, vacant building orders or open complaints at a Cincinnati address before or after a permit search; new or… |
| [`data-cincinnati-oh/search-permits`](../models/data-cincinnati-oh/search-permits.md) | ~0.01 | sync | Permit history at a Cincinnati address or parcel, a contractor's jobs, new applications or issued permits since a… |
| [`data-cityofchicago/dataset`](../models/data-cityofchicago/dataset.md) | ~0.01 | sync | Before `rows`: column field names and datatypes must come from here, not be guessed. |
| [`data-cityofchicago/datasets`](../models/data-cityofchicago/datasets.md) | ~0.01 | sync | Start here when the 4x4 dataset id is unknown: find the dataset, then call `dataset` for its columns and `rows` for… |
| [`data-cityofchicago/facets`](../models/data-cityofchicago/facets.md) | ~0.01 | sync | Discover how the portal organises its assets before searching by category or tag. |
| [`data-cityofchicago/row-count`](../models/data-cityofchicago/row-count.md) | ~0.01 | sync | Size a `rows` query before paging, or answer a pure how-many question. |
| [`data-cityofchicago/rows`](../models/data-cityofchicago/rows.md) | ~0.01 | sync | Any question that needs actual records from a Chicago Data Portal dataset. |
| [`data-cityofchicago/service-requests`](../models/data-cityofchicago/service-requests.md) | ~0.01 | sync | Questions about Chicago 311 requests (potholes, graffiti, street lights, rodents, ...) by type, status, ward, area or… |
| [`data-cityofnewyork-us/building-permits-contractor-activity`](../models/data-cityofnewyork-us/building-permits-contractor-activity.md) | ~0.01 | sync | Which contractors pull the most permits (or the largest jobs) in a borough, ZIP or trade over a period; or one… |
| [`data-cityofnewyork-us/building-permits-get-permit`](../models/data-cityofnewyork-us/building-permits-get-permit.md) | ~0.01 | sync | After search_permits, or with a permit number from a DOB notice, to see the permit's renewals, expiry and every… |
| [`data-cityofnewyork-us/building-permits-search-permits`](../models/data-cityofnewyork-us/building-permits-search-permits.md) | ~0.01 | sync | Permits at an NYC address, building (bin) or lot (parcel_id); permits pulled by a contractor; new permits in a ZIP or… |
| [`data-cityofnewyork-us/housing-court-evictions`](../models/data-cityofnewyork-us/housing-court-evictions.md) | ~0.01 | sync | Was anyone evicted at an NYC address, building (bin), lot (bbl) or unit; what happened under a housing court index… |
| [`data-cityofnewyork-us/housing-court-housing-litigations`](../models/data-cityofnewyork-us/housing-court-housing-litigations.md) | ~0.01 | sync | Has an NYC landlord or building been taken to housing court by HPD or its tenants (repairs, heat, harassment); every… |
| [`data-cityofnewyork-us/property-records-acris-document`](../models/data-cityofnewyork-us/property-records-acris-document.md) | ~0.01 | sync | Who sold to whom, for how much, on which lots, for a document id returned by `acris_documents`. |
| [`data-cityofnewyork-us/property-records-acris-documents`](../models/data-cityofnewyork-us/property-records-acris-documents.md) | ~0.01 | sync | Sales and deed history, mortgages and other recorded instruments for a parcel by BBL. |
| [`data-cityofnewyork-us/property-records-dob-permits`](../models/data-cityofnewyork-us/property-records-dob-permits.md) | ~0.01 | sync | Construction, alteration, plumbing or demolition permit history for a building once you have its BIN (from… |
| [`data-cityofnewyork-us/property-records-dob-violations`](../models/data-cityofnewyork-us/property-records-dob-violations.md) | ~0.01 | sync | Open or resolved DOB violations, ECB/OATH summonses and outstanding penalties for a building by BIN. |
| [`data-cityofnewyork-us/property-records-property`](../models/data-cityofnewyork-us/property-records-property.md) | ~0.01 | sync | Owner of record, lot and building facts, assessed value or zoning for a parcel once you have its BBL (from… |
| [`data-cityofnewyork-us/property-records-resolve-address`](../models/data-cityofnewyork-us/property-records-resolve-address.md) | ~0.01 | sync | First step for any 'who owns / what was filed at <address>' question: turn the address into a BBL (for `property`,… |
| [`data-cms/clinician-procedure-volume-dialysis-facilities`](../models/data-cms/clinician-procedure-volume-dialysis-facilities.md) | ~0.01 | sync | Find Medicare-certified dialysis facilities and their CMS star ratings and modalities. |
| [`data-cms/clinician-procedure-volume-dialysis-facility`](../models/data-cms/clinician-procedure-volume-dialysis-facility.md) | ~0.01 | sync | Look up a dialysis facility's CMS star rating and patient outcomes versus expected. |
| [`data-cms/clinician-procedure-volume-home-health-agencies`](../models/data-cms/clinician-procedure-volume-home-health-agencies.md) | ~0.01 | sync | Find Medicare-certified home health agencies and their CMS quality star ratings. |
| [`data-cms/clinician-procedure-volume-home-health-agency`](../models/data-cms/clinician-procedure-volume-home-health-agency.md) | ~0.01 | sync | Look up a home health agency's CMS star rating, services and quality measures. |
| [`data-cms/clinician-procedure-volume-hospital`](../models/data-cms/clinician-procedure-volume-hospital.md) | ~0.01 | sync | Look up a hospital's CMS star rating and how many of its measures are better, no different or worse than national rates. |
| [`data-cms/clinician-procedure-volume-hospitals`](../models/data-cms/clinician-procedure-volume-hospitals.md) | ~0.01 | sync | Find Medicare-certified hospitals and their CMS overall star ratings. |
| [`data-cms/clinician-procedure-volume-nursing-home`](../models/data-cms/clinician-procedure-volume-nursing-home.md) | ~0.01 | sync | Look up a nursing home's CMS ratings, staffing, inspections and penalties. |
| [`data-cms/clinician-procedure-volume-nursing-homes`](../models/data-cms/clinician-procedure-volume-nursing-homes.md) | ~0.01 | sync | Find Medicare/Medicaid nursing homes and compare their CMS five-star ratings. |
| [`data-cms/clinician-procedure-volume-utilization`](../models/data-cms/clinician-procedure-volume-utilization.md) | ~0.01 | sync | Look up a clinician's reported Medicare procedure occurrences, not unique patients, quality or outcomes. |
| [`data-cms/drug-spending-drug-spending-datasets`](../models/data-cms/drug-spending-drug-spending-datasets.md) | ~0.01 | sync | Discover which drug spending datasets exist, their ids, current version and coverage before calling source_status,… |
| [`data-cms/drug-spending-records-get`](../models/data-cms/drug-spending-records-get.md) | ~0.01 | sync | Re-read one record returned by records_list, or look up a known drug/manufacturer/year such as… |
| [`data-cms/drug-spending-records-list`](../models/data-cms/drug-spending-records-list.md) | ~0.01 | sync | Collect every row of a dataset. |
| [`data-cms/drug-spending-search`](../models/data-cms/drug-spending-search.md) | ~0.01 | sync | Questions about one drug or a few: "how much did Medicare spend on Eliquis in 2024", "how has Ozempic's cost per dose… |
| [`data-cms/drug-spending-source-status`](../models/data-cms/drug-spending-source-status.md) | ~0.01 | sync | Decide whether a dataset has a new release since the last collection, or hand off the CSV URL, size and hash. |
| [`data-cms/drug-spending-top`](../models/data-cms/drug-spending-top.md) | ~0.01 | sync | Questions about the top spenders or movers: "which drugs cost Medicare Part D the most in 2024", "which Part B drugs… |
| [`data-eastmoney/announcements`](../models/data-eastmoney/announcements.md) | ~0.01 | sync | Get corporate announcements and regulatory filings for an A-share stock by security code, including notice titles,… |
| [`data-eastmoney/broker-branch-rankings`](../models/data-eastmoney/broker-branch-rankings.md) | ~0.01 | sync | Most active broker seats; chain `dept_code` into broker_branch_trades. |
| [`data-eastmoney/broker-branch-trades`](../models/data-eastmoney/broker-branch-trades.md) | ~0.01 | sync | Follow a broker seat from leaderboard_stock (`dept_code`) across time. |
| [`data-eastmoney/leaderboard-daily`](../models/data-eastmoney/leaderboard-daily.md) | ~0.01 | sync | Which stocks made the 龙虎榜 on a given day. |
| [`data-eastmoney/leaderboard-stock`](../models/data-eastmoney/leaderboard-stock.md) | ~0.01 | sync | After leaderboard_daily, to see which broker branches bought and sold. |
| [`data-eastmoney/leaderboard-stock-history`](../models/data-eastmoney/leaderboard-stock-history.md) | ~0.01 | sync | How often and when a stock has been on the leaderboard; chain each `trade_date` into leaderboard_stock. |
| [`data-eastmoney/leaderboard-stock-rankings`](../models/data-eastmoney/leaderboard-stock-rankings.md) | ~0.01 | sync | Which stocks are most frequently on the 龙虎榜 recently. |
| [`data-eastmoney/quote`](../models/data-eastmoney/quote.md) | ~0.01 | sync | Price and trading data for known codes. |
| [`data-eastmoney/search-securities`](../models/data-eastmoney/search-securities.md) | ~0.01 | sync | Start here when you only know a company name or a partial code; then call quote, leaderboard_stock_history or… |
| [`data-edmonton-ca/building-permits`](../models/data-edmonton-ca/building-permits.md) | ~0.01 | sync | Permit activity at an address or in a neighbourhood, large commercial permits above a value, or permits issued in a… |
| [`data-edmonton-ca/business-licences`](../models/data-edmonton-ca/business-licences.md) | ~0.01 | sync | Is a business licensed in Edmonton, where, since when and until when; new licences in a category or neighbourhood. |
| [`data-edmonton-ca/dataset`](../models/data-edmonton-ca/dataset.md) | ~0.01 | sync | Before `rows`: column field names and datatypes must come from here, not be guessed. |
| [`data-edmonton-ca/datasets`](../models/data-edmonton-ca/datasets.md) | ~0.01 | sync | Start here when the 4x4 dataset id is unknown: find the dataset, then call `dataset` for its columns and `rows` for… |
| [`data-edmonton-ca/facets`](../models/data-edmonton-ca/facets.md) | ~0.01 | sync | Discover how the portal organises its assets before searching by category or tag. |
| [`data-edmonton-ca/property`](../models/data-edmonton-ca/property.md) | ~0.01 | sync | Assessed value, zoning, lot size or year built of an Edmonton property by address or tax roll account; listing… |
| [`data-edmonton-ca/row-count`](../models/data-edmonton-ca/row-count.md) | ~0.01 | sync | Size a `rows` query before paging, or answer a pure how-many question. |
| [`data-edmonton-ca/rows`](../models/data-edmonton-ca/rows.md) | ~0.01 | sync | Any question that needs actual records from a Edmonton Open Data dataset. |
| [`data-epa/facility-registry-frs-facility`](../models/data-epa/facility-registry-frs-facility.md) | ~0.01 | sync | To cross-walk one plant between EPA programs: from a TRI facility id to its GHGRP facility id or back, from a registry… |
| [`data-epa/greenhouse-gas-emissions-ghg-emissions`](../models/data-epa/greenhouse-gas-emissions-ghg-emissions.md) | ~0.01 | sync | For a facility's greenhouse gas emissions over time: "Kraton Belpre's CO2e emissions from 2015 to 2023", "how much… |
| [`data-epa/greenhouse-gas-emissions-search-ghg-facilities`](../models/data-epa/greenhouse-gas-emissions-search-ghg-facilities.md) | ~0.01 | sync | To find a company's or an area's large greenhouse gas emitters and suppliers with their GHGRP ids: "Cleveland-Cliffs… |
| [`data-epa/toxic-releases-search-tri-facilities`](../models/data-epa/toxic-releases-search-tri-facilities.md) | ~0.01 | sync | To find a manufacturer's or an area's TRI-reporting plants with their TRI facility ids and FRS registry ids: "Honda's… |
| [`data-epa/toxic-releases-tri-releases`](../models/data-epa/toxic-releases-tri-releases.md) | ~0.01 | sync | For what a known TRI facility released, chemical by chemical and year by year: "toluene emissions at Honda's… |
| [`data-go-kr/get-dataset`](../models/data-go-kr/get-dataset.md) | ~0.002 | sync | Fetching complete metadata for a Korean open dataset including description, provider, contact department/phone,… |
| [`data-go-kr/search-datasets`](../models/data-go-kr/search-datasets.md) | ~0.002 | sync | Discovering Korean government open datasets, CSV/JSON files, and Open APIs by Korean or English keyword. |
| [`data-gov-au/get-dataset`](../models/data-gov-au/get-dataset.md) | ~0.01 | sync | After search_datasets, to read a dataset fully and pick a resource id for get_resource or query_datastore. |
| [`data-gov-au/list-organizations`](../models/data-gov-au/list-organizations.md) | ~0.01 | sync | Search Australian government organizations by query term. Retrieve organization slugs and metadata using limit, q, and… |
| [`data-gov-au/search-datasets`](../models/data-gov-au/search-datasets.md) | ~0.01 | sync | Start here to find datasets and their resource ids. |
| [`data-imf/data`](../models/data-imf/data.md) | ~0.01 | sync | Retrieve observations from any IMF dataflow (BOP current account, ER exchange rates, IL reserves, IMTS bilateral… |
| [`data-imf/dataflows`](../models/data-imf/dataflows.md) | ~0.01 | sync | List IMF Data portal dataflows (WEO, BOP, ER, IMTS, CPI, GFS_*, FM and 200+ more, including frozen vintages) filtered… |
| [`data-imf/structure`](../models/data-imf/structure.md) | ~0.01 | sync | Describe one dataflow: its dimensions in SDMX key order, the concept/codelist each one uses, the codes that currently… |
| [`data-imf/weo`](../models/data-imf/weo.md) | ~0.01 | sync | World Economic Outlook observations for one edition (`latest` is the current unversioned WEO; a month such as 2026-10,… |
| [`data-lacity/contractor-activity`](../models/data-lacity/contractor-activity.md) | ~0.01 | sync | Who builds the most in Los Angeles for a permit type, ZIP or period; contractor market share for new construction,… |
| [`data-lacity/get-certificate`](../models/data-lacity/get-certificate.md) | ~0.01 | sync | After search_certificates, to see every published column of one certificate, or when you have an LADBS permit number… |
| [`data-lacity/search-certificates`](../models/data-lacity/search-certificates.md) | ~0.01 | sync | Certificate history at a Los Angeles address or parcel, a contractor's completed jobs, newly completed buildings (new… |
| [`data-medicaid/drug-utilization-records-get`](../models/data-medicaid/drug-utilization-records-get.md) | ~0.01 | sync | Fetch or re-check a single row from a source_record_id produced by records_list. |
| [`data-medicaid/drug-utilization-records-list`](../models/data-medicaid/drug-utilization-records-list.md) | ~0.01 | sync | Collect the full current SDUD {year} or NADAC {year} table, or one state/quarter or one weekly as_of_date of it, page… |
| [`data-medicaid/drug-utilization-source-status`](../models/data-medicaid/drug-utilization-source-status.md) | ~0.01 | sync | Before or between collections, to see whether SDUD {year} or NADAC {year} moved since the last snapshot, and to hand… |
| [`data-medicaid/prices-history`](../models/data-medicaid/prices-history.md) | ~0.01 | sync | Use with an NDC from `search` or from FDA's NDC directory for "how has the acquisition cost of Eliquis 5 mg changed… |
| [`data-medicaid/prices-search`](../models/data-medicaid/prices-search.md) | ~0.01 | sync | Start here for a price question about a drug: "what does a pharmacy salary for Eliquis 5 mg" or "which atorvastatin… |
| [`data-nj/get-permit`](../models/data-nj/get-permit.md) | ~0.01 | sync | After search_permits, to see every published column of one record, or when you have a NJ permit number and the town. |
| [`data-nj/municipalities`](../models/data-nj/municipalities.md) | ~0.01 | sync | Use first when a town name is ambiguous (six municipalities contain Washington) or to get comu for search_permits;… |
| [`data-nj/search-permits`](../models/data-nj/search-permits.md) | ~0.01 | sync | Use for permits in a New Jersey town or on a parcel, new construction or demolition activity, or to poll for what… |
| [`data-nola/building-permits-contractor-activity`](../models/data-nola/building-permits-contractor-activity.md) | ~0.01 | sync | Who builds the most in New Orleans (overall, for new construction, demolition, solar or a land use), how active a… |
| [`data-nola/building-permits-get-permit`](../models/data-nola/building-permits-get-permit.md) | ~0.01 | sync | You have a New Orleans permit number (from search_permits, a code case's last_permit_number, a city page or a… |
| [`data-nola/building-permits-search-permits`](../models/data-nola/building-permits-search-permits.md) | ~0.01 | sync | Permit questions for New Orleans: what was permitted at an address or parcel, which permits a contractor pulled or an… |
| [`data-nola/code-enforcement-get-code-case`](../models/data-nola/code-enforcement-get-code-case.md) | ~0.01 | sync | After search_code_cases, or with a case number from a notice: what the violations are, whether the owner was found… |
| [`data-nola/code-enforcement-search-code-cases`](../models/data-nola/code-enforcement-search-code-cases.md) | ~0.01 | sync | Code enforcement or blight history of a New Orleans address, open cases awaiting hearing or judgment, new cases filed… |
| [`data-oregon/get-license`](../models/data-oregon/get-license.md) | ~0.01 | sync | Check that an Oregon contractor is currently licensed and read its endorsements, bonds, insurance and expiration dates. |
| [`data-oregon/search-contractors`](../models/data-oregon/search-contractors.md) | ~0.01 | sync | Find an Oregon contractor by business or person name, licence number, city, ZIP, county or licence type, or poll CCB… |
| [`data-sanjoseca/building-permits-contractor-activity`](../models/data-sanjoseca/building-permits-contractor-activity.md) | ~0.01 | sync | Use to find the most active contractors in San José, a ZIP or a trade (Solar, ReRoof, New Construction) for a period,… |
| [`data-sanjoseca/building-permits-get-permit`](../models/data-sanjoseca/building-permits-get-permit.md) | ~0.01 | sync | After search_permits, or when you have a San José building permit number, to read every published column and its… |
| [`data-sanjoseca/building-permits-search-permits`](../models/data-sanjoseca/building-permits-search-permits.md) | ~0.01 | sync | Use for permits at a San José address or parcel, a contractor's permits, large or new-construction projects, or new… |
| [`data-sanjoseca/planning-permits-search-planning-permits`](../models/data-sanjoseca/planning-permits-search-planning-permits.md) | ~0.01 | sync | Use for land-use decisions in San José: what the city approved recently (issued_since the last day you checked, period… |
| [`data-seattle/contractor-activity`](../models/data-seattle/contractor-activity.md) | ~0.01 | sync | Who is most active in Seattle for a permit type, area or period; market share of contractors. |
| [`data-seattle/get-permit`](../models/data-seattle/get-permit.md) | ~0.01 | sync | A permit number from search_permits, an SDCI link or a document, when every published detail is needed. |
| [`data-seattle/search-permits`](../models/data-seattle/search-permits.md) | ~0.01 | sync | Permit history at an address, a contractor's jobs, new permits or land use decisions since a date, large projects… |
| [`data-sf/building-permits-contractor-activity`](../models/data-sf/building-permits-contractor-activity.md) | ~0.01 | sync | Use to find the most active contractors in San Francisco, in one ZIP or for one kind of work; then pass a… |
| [`data-sf/building-permits-get-permit`](../models/data-sf/building-permits-get-permit.md) | ~0.01 | sync | After search_permits, or when you have a San Francisco permit number, to read every published column of one permit and… |
| [`data-sf/building-permits-search-permits`](../models/data-sf/building-permits-search-permits.md) | ~0.01 | sync | Use for the permit history of a San Francisco address or parcel, a contractor's SF permits, new construction or… |
| [`data-sf/open-data-dataset`](../models/data-sf/open-data-dataset.md) | ~0.01 | sync | Before `rows`: column field names and datatypes must come from here, not be guessed. |
| [`data-sf/open-data-datasets`](../models/data-sf/open-data-datasets.md) | ~0.01 | sync | Start here when the 4x4 dataset id is unknown: find the dataset, then call `dataset` for its columns and `rows` for… |
| [`data-sf/open-data-facets`](../models/data-sf/open-data-facets.md) | ~0.01 | sync | Discover how the portal organises its assets before searching by category or tag. |
| [`data-sf/open-data-row-count`](../models/data-sf/open-data-row-count.md) | ~0.01 | sync | Size a `rows` query before paging, or answer a pure how-many question. |
| [`data-sf/open-data-rows`](../models/data-sf/open-data-rows.md) | ~0.01 | sync | Any question that needs actual records from a DataSF dataset. |
| [`data-wa/get-license`](../models/data-wa/get-license.md) | ~0.01 | sync | Verify a contractor before hiring or before trusting a permit's contractor: status, expiry, insurance and who owns or… |
| [`data-wa/search-contractors`](../models/data-wa/search-contractors.md) | ~0.01 | sync | Find or verify a Washington contractor, list contractors by trade and place, or poll for new registrations… |
| [`datacite/get-client`](../models/datacite/get-client.md) | ~0.01 | sync | Inspect a DataCite repository client's name, symbol, type, active status, and domains. |
| [`datacite/get-doi`](../models/datacite/get-doi.md) | ~0.01 | sync | Inspect a known DataCite DOI such as a Zenodo or Figshare dataset. |
| [`datacite/search-dois`](../models/datacite/search-dois.md) | ~0.01 | sync | Find research datasets, software releases, or repositories registered with DataCite DOIs. |
| [`dataforseo/v3/ai_optimization/ai_keyword_data/keywords_search_volume/live`](../models/dataforseo/v3/ai_optimization/ai_keyword_data/keywords_search_volume/live.md) | ~0.0102 | sync | Estimated search volume of keywords inside AI tools such as ChatGPT and AI Overviews. |
| [`dataforseo/v3/ai_optimization/chat_gpt/llm_responses/live`](../models/dataforseo/v3/ai_optimization/chat_gpt/llm_responses/live.md) | ~0.000724 | sync | Ask ChatGPT a prompt and get its answer with token usage, for AI visibility checks. |

Page 11 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-10.md) · [Next page](api-12.md)
