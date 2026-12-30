# SandBase data APIs · `reddit/app/user-profile` to `sat-gob-mx/search`

Page 38 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-37.md) · [Next page](api-39.md)

[Search all data APIs](https://sandbaseai.github.io/cli/catalog/#filters=type=api) · [Compare USD per call (1882 of 7680)](https://sandbaseai.github.io/cli/catalog/#filters=type=api&sort=call) · [Check free API quota](https://sandbaseai.github.io/cli/api-quota/) · [查询免费额度](https://sandbaseai.github.io/cli/zh/api-quota/)

Snapshot prices in USD. ~ marks a reference price. [Check current pricing](https://sandbaseai.github.io/cli/#inspect) before running a request.

[Browse by platform](../platforms/README.md) · [Search offline](../guides/offline-catalog.md)

| name | price (USD) | modes | description |
|---|---|---|---|
| [`reddit/app/user-profile`](../models/reddit/app/user-profile.md) | 0.001 / call | sync | Returns detailed profile information for a specified Reddit app user by username. Supports an optional flag to clean… |
| [`reddit/app/user-trophies`](../models/reddit/app/user-trophies.md) | 0.001 / call | sync | Returns a list of public trophies and achievements for a specified Reddit account. Users can supply a username and… |
| [`reddit/comment`](../models/reddit/comment.md) | ~0.00282 | sync | Get detailed data for a specific Reddit comment using its permalink URL. Returns comment text, author username, score,… |
| [`reddit/painpoint`](../models/reddit/painpoint.md) | examples: 0.108–0.324 | sync | Get pain point keywords, sentiment counts, and source discussions for any topic or product keyword on Reddit. |
| [`reddit/post`](../models/reddit/post.md) | ~0.0005 | sync | Fetch a single Reddit post by URL, including its full body text, score, comment count, upvote ratio, and subreddit, as… |
| [`reddit/post-comments`](../models/reddit/post-comments.md) | ~0.0006 | sync | List the comments on a Reddit post by URL (author, body, score, timestamp, parent comment). Replies carry the parentId… |
| [`reddit/post-transcript`](../models/reddit/post-transcript.md) | ~0.0012 | sync | Extract the spoken transcript from a Reddit video post by URL. |
| [`reddit/profile`](../models/reddit/profile.md) | ~0.0008 | sync | Fetch a Reddit user's public profile (karma split, post and comment counts, bio, avatar, account age) by username. |
| [`reddit/search`](../models/reddit/search.md) | 0.014286 / call | sync | Search Reddit posts by keyword with an optional continuation token. Use it to discover topic-related discussions or… |
| [`reddit/search-comments`](../models/reddit/search-comments.md) | ~0.00282 | sync | Search Reddit comments across all subreddits by keyword and retrieve comment text, author, score, and associated post… |
| [`reddit/subreddit-details`](../models/reddit/subreddit-details.md) | ~0.00038 | sync | Fetch a subreddit's metadata (weekly active users, description, and category). |
| [`reddit/subreddit-posts`](../models/reddit/subreddit-posts.md) | ~0.00038 | sync | Fetch posts from a subreddit listing (hot, new, or top). |
| [`reddit/subreddit-rules`](../models/reddit/subreddit-rules.md) | ~0.00282 | sync | Get posting and commenting rules for a specified subreddit, including rule titles, detailed descriptions, and target… |
| [`reddit/subreddit-search`](../models/reddit/subreddit-search.md) | ~0.00035 | sync | Search posts within a single subreddit by query, sort, and timeframe. |
| [`reddit/trending-posts`](../models/reddit/trending-posts.md) | ~0.0003 | sync | Get currently trending Reddit posts across all subreddits with stable cursor pagination. |
| [`reddit/user-comments`](../models/reddit/user-comments.md) | ~0.0006 | sync | List a Reddit user's comments by username, sorted by new, top, hot, or controversial, with the parent post title and… |
| [`reddit/user-posts`](../models/reddit/user-posts.md) | ~0.00038 | sync | List a Reddit user's posts by username, sorted by new, top, hot, or controversial, with cursor pagination. |
| [`redfin/property`](../models/redfin/property.md) | ~0.0008 | sync | Fetch full details for a single Redfin home by its listing URL (price, beds, baths, square feet, address, listing… |
| [`redfin/search`](../models/redfin/search.md) | 0.00015 / call | async | Search Redfin home listings by region, map bounds or search URL with price, beds, baths, size, status and property… |
| [`redflagdeals/get-deal`](../models/redflagdeals/get-deal.md) | ~0.01 | sync | Reading a deal's details and what the community says about it (price-match notes, stock, YMMV reports). |
| [`redflagdeals/hot-deals`](../models/redflagdeals/hot-deals.md) | ~0.01 | sync | Browsing current Canadian deals, coupon threads or freebies. |
| [`redflagdeals/search-deals`](../models/redflagdeals/search-deals.md) | ~0.01 | sync | Finding past or current Canadian deals for a product, brand or store. |
| [`reginfo/get-review-by-rin`](../models/reginfo/get-review-by-rin.md) | ~0.002 | sync | Look up OMB OIRA regulatory review records and status using a Regulation Identifier Number, with an optional year to… |
| [`reginfo/list-agency-summary`](../models/reginfo/list-agency-summary.md) | ~0.002 | sync | Getting a breakdown of which federal agencies have the most rules pending OIRA review or completed in the last 30 days. |
| [`reginfo/list-completed-reviews`](../models/reginfo/list-completed-reviews.md) | ~0.002 | sync | Checking recently concluded OIRA reviews, decisions (Consistent without Change, Consistent with Change, Withdrawn),… |
| [`reginfo/list-pending-reviews`](../models/reginfo/list-pending-reviews.md) | ~0.002 | sync | Tracking pending US federal rules under OIRA review, filterable by 4-digit agency code, rulemaking stage, economic… |
| [`regulations/agencies`](../models/regulations/agencies.md) | ~0.002 | sync | Turn an agency name into the `agency_id` filter value, or check whether an agency posts to regulations.gov at all. |
| [`regulations/comment`](../models/regulations/comment.md) | ~0.002 | sync | Read a comment found through `comments`. |
| [`regulations/comments`](../models/regulations/comments.md) | ~0.002 | sync | Enumerate who commented on a docket or document, then read a comment with `comment`. |
| [`regulations/docket`](../models/regulations/docket.md) | ~0.002 | sync | You have a docket id (from a Federal Register notice, `dockets`, `documents` or `federal_register_lookup`) and want… |
| [`regulations/docket-comment-counts`](../models/regulations/docket-comment-counts.md) | ~0.002 | sync | Get posted and received comment counts, basic metadata, and validity status for up to 10 Regulations.gov dockets by… |
| [`regulations/dockets`](../models/regulations/dockets.md) | ~0.002 | sync | Find the docket id for a rulemaking when you only know words from its title or the agency. |
| [`regulations/document`](../models/regulations/document.md) | ~0.002 | sync | Read a rule, proposed rule or notice you found via `documents` or `federal_register_lookup`: its files, dates and how… |
| [`regulations/documents`](../models/regulations/documents.md) | ~0.002 | sync | List what a docket contains, find the rule or proposed rule behind a Federal Register number, or find documents open… |
| [`regulations/federal-register-lookup`](../models/regulations/federal-register-lookup.md) | ~0.002 | sync | You start from a Federal Register citation and need the authoritative regulations.gov docket before calling `docket`,… |
| [`regulations/regulatory-action`](../models/regulations/regulatory-action.md) | ~0.002 | sync | A docket or document carries a RIN and you want the rulemaking's agenda status and timetable. |
| [`releasebot/get-category`](../models/releasebot/get-category.md) | ~0.002 | sync | Getting recent release notes and tracked products for a specific software category such as ai-coding-assistants or… |
| [`releasebot/get-vendor-releases`](../models/releasebot/get-vendor-releases.md) | ~0.002 | sync | Reading structured release notes, version numbers, summaries, and official changelog URLs for a specific vendor like… |
| [`releasebot/list-categories`](../models/releasebot/list-categories.md) | ~0.001 | sync | List software categories tracked by Releasebot, including names, slugs, and member counts. Filter domains by keyword… |
| [`releasebot/list-latest-products`](../models/releasebot/list-latest-products.md) | ~0.002 | sync | Monitoring newly tracked or recently updated developer tools and SaaS products on Releasebot. |
| [`remotion/get-doc`](../models/remotion/get-doc.md) | ~0.002 | sync | Reading a specific Remotion guide, hook, CLI command, or API reference page. |
| [`remotion/get-llms-index`](../models/remotion/get-llms-index.md) | ~0.002 | sync | Getting a high-signal curated table of contents of core Remotion guides and API entry points. |
| [`remotion/list-docs`](../models/remotion/list-docs.md) | ~0.002 | sync | Discovering Remotion documentation URLs, API pages, or blog posts by section or keyword. |
| [`remotive/categories`](../models/remotive/categories.md) | ~0.001 | sync | To find the category names and slugs search_jobs accepts. |
| [`remotive/search-jobs`](../models/remotive/search-jobs.md) | ~0.01 | sync | To list Remotive's latest public remote jobs, optionally narrowed by keyword, category, company, candidate location or… |
| [`reporter-nih/project`](../models/reporter-nih/project.md) | ~0.01 | sync | Read the abstract and funding detail of a grant found with search_projects, or resolve a pasted reporter.nih.gov… |
| [`reporter-nih/publications`](../models/reporter-nih/publications.md) | ~0.01 | sync | List the papers a grant produced; fetch their titles and abstracts from PubMed with the PMIDs. |
| [`reporter-nih/records-changes`](../models/reporter-nih/records-changes.md) | ~0.01 | sync | Incremental collection: what RePORTER added since the last run (date_added is from 2011-01-01 onward). |
| [`reporter-nih/records-get`](../models/reporter-nih/records-get.md) | ~0.01 | sync | Re-read or verify one record from records_list or records_changes by its RePORTER id. |
| [`reporter-nih/records-list`](../models/reporter-nih/records-list.md) | ~0.01 | sync | Collect every award of one fiscal year and institute for a downstream table; page with continuation until… |
| [`reporter-nih/search-projects`](../models/reporter-nih/search-projects.md) | ~0.01 | sync | Find NIH grants for a topic, a researcher or an institution; get appl_id for project and core_project_num for… |
| [`reporter-nih/source-status`](../models/reporter-nih/source-status.md) | ~0.01 | sync | Before and between records_list pages, to see whether the segment moved; to plan FY x IC segments; to hand bulk… |
| [`researchgate/publications`](../models/researchgate/publications.md) | 0.01 / call | sync | Search for research papers, books, and articles on ResearchGate using text queries and boolean operators. Returns… |
| [`resident-advisor/areas`](../models/resident-advisor/areas.md) | ~0.01 | sync | First step of event discovery: you need the numeric `area_id` for `events`, or the time zone and currency of a city. |
| [`resident-advisor/artist`](../models/resident-advisor/artist.md) | ~0.01 | sync | You have an artist id (from `search` or an event's `artists[].id`), an RA slug, or a pasted `https://ra.co/dj/{slug}`… |
| [`resident-advisor/event`](../models/resident-advisor/event.md) | ~0.01 | sync | You have an RA event id (from `events`, `search`, `venue`, `artist`) or a pasted `https://ra.co/events/{id}` URL and… |
| [`resident-advisor/events`](../models/resident-advisor/events.md) | ~0.01 | sync | Discover events by city and date; take `area_id` from `areas` and chain each `events[].id` into `event` for tickets. |
| [`resident-advisor/search`](../models/resident-advisor/search.md) | ~0.01 | sync | You know a name (artist, club, party, promoter, city) and need its RA id to chain into `event`, `venue`, `artist` or… |
| [`resident-advisor/venue`](../models/resident-advisor/venue.md) | ~0.01 | sync | You have a venue id (from `search`, `events[].venue.id`, or a pasted `https://ra.co/clubs/{id}` URL) and need the… |
| [`resmigazete-gov-tr/get-document`](../models/resmigazete-gov-tr/get-document.md) | ~0.002 | sync | Reading the full text of a Turkish law, regulation, or communique published in HTML on resmigazete.gov.tr. |
| [`resmigazete-gov-tr/get-issue-by-date`](../models/resmigazete-gov-tr/get-issue-by-date.md) | ~0.002 | sync | Retrieving the table of contents and document links for a specific Resmî Gazete publication date. |
| [`resmigazete-gov-tr/get-latest-issue`](../models/resmigazete-gov-tr/get-latest-issue.md) | ~0.002 | sync | Monitoring today's Turkish Official Gazette publications and regulatory changes. |
| [`rfc-editor/get-citation`](../models/rfc-editor/get-citation.md) | ~0.01 | sync | Cite an RFC in the RFC Editor's own reference format. |
| [`rfc-editor/get-rfc`](../models/rfc-editor/get-rfc.md) | ~0.01 | sync | You have an RFC number and need its metadata, relationships or which formats exist before calling `get_rfc_text`. |
| [`rfc-editor/get-rfc-errata`](../models/rfc-editor/get-rfc-errata.md) | ~0.01 | sync | Check known corrections to an RFC before relying on its text. |
| [`rfc-editor/get-rfc-text`](../models/rfc-editor/get-rfc-text.md) | ~0.01 | sync | Read normative text: the whole RFC or one numbered section (framing, handshake, security considerations). |
| [`rfc-editor/get-subseries`](../models/rfc-editor/get-subseries.md) | ~0.01 | sync | Resolve `BCP 14` or `STD 90` to its RFCs. |
| [`rfc-editor/list-latest-rfcs`](../models/rfc-editor/list-latest-rfcs.md) | ~0.01 | sync | See what was published recently without a query. |
| [`rfc-editor/search-rfcs`](../models/rfc-editor/search-rfcs.md) | ~0.01 | sync | Find RFC numbers by topic, title words, working group, author or status; then read `get_rfc` or `get_rfc_text` for a… |
| [`ripe/get-asn-overview`](../models/ripe/get-asn-overview.md) | ~0.002 | sync | When you have an ASN (such as 'AS3333' or '3333') and want its holder organization, announcement status, and IANA… |
| [`ripe/get-country-stats`](../models/ripe/get-country-stats.md) | ~0.002 | sync | When you want the latest routed IPv4/IPv6 prefix counts and ASN counts for an ISO 3166-1 alpha-2 country code. |
| [`ripe/list-announced-prefixes`](../models/ripe/list-announced-prefixes.md) | ~0.002 | sync | When you want the list of BGP-announced IPv4/IPv6 prefixes originated by an ASN. |
| [`ripe/lookup-ip`](../models/ripe/lookup-ip.md) | ~0.002 | sync | When you have an IP address or CIDR prefix and want its BGP announcement status, originating ASN(s), holder… |
| [`roblox/badges`](../models/roblox/badges.md) | ~0.002 | sync | Which badges a Roblox game awards and how many players earned each, as a proxy for player progress and engagement. |
| [`roblox/charts`](../models/roblox/charts.md) | ~0.002 | sync | Which Roblox games are the most played, trending, top earning or top rated right now, with live player counts, overall… |
| [`roblox/creator`](../models/roblox/creator.md) | ~0.002 | sync | Who is behind a Roblox game or studio: a creator's or group's profile, member count, and the list of experiences they… |
| [`roblox/creator-search`](../models/roblox/creator-search.md) | ~0.002 | sync | Find a Roblox creator, player or studio group by name to get its id for the creator function. |
| [`roblox/experience`](../models/roblox/experience.md) | ~0.002 | sync | Stats and details for a specific Roblox game: how many are playing now, total visits, favorites, rating, who made it,… |
| [`roblox/game-passes`](../models/roblox/game-passes.md) | ~0.002 | sync | What a Roblox game sells and for how many Robux: VIP passes, perks and their prices. |
| [`roblox/marketplace-item`](../models/roblox/marketplace-item.md) | ~0.002 | sync | Price and details of a specific Roblox avatar item or bundle, including what a limited item resells for. |
| [`roblox/marketplace-search`](../models/roblox/marketplace-search.md) | ~0.002 | sync | Find Roblox avatar items or bundles and their Robux prices, popularity and limited status. |
| [`roblox/search`](../models/roblox/search.md) | ~0.002 | sync | Find Roblox games about a topic or by name (tower defense, obby, Adopt Me) and see how many are playing each. |
| [`rockauto/get-part-detail`](../models/rockauto/get-part-detail.md) | ~0.01 | sync | After list_parts or search_part_number returned a partkey. |
| [`rockauto/list-catalog-children`](../models/rockauto/list-catalog-children.md) | ~0.01 | sync | Traverse make -> year -> model -> engine (carcode) -> category -> part type; then call list_parts with carcode and… |
| [`rockauto/list-parts`](../models/rockauto/list-parts.md) | ~0.01 | sync | After list_catalog_children gives a carcode and a parttype id (or suggest_vehicle plus a known part type id such as… |
| [`rockauto/search-part-number`](../models/rockauto/search-part-number.md) | ~0.01 | sync | When you have a manufacturer part number (OEM or aftermarket) and want RockAuto's listings, prices and the partkey for… |
| [`rockauto/suggest-vehicle`](../models/rockauto/suggest-vehicle.md) | ~0.01 | sync | Start here to turn a vehicle description into a carcode for list_catalog_children or list_parts. |
| [`rottentomatoes/browse`](../models/rottentomatoes/browse.md) | ~0.01 | sync | Use for what is playing, new on streaming, upcoming or top-rated by genre or service; pass next_cursor as cursor for… |
| [`rottentomatoes/reviews`](../models/rottentomatoes/reviews.md) | ~0.01 | sync | Use to see what critics and audiences said; for scores and counts use title. |
| [`rottentomatoes/scores-bulk`](../models/rottentomatoes/scores-bulk.md) | ~0.01 | sync | Use for lists of titles, such as a filmography or a watchlist; pass URLs or paths from search or browse. |
| [`rottentomatoes/search`](../models/rottentomatoes/search.md) | ~0.01 | sync | Use to find a title's path when you only have its name, or to compare scores of same-named titles; for full scores,… |
| [`rottentomatoes/title`](../models/rottentomatoes/title.md) | ~0.01 | sync | Pass a rottentomatoes.com URL (url) or a site path from search or browse (path). |
| [`rrcsearch3-neubus/filings-file`](../models/rrcsearch3-neubus/filings-file.md) | ~0.001 | sync | Downloading a Texas RRC filing's PDF after filings_search: call with offset 0, then with next_offset until complete is… |
| [`rrcsearch3-neubus/filings-search`](../models/rrcsearch3-neubus/filings-search.md) | ~0.001 | sync | Finding a Texas Railroad Commission filing by company, such as a gas utility's annual report (profile 13) or an… |
| [`rs-online/get-product`](../models/rs-online/get-product.md) | ~0.01 | sync | Get specifications, datasheets, pricing tiers, and inventory schedules for an RS Components item using a stock number… |
| [`rs-online/search-products`](../models/rs-online/search-products.md) | ~0.01 | sync | Start here to find RS products or map a manufacturer part number to an RS stock number. |
| [`rumble/comments`](../models/rumble/comments.md) | example: 0.002084 | sync | List comments and replies for a specific Rumble video URL. Returns author profiles, interaction counts, timestamps,… |
| [`rumble/profile`](../models/rumble/profile.md) | example: 0.002084 | sync | Fetch channel metadata, user profile metrics, or video details using a direct Rumble URL. |
| [`rumble/search`](../models/rumble/search.md) | examples: 0.002084–0.006252 | sync | Search Rumble for videos matching a keyword query. Returns video metadata, author details, engagement counts, and… |
| [`rumble/trending`](../models/rumble/trending.md) | examples: 0.002084–0.006252 | sync | List trending videos on Rumble filtered by time period and sorted by engagement metrics. |
| [`rumble/user-posts`](../models/rumble/user-posts.md) | examples: 0.002084–0.01042 | sync | List video posts and engagement metrics from a specified Rumble channel URL. |
| [`rumble/video`](../models/rumble/video.md) | example: 0.002084 | sync | Look up comprehensive metadata, engagement stats, and uploader details for a specific Rumble video using its web… |
| [`runpod/get-doc`](../models/runpod/get-doc.md) | ~0.002 | sync | Extracting full technical guidance from a specific docs.runpod.io URL or path. |
| [`runpod/list-cpu-flavors`](../models/runpod/list-cpu-flavors.md) | ~0.001 | sync | Checking RunPod CPU pod families (Compute-Optimized, General Purpose, Memory-Optimized). |
| [`runpod/list-gpu-pricing`](../models/runpod/list-gpu-pricing.md) | ~0.001 | sync | Comparing RunPod GPU cloud pricing (H100, A100, MI300X, RTX 4090, etc.) by VRAM or cloud tier. |
| [`runpod/search-docs`](../models/runpod/search-docs.md) | ~0.002 | sync | Finding RunPod documentation URLs for Pods, Serverless, CLI, API reference, or billing. |
| [`safer-fmcsa-dot/get-carrier-snapshot`](../models/safer-fmcsa-dot/get-carrier-snapshot.md) | ~0.01 | sync | You have a USDOT or MC/MX number (from search_carriers, search_sms_carriers or elsewhere) and need the carrier's… |
| [`safer-fmcsa-dot/get-sms-overview`](../models/safer-fmcsa-dot/get-sms-overview.md) | ~0.01 | sync | You have a USDOT number and need the SMS safety performance view (BASICs, investigations, inspection and crash… |
| [`safer-fmcsa-dot/get-sms-safety-records`](../models/safer-fmcsa-dot/get-sms-safety-records.md) | ~0.01 | sync | You need the individual inspections, violations or crashes behind a carrier's SMS totals. |
| [`safer-fmcsa-dot/search-carriers`](../models/safer-fmcsa-dot/search-carriers.md) | ~0.01 | sync | You know (part of) a motor carrier's name and need its USDOT number before calling get_carrier_snapshot,… |
| [`safer-fmcsa-dot/search-sms-carriers`](../models/safer-fmcsa-dot/search-sms-carriers.md) | ~0.01 | sync | You want a listing with fleet size and safety totals per carrier, or more than SAFER's 500-match cap allows, and want… |
| [`safer-fmcsa-dot/suggest-sms-carrier-names`](../models/safer-fmcsa-dot/suggest-sms-carrier-names.md) | ~0.01 | sync | You have a partial carrier name and want the spellings SMS knows before searching. |
| [`saferproducts/recall`](../models/saferproducts/recall.md) | ~0.01 | sync | Read the full recall notice once you have its number (from search_recalls or the cpsc.gov notice). |
| [`saferproducts/search-recalls`](../models/saferproducts/search-recalls.md) | ~0.01 | sync | Find recalls for a product, brand, retailer or period. |
| [`sam-gov/detail`](../models/sam-gov/detail.md) | ~0.01 | sync | Fetch one US federal tender or solicitation (SAM.gov contract opportunity) by its 32-character notice id (the id in… |
| [`sam-gov/entities-changes`](../models/sam-gov/entities-changes.md) | ~0.01 | sync | Collect registrations updated since the last run. |
| [`sam-gov/entities-get`](../models/sam-gov/entities-get.md) | ~0.01 | sync | You have UEIs or CAGE codes and want the registration records. |
| [`sam-gov/entities-search`](../models/sam-gov/entities-search.md) | ~0.01 | sync | Find registrants by name, NAICS or state; use entities_get when you already have a UEI or CAGE. |
| [`sam-gov/entities-status`](../models/sam-gov/entities-status.md) | ~0.01 | sync | Learn whether a new monthly entity extract was published and get its URL, size, hash and record count before… |
| [`sam-gov/exclusions-get`](../models/sam-gov/exclusions-get.md) | ~0.01 | sync | Look up one exclusion record, or check whether a registrant is excluded. |
| [`sam-gov/exclusions-list`](../models/sam-gov/exclusions-list.md) | ~0.01 | sync | Collect every active exclusion, or one classification, in pages. |
| [`sam-gov/exclusions-status`](../models/sam-gov/exclusions-status.md) | ~0.01 | sync | Check for a new daily exclusions snapshot before exclusions_list, or to pin a publication. |
| [`sam-gov/search`](../models/sam-gov/search.md) | ~0.01 | sync | Search US federal procurement tenders on SAM.gov: open solicitations, RFPs, RFQs, sources sought, presolicitations,… |
| [`sams-club/product`](../models/sams-club/product.md) | ~0.00319 | sync | Fetch a SamsClub.com product by URL and get title, member price, stock, brand, model, UPC, rating, description, and… |
| [`sams-club/search`](../models/sams-club/search.md) | ~0.00319 | sync | Search SamsClub.com by keyword with optional sort, price-range, and page filters and get title, member price, stock,… |
| [`samsclub/browse`](../models/samsclub/browse.md) | ~0.01 | sync | Walk a category (id from a product's `category_path` URL, a breadcrumb or a `/browse/` link) page by page. |
| [`samsclub/club`](../models/samsclub/club.md) | ~0.01 | sync | Details and hours of one club by its number (the `club_id` in `product.location` or a `/club/<id>` URL). |
| [`samsclub/reviews`](../models/samsclub/reviews.md) | ~0.01 | sync | Read what members say about an item; page through with `page`. |
| [`samsclub/search`](../models/samsclub/search.md) | ~0.01 | sync | Find Sam's Club products by keyword and pick a `us_item_id` for `product` or `reviews`. |
| [`samsclub/suggest`](../models/samsclub/suggest.md) | ~0.01 | sync | Expand a short term into the site's own search phrases, or jump straight to a product URL for `product`. |
| [`sanctionslist-fcdo-gov-uk/records-changes`](../models/sanctionslist-fcdo-gov-uk/records-changes.md) | ~0.01 | sync | Incremental refresh after a known date; pair it with a snapshot diff for delistings. |
| [`sanctionslist-fcdo-gov-uk/records-get`](../models/sanctionslist-fcdo-gov-uk/records-get.md) | ~0.01 | sync | Fetch or refresh one record whose UniqueID (source_record_id) is known. |
| [`sanctionslist-fcdo-gov-uk/records-list`](../models/sanctionslist-fcdo-gov-uk/records-list.md) | ~0.01 | sync | Full-list collection into a downstream table; one page at a time, never pages in parallel (the host's AWS WAF rate… |
| [`sanctionslist-fcdo-gov-uk/source-status`](../models/sanctionslist-fcdo-gov-uk/source-status.md) | ~0.01 | sync | Before a collection run, to decide whether the list changed since the last publication_id, or to get the file URLs and… |
| [`sandbase/image-to-prompt`](../models/sandbase/image-to-prompt.md) | example: 0.003 | sync | Turn a picture into a text-to-image prompt and a negative prompt, written for Midjourney, Stable Diffusion or plain… |
| [`sandbase/video-to-prompt`](../models/sandbase/video-to-prompt.md) | example: 0.01 | sync | Watch a clip and write a text-to-video prompt for Sora, Veo, Kling or any model, with a negative prompt and a shot list. |
| [`sanity/get-doc`](../models/sanity/get-doc.md) | ~0.002 | sync | Get full Markdown content, document titles, and structured headings for any Sanity documentation page by passing a… |
| [`sanity/list-doc-sections`](../models/sanity/list-doc-sections.md) | ~0.002 | sync | Discovering available Sanity documentation sections (such as content-lake, http-reference, cli-reference, blueprints,… |
| [`sanity/search-section-docs`](../models/sanity/search-section-docs.md) | ~0.002 | sync | Finding specific Sanity documentation pages for GROQ queries, Content Lake datasets, HTTP API endpoints, CLI commands,… |
| [`sarvam/get-doc`](../models/sarvam/get-doc.md) | ~0.002 | sync | Reading a specific Sarvam AI guide, model spec, or API reference page by slug or URL. |
| [`sarvam/get-pricing`](../models/sarvam/get-pricing.md) | ~0.002 | sync | Checking current Sarvam AI plans (salary as you go, Pro, Growth, Business, Enterprise) and per-model INR token pricing. |
| [`sarvam/list-models`](../models/sarvam/list-models.md) | ~0.002 | sync | Discovering models hosted on Sarvam AI Token Factory, comparing context windows, modalities, and INR token pricing. |
| [`sarvam/search-docs`](../models/sarvam/search-docs.md) | ~0.002 | sync | Finding Sarvam AI speech-to-text, text-to-speech, translation, Document AI, Voice Agents, or Token Factory doc pages. |
| [`sat-gob-mx/list-regimenes`](../models/sat-gob-mx/list-regimenes.md) | ~0.01 | sync | Enumerate regimes (23 at recording) or resolve a regime slug to its entity code before calling `regimen` or `material`. |
| [`sat-gob-mx/list-tramites`](../models/sat-gob-mx/list-tramites.md) | ~0.01 | sync | Enumerate the catalog of procedure pages (81 at recording) or resolve a slug to an entity without a keyword search. |
| [`sat-gob-mx/material`](../models/sat-gob-mx/material.md) | ~0.01 | sync | After `tramite`, `regimen`, `search` or a listing gives you an entity code. |
| [`sat-gob-mx/normatividad`](../models/sat-gob-mx/normatividad.md) | ~0.01 | sync | Find Mexican tax and trade regulatory documents, resolutions, and annexes from SAT by required fiscal year, with… |
| [`sat-gob-mx/offices`](../models/sat-gob-mx/offices.md) | ~0.01 | sync | Look up SAT service office addresses, coordinates, and facility details across Mexico. Filter directory results by… |
| [`sat-gob-mx/regimen`](../models/sat-gob-mx/regimen.md) | ~0.01 | sync | Read the official obligations and requirements for a regime such as RESICO, actividades empresariales y profesionales… |
| [`sat-gob-mx/search`](../models/sat-gob-mx/search.md) | ~0.01 | sync | Start here when you have a topic (IVA, CFDI, pagos, retenciones, RFC, fronteriza) and need the slug or entity of the… |

Page 38 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-37.md) · [Next page](api-39.md)
