# SandBase data APIs · `laws-lois-justice-gc-ca/get-provision` to `linktree/profile`

Page 28 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-27.md) · [Next page](api-29.md)

[Search all data APIs](https://sandbaseai.github.io/cli/catalog/#filters=type=api) · [Compare USD per call (1882 of 7680)](https://sandbaseai.github.io/cli/catalog/#filters=type=api&sort=call) · [Check free API quota](https://sandbaseai.github.io/cli/api-quota/) · [查询免费额度](https://sandbaseai.github.io/cli/zh/api-quota/)

Snapshot prices in USD. ~ marks a reference price. [Check current pricing](https://sandbaseai.github.io/cli/#inspect) before running a request.

[Browse by platform](../platforms/README.md) · [Search offline](../guides/offline-catalog.md)

| name | price (USD) | modes | description |
|---|---|---|---|
| [`laws-lois-justice-gc-ca/get-provision`](../models/laws-lois-justice-gc-ca/get-provision.md) | ~0.01 | sync | Quote or check what a federal provision says ('Criminal Code s. |
| [`laws-lois-justice-gc-ca/list-legislation`](../models/laws-lois-justice-gc-ca/list-legislation.md) | ~0.01 | sync | Find the code of an act or regulation by its title ('Criminal Code' is under C, kind acts) when you know the name but… |
| [`laws-lois-justice-gc-ca/list-versions`](../models/laws-lois-justice-gc-ca/list-versions.md) | ~0.01 | sync | Find which consolidation of a whole act or regulation applied on a date, or list its amendment history by version. |
| [`laws-lois-justice-gc-ca/search-legislation`](../models/laws-lois-justice-gc-ca/search-legislation.md) | ~0.01 | sync | Find which federal act or regulation, and which section, deals with a topic ('privacy commissioner delegation',… |
| [`lda/get-client`](../models/lda/get-client.md) | ~0.01 | sync | You have a client_id and need that client record and its registrant. |
| [`lda/get-contribution-report`](../models/lda/get-contribution-report.md) | ~0.01 | sync | You have an LD-203 report UUID or link and need its itemized contributions. |
| [`lda/get-filing`](../models/lda/get-filing.md) | ~0.01 | sync | You have a filing UUID or an lda.gov filing link and need its full contents. |
| [`lda/get-registrant`](../models/lda/get-registrant.md) | ~0.01 | sync | You have a registrant_id and need the registrant's record. |
| [`lda/search-clients`](../models/lda/search-clients.md) | ~0.01 | sync | Find which firms lobby for a company, or resolve a client to client_id values for search_filings. |
| [`lda/search-contributions`](../models/lda/search-contributions.md) | ~0.01 | sync | Which members of Congress a lobbyist or firm gave to, contributions to a campaign committee by registered lobbyists, a… |
| [`lda/search-filings`](../models/lda/search-filings.md) | ~0.01 | sync | Who lobbies for a company or on an issue, how much a client paid a firm in a year, which firms or lobbyists worked a… |
| [`lda/search-registrants`](../models/lda/search-registrants.md) | ~0.01 | sync | Resolve a lobbying firm or in-house organization to its registrant_id before searching filings or contributions. |
| [`learn-chatgpt/get-page`](../models/learn-chatgpt/get-page.md) | ~0.01 | sync | Get documentation pages as formatted Markdown with metadata and heading outlines by page slug or URL, with optional… |
| [`learn-chatgpt/list-changelog`](../models/learn-chatgpt/list-changelog.md) | ~0.01 | sync | To answer what changed in ChatGPT or Codex and when (model retirements, new features, app releases), with dates and… |
| [`learn-chatgpt/list-pages`](../models/learn-chatgpt/list-pages.md) | ~0.01 | sync | List and search ChatGPT and Codex documentation pages by group or keyword. Retrieve page titles, descriptions, slugs,… |
| [`learn-chatgpt/search-docs`](../models/learn-chatgpt/search-docs.md) | ~0.01 | sync | To find which ChatGPT or Codex page and section covers one topic (hooks, AGENTS.md, subagents, sandboxing, plugins,… |
| [`leboncoin/listing`](../models/leboncoin/listing.md) | ~0.004 | sync | Checking one listing found with search or pasted as a leboncoin.fr/ad/ URL: is it still online, and its price,… |
| [`leboncoin/search`](../models/leboncoin/search.md) | ~0.004 | sync | Finding second-hand goods, used cars, homes to buy or rent, commercial premises or businesses for sale in France,… |
| [`leginfo-legislature-ca/bill`](../models/leginfo-legislature-ca/bill.md) | ~0.01 | sync | You have a bill_id (from bill_search or the site) and need what the bill says. |
| [`leginfo-legislature-ca/bill-history`](../models/leginfo-legislature-ca/bill-history.md) | ~0.01 | sync | You have a bill_id and need the full procedural history rather than the last five actions bill_status returns. |
| [`leginfo-legislature-ca/bill-search`](../models/leginfo-legislature-ca/bill-search.md) | ~0.01 | sync | You need bills about a topic in a given session; take bill_id from a result into bill, bill_status, bill_history or… |
| [`leginfo-legislature-ca/bill-status`](../models/leginfo-legislature-ca/bill-status.md) | ~0.01 | sync | You have a bill_id and need where the bill is now, who carries it, and how it is classified. |
| [`leginfo-legislature-ca/bill-votes`](../models/leginfo-legislature-ca/bill-votes.md) | ~0.01 | sync | You have a bill_id and need who voted how. |
| [`leginfo-legislature-ca/code-article`](../models/leginfo-legislature-ca/code-article.md) | ~0.01 | sync | You have a hierarchy node from code_toc (or the hierarchy of a code_section) and need all sections under it. |
| [`leginfo-legislature-ca/code-section`](../models/leginfo-legislature-ca/code-section.md) | ~0.01 | sync | Get the text, legal hierarchy, enactment notes, and source URL for a California statute by providing a law code… |
| [`leginfo-legislature-ca/code-toc`](../models/leginfo-legislature-ca/code-toc.md) | ~0.01 | sync | You need to browse or enumerate a code, or find the article that holds a section range before calling code_article. |
| [`legislation-gov-au/get-title`](../models/legislation-gov-au/get-title.md) | ~0.002 | sync | Inspecting status, making date, series number, originating bill URI, and name/status history for a known Federal… |
| [`legislation-gov-au/list-versions`](../models/legislation-gov-au/list-versions.md) | ~0.002 | sync | Tracking point-in-time compilations, start/end dates, registration IDs, and amendment history for a specific Federal… |
| [`legislation-gov-au/search-titles`](../models/legislation-gov-au/search-titles.md) | ~0.002 | sync | Finding Australian Acts, legislative instruments, notifiable instruments, or gazettes by title or status. |
| [`legislation-gov-uk/get-contents`](../models/legislation-gov-uk/get-contents.md) | ~0.01 | sync | Get the table of contents and metadata for a UK statute by type, year, and number. Retrieve an ordered hierarchy of… |
| [`legislation-gov-uk/lookup-identifier`](../models/legislation-gov-uk/lookup-identifier.md) | ~0.01 | sync | When you have an exact or near-exact title and need the `type`/`year`/`number` key; use `search_legislation` for word… |
| [`legislation-gov-uk/search-legislation`](../models/legislation-gov-uk/search-legislation.md) | ~0.01 | sync | Start here to find the `type`/`year`/`number` of an Act or instrument by title or subject words before calling… |
| [`legistar/bodies`](../models/legistar/bodies.md) | ~0.01 | sync | The bodies a city tracks in Legistar: council, committees, planning and zoning boards, commissions and departments,… |
| [`legistar/legislation-detail`](../models/legistar/legislation-detail.md) | ~0.01 | sync | One legislative file by its numeric Legistar MatterId (matter_id from legislation_search, or the ID= parameter of a… |
| [`legistar/legislation-search`](../models/legistar/legislation-search.md) | ~0.01 | sync | Search a city's legislative files (ordinances, resolutions, council bills, rezonings, appointments) in its Legistar… |
| [`legistar/meeting-agenda`](../models/legistar/meeting-agenda.md) | ~0.01 | sync | Agenda items of one meeting by its numeric Legistar EventId (event_id from meetings, or the LEGID= parameter of a… |
| [`legistar/meetings`](../models/legistar/meetings.md) | ~0.01 | sync | Council, committee, planning and land-use board and commission meetings for a city: by date window, body id or body… |
| [`legistar/officials`](../models/legistar/officials.md) | ~0.01 | sync | Who holds office in a city's bodies: council members, committee and commission members and department heads from… |
| [`lego/deals`](../models/lego/deals.md) | ~0.01 | sync | Find discounted LEGO sets (Black Friday, holiday or everyday sales) and gift-with-buy offers. |
| [`lego/find-stores`](../models/lego/find-stores.md) | ~0.01 | sync | Check in-store availability of a product. |
| [`lego/list-category`](../models/lego/list-category.md) | ~0.01 | sync | Browse a theme or category without a keyword. |
| [`lego/product`](../models/lego/product.md) | ~0.01 | sync | Detail for a product found through search, suggest or list_category, or a pasted lego.com product URL. |
| [`lego/product-offers`](../models/lego/product-offers.md) | ~0.01 | sync | Check whether a specific set is on sale, until when, and which gifts come with it. |
| [`lego/reviews`](../models/lego/reviews.md) | ~0.01 | sync | Read what buyers say about a set found through search or product. |
| [`lego/search`](../models/lego/search.md) | ~0.01 | sync | Start here when you know a keyword or set number. |
| [`lego/store`](../models/lego/store.md) | ~0.01 | sync | Detail for a store from store_directory or find_stores. |
| [`lego/store-directory`](../models/lego/store-directory.md) | ~0.01 | sync | Enumerate stores or find a store's url_key by country; then call store for detail. |
| [`lego/store-event`](../models/lego/store-event.md) | ~0.01 | sync | Detail for an event from store_events or store.events. |
| [`lego/store-events`](../models/lego/store-events.md) | ~0.01 | sync | Discover what is happening at LEGO Stores (classes, exclusives, celebrations); pass url_key to store_event for dates,… |
| [`lego/suggest`](../models/lego/suggest.md) | ~0.01 | sync | Resolve a vague or partial name into search terms or a product slug before calling search or product. |
| [`lemmy/comment-detail`](../models/lemmy/comment-detail.md) | example: 0.001 | sync | Get metadata and content for a single Lemmy comment using its ID or link. Returns the comment text, vote scores, reply… |
| [`lemmy/comment-replies`](../models/lemmy/comment-replies.md) | example: 0.004791 | sync | Get a Lemmy comment and its nested replies up to eight levels deep using a comment ID or link. |
| [`lemmy/comments`](../models/lemmy/comments.md) | examples: 0.002084–0.04168 | sync | List comments from posts within a specified Lemmy community. It accepts a community name and optional parameters for… |
| [`lemmy/communities`](../models/lemmy/communities.md) | example: 0.006 | sync | List communities discovered or hosted by a Lemmy instance with engagement statistics and metadata. Filter by scope and… |
| [`lemmy/community`](../models/lemmy/community.md) | examples: 0.002084–0.02084 | sync | List posts from a specified Lemmy community with sorting and pagination options. Accepts community names or… |
| [`lemmy/community-detail`](../models/lemmy/community-detail.md) | example: 0.001 | sync | Look up metadata, membership stats, and moderation rosters for a specific Lemmy community using its handle and server… |
| [`lemmy/federated-instances`](../models/lemmy/federated-instances.md) | example: 0.012605 | sync | List the servers that a Lemmy instance links to or blocks, with filtering options for domain keywords. |
| [`lemmy/feed`](../models/lemmy/feed.md) | examples: 0.002084–0.01042 | sync | List posts from a Lemmy instance feed with options to filter by sort order and score time window. |
| [`lemmy/post-comments`](../models/lemmy/post-comments.md) | example: 0.004188 | sync | List comments on a specific Lemmy post, including replies, author profiles, and vote counts. Requires a post ID or… |
| [`lemmy/post-detail`](../models/lemmy/post-detail.md) | example: 0.001 | sync | Get detailed information about an individual Lemmy post, including vote counts, community data, author metadata, and… |
| [`lemmy/profile`](../models/lemmy/profile.md) | example: 0.001 | sync | Look up account metadata for a Lemmy user, including bio, activity counts, and recent posts and comments. Requires a… |
| [`lemmy/search`](../models/lemmy/search.md) | examples: 0.002084–0.02084 | sync | Search Lemmy posts across federated instances by keyword. Returns matching posts with engagement metrics, community… |
| [`lemmy/user-comments`](../models/lemmy/user-comments.md) | example: 0.004188 | sync | List comments submitted by a specified Lemmy user across federated communities. Takes a username with its server or a… |
| [`lemmy/user-posts`](../models/lemmy/user-posts.md) | example: 0.006 | sync | List submissions submitted by a specific Lemmy user across federated instances. Accepts a username or profile URL and… |
| [`lemon8/app/discover-banners`](../models/lemon8/app/discover-banners.md) | 0.001 / call | sync | Returns the current promotional and featured banners displayed on the Lemon8 discover page. Applications can use this… |
| [`lemon8/app/discover-tab`](../models/lemon8/app/discover-tab.md) | 0.001 / call | sync | Returns the main content featured on the Lemon8 discover tab. Retrieve trending recommendations and highlighted posts… |
| [`lemon8/app/discover-tab-information-tabs`](../models/lemon8/app/discover-tab-information-tabs.md) | 0.001 / call | sync | Returns the Editor's Picks and discover tab information from the Lemon8 mobile app. Use this endpoint to inspect… |
| [`lemon8/app/hot-search-keywords`](../models/lemon8/app/hot-search-keywords.md) | 0.001 / call | sync | Returns trending search keywords and topics currently popular on Lemon8. Call this endpoint to track real-time user… |
| [`lemon8/app/item-id`](../models/lemon8/app/item-id.md) | 0.001 / call | sync | Resolves a Lemon8 share URL into its canonical post ID. Accepts both long and short sharing links copied from the web… |
| [`lemon8/app/item-ids`](../models/lemon8/app/item-ids.md) | 0.001 / call | sync | Batch resolves Lemon8 post IDs from shared URLs. Accepts an array of share links and returns corresponding post IDs… |
| [`lemon8/app/post-comment-list`](../models/lemon8/app/post-comment-list.md) | 0.001 / call (free quota) | sync | Retrieves the list of comments for a specific Lemon8 post. Requires the post item ID, group ID, and media ID with… |
| [`lemon8/app/post-detail`](../models/lemon8/app/post-detail.md) | 0.001 / call | sync | Returns detailed information for a specified Lemon8 post using its unique post ID. Retrieve post metadata and content… |
| [`lemon8/app/search`](../models/lemon8/app/search.md) | 0.001 / call (free quota) | sync | Search Lemon8 posts and users by keyword: post titles, content, authors, images and engagement, with Top and other… |
| [`lemon8/app/topic-info`](../models/lemon8/app/topic-info.md) | 0.001 / call | sync | Returns detailed information and background visual assets for a specific Lemon8 topic using its unique forum identifier. |
| [`lemon8/app/topic-post-list`](../models/lemon8/app/topic-post-list.md) | 0.001 / call (free quota) | sync | Returns posts under a specific topic or hashtag on Lemon8. Requires the topic category ID, category parameter, and… |
| [`lemon8/app/user-follower-list`](../models/lemon8/app/user-follower-list.md) | 0.001 / call | sync | Returns the followers list for a specified Lemon8 user. Accepts a user identifier and an optional pagination cursor to… |
| [`lemon8/app/user-following-list`](../models/lemon8/app/user-following-list.md) | 0.001 / call | sync | Returns the list of accounts followed by a specified Lemon8 user. Accepts a user identifier and supports cursor-based… |
| [`lemon8/app/user-id`](../models/lemon8/app/user-id.md) | 0.001 / call | sync | Returns a Lemon8 user ID extracted from a user profile share link. Input supports long or short sharing URLs copied… |
| [`lemon8/app/user-ids`](../models/lemon8/app/user-ids.md) | 0.001 / call | sync | Resolves Lemon8 user identifiers in batch from shared profile links. Accepts an array of up to 10 share links per… |
| [`lemon8/app/user-profile`](../models/lemon8/app/user-profile.md) | 0.001 / call | sync | Returns profile information for a specified Lemon8 user. The query requires a unique user identifier. |
| [`letterboxd/browse-films`](../models/letterboxd/browse-films.md) | ~0.01 | sync | Discover films and collect many average ratings without a fixed URL list. |
| [`letterboxd/film`](../models/letterboxd/film.md) | ~0.01 | sync | Pass a Letterboxd film URL or boxd.it link (`url`), a slug (`slug`), a boxd.it id (`lid`), a TMDB id (`tmdb_id`) or an… |
| [`letterboxd/film-ratings`](../models/letterboxd/film-ratings.md) | ~0.01 | sync | Pass `film` as a slug (parasite-2019), a Letterboxd film URL or a boxd.it link. |
| [`letterboxd/list-entries`](../models/letterboxd/list-entries.md) | ~0.01 | sync | Pass a list `url` (as returned by lists[].url, /detail/ and /page/n/ suffixes tolerated) or `owner` + `slug`. |
| [`letterboxd/lists`](../models/letterboxd/lists.md) | ~0.01 | sync | Which curated lists a film appears in: pass `film` (slug, Letterboxd URL or boxd.it link), `tmdb_id` or `imdb_id`,… |
| [`letterboxd/ratings-bulk`](../models/letterboxd/ratings-bulk.md) | ~0.01 | sync | Bulk extraction of Letterboxd average ratings from a list of film URLs, boxd.it links or slugs. |
| [`letterboxd/review-comments`](../models/letterboxd/review-comments.md) | ~0.01 | sync | Pass `review_id` (the viewing id returned by reviews) or the review page `url`… |
| [`letterboxd/reviews`](../models/letterboxd/reviews.md) | ~0.01 | sync | What members think of a film, beyond the average: pass `film` (slug, Letterboxd URL or boxd.it link), `tmdb_id` or… |
| [`letterboxd/search-films`](../models/letterboxd/search-films.md) | ~0.01 | sync | Find the Letterboxd slug or URL for a title before calling film, film_ratings or ratings_bulk. |
| [`levels-fyi/company-benefits`](../models/levels-fyi/company-benefits.md) | 0.01 / call | async | Retrieve benefits and perks data for a specific company including benefit categories, descriptions, field values, and… |
| [`levels-fyi/company-overview`](../models/levels-fyi/company-overview.md) | 0.01 / call | async | Retrieve a company profile overview including full company details (name, description, industry, ticker, HQ location,… |
| [`levels-fyi/h1b-salaries`](../models/levels-fyi/h1b-salaries.md) | 0.01 / call | async | Retrieve paginated H-1B visa salary records for a given year, sorted by date descending. Each record includes company,… |
| [`levels-fyi/internship-salaries`](../models/levels-fyi/internship-salaries.md) | 0.01 / call | async | Retrieve internship salary data across all companies. Returns the full dataset including monthly and hourly pay,… |
| [`levels-fyi/job-families`](../models/levels-fyi/job-families.md) | 0.01 / call | async | Retrieve the full directory of job titles and families organized as a flat list. Each job family includes slug, name,… |
| [`levels-fyi/jobs`](../models/levels-fyi/jobs.md) | ~0.00085 | sync | Search Levels.fyi job listings by title or keyword and get each job with its salary range and estimated total… |
| [`levels-fyi/popular-companies`](../models/levels-fyi/popular-companies.md) | 0.01 / call | async | Retrieve a list of popular companies from the Levels.fyi directory with their slugs and salary page URLs. Returns… |
| [`levels-fyi/salary-summary-md`](../models/levels-fyi/salary-summary-md.md) | 0.01 / call | async | Retrieve an aggregate salary summary in Markdown format for a given company and optional job family. Includes median… |
| [`lever/facets`](../models/lever/facets.md) | ~0.002 | sync | Before filtering with `postings`, to learn which departments, teams and locations a company's board actually uses and… |
| [`lever/posting`](../models/lever/posting.md) | ~0.002 | sync | Fetch the complete text of a posting whose id came from `postings` or from a jobs.lever.co URL. |
| [`lever/postings`](../models/lever/postings.md) | ~0.002 | sync | Enumerate or filter a company's openings when you know its Lever board slug (the <company> in… |
| [`lgy-va/condos-get-condo`](../models/lgy-va/condos-get-condo.md) | ~0.01 | sync | Retrieve the full status, address, and review dates for a specific VA condo record when you already have its numeric ID. |
| [`lgy-va/condos-search-condos`](../models/lgy-va/condos-search-condos.md) | ~0.01 | sync | Find VA-approved or reviewed condominium developments in a US state or territory by name, city, county, or 6-character… |
| [`lgy-va/loan-limits-county-loan-limits`](../models/lgy-va/loan-limits-county-loan-limits.md) | ~0.001 | sync | Check VA home loan guaranty limits for a US state or county. |
| [`lgy-va/stations-list-stations`](../models/lgy-va/stations-list-stations.md) | ~0.001 | sync | Look up VA Regional Loan Center station numbers to filter condo or builder searches. |
| [`librivox/advanced-search`](../models/librivox/advanced-search.md) | ~0.01 | sync | Search by reader name or keyword, restrict to complete or in-progress projects, or search solo/group projects; use… |
| [`librivox/get-audiobook`](../models/librivox/get-audiobook.md) | ~0.01 | sync | After search_audiobooks (or with a known numeric project id) to get chapters, MP3 links and reader ids. |
| [`librivox/get-author`](../models/librivox/get-author.md) | ~0.01 | sync | Resolve an author id seen in a book record or a catalogue /author/{id} link, or find author ids by surname before… |
| [`librivox/list-reader-works`](../models/librivox/list-reader-works.md) | ~0.01 | sync | Given a reader id (from get_audiobook sections[].readers[].reader_id or a https://librivox.org/reader/{id} URL) to… |
| [`librivox/search-audiobooks`](../models/librivox/search-audiobooks.md) | ~0.01 | sync | Find audiobook ids and catalogue URLs by title, author or genre, or list recently catalogued projects; follow with… |
| [`linkedin/ad`](../models/linkedin/ad.md) | ~0.0012 | sync | Look up a single LinkedIn Ad Library ad by URL and get the advertiser, headline, creative text, format, CTA,… |
| [`linkedin/ads`](../models/linkedin/ads.md) | ~0.0331 | sync | Search the LinkedIn Ad Library by search URL and list the matching ads (advertiser, creative text, format). |
| [`linkedin/ads-search`](../models/linkedin/ads-search.md) | ~0.0012 | sync | Search the LinkedIn Ad Library by company or keyword and list matching ads (advertiser, headline, creative text,… |
| [`linkedin/article`](../models/linkedin/article.md) | ~0.00569 | sync | Read a public LinkedIn article or newsletter issue by URL, including its full body text, author, publication time, and… |
| [`linkedin/comment-reactions`](../models/linkedin/comment-reactions.md) | ~0.0026 | sync | List who reacted to a comment on a LinkedIn post - reactor name, profile URL, job title, and reaction type, 100 per… |
| [`linkedin/comment-replies`](../models/linkedin/comment-replies.md) | ~0.0026 | sync | List up to the 10 newest replies to a comment on a LinkedIn post - reply text, replier name/URL/job title, timestamps,… |
| [`linkedin/company`](../models/linkedin/company.md) | ~0.0011 | sync | Fetch a full LinkedIn company page by URL: name, description, industry, employee count and range, follower count,… |
| [`linkedin/company-employees`](../models/linkedin/company-employees.md) | ~0.006 | sync | List the employees of a LinkedIn company by name or company URL, with optional job-title filtering. |
| [`linkedin/company-jobs`](../models/linkedin/company-jobs.md) | 0.028571 / call | sync | Retrieve active job postings for specified LinkedIn companies using vanity names or numeric company IDs. Filter… |
| [`linkedin/company-posts`](../models/linkedin/company-posts.md) | ~0.0029 | sync | List a LinkedIn company page's recent posts by URL: full text, canonical link, publish date, author, engagement counts… |
| [`linkedin/company-posts-thin`](../models/linkedin/company-posts-thin.md) | ~0.0012 | sync | Post text and link only. No engagement counts, author details, media, or reaction breakdown - for those use… |
| [`linkedin/company-thin`](../models/linkedin/company-thin.md) | ~0.001 | sync | Basic company: name, description, employee count, industry, logo, website, tagline. No follower count, founded year,… |
| [`linkedin/followers`](../models/linkedin/followers.md) | example: 0.001 | sync | Look up the total follower count and profile metadata for a LinkedIn personal profile or company page using an account… |
| [`linkedin/group`](../models/linkedin/group.md) | ~0.0013 | sync | Fetch one LinkedIn group by URL or id: name, description, rules, member count, logo and cover image, creation date,… |
| [`linkedin/group-posts`](../models/linkedin/group-posts.md) | ~0.0026 | sync | List the posts in a LinkedIn group by group URL, newest first: full text, canonical link, publish date, author,… |
| [`linkedin/jobs`](../models/linkedin/jobs.md) | ~0.0195 | sync | Search LinkedIn job listings by title and location - full records with description, salary, applicant count,… |
| [`linkedin/jobs-thin`](../models/linkedin/jobs-thin.md) | ~0.00066 | sync | Cheap job index: title, company, location, posted date, URL. No description, salary, applicant counts, or seniority -… |
| [`linkedin/post`](../models/linkedin/post.md) | ~0.0008 | sync | Fetch a single LinkedIn post or article by URL (title, text, author, like and comment counts, publish date). |
| [`linkedin/post-comments`](../models/linkedin/post-comments.md) | ~0.0029 | sync | List comments on a LinkedIn post - full text, commenter name/URL/job title, timestamps, and engagement. |
| [`linkedin/post-reactions`](../models/linkedin/post-reactions.md) | ~0.0029 | sync | List who reacted to a LinkedIn post - reactor name, profile URL, job title, and reaction type. Lead-gen grade. |
| [`linkedin/post-transcript`](../models/linkedin/post-transcript.md) | ~0.0012 | sync | Get the spoken transcript of a LinkedIn video post by URL. |
| [`linkedin/profile-comments`](../models/linkedin/profile-comments.md) | ~0.0029 | sync | List the comments a LinkedIn member has left on other people's posts - the comment text, its permalink and timestamp,… |
| [`linkedin/profile-posts-full`](../models/linkedin/profile-posts-full.md) | ~0.005 | sync | Fetch recent public LinkedIn profile posts with enriched author, engagement, article, newsletter, media, annotation,… |
| [`linkedin/profile-posts-thin`](../models/linkedin/profile-posts-thin.md) | ~0.005 | sync | Fetch recent public LinkedIn profile posts with portable identity, author, engagement, article, image, video, and… |
| [`linkedin/profile-reactions`](../models/linkedin/profile-reactions.md) | ~0.0029 | sync | List the posts a LinkedIn member has reacted to - the reaction, its timestamp, and the full post it was made on with… |
| [`linkedin/search-companies`](../models/linkedin/search-companies.md) | ~0.005 | sync | Search LinkedIn companies by keyword with optional location filtering, returning normalized company records. |
| [`linkedin/search-groups`](../models/linkedin/search-groups.md) | ~0.0013 | sync | Search LinkedIn groups by keyword, 10 per page: group name, URL, member count, summary, and logo. |
| [`linkedin/search-leads`](../models/linkedin/search-leads.md) | ~0.07 | sync | LinkedIn lead search with Sales Navigator's search and filters: one call returns a page of up to 25 people matching a… |
| [`linkedin/search-posts`](../models/linkedin/search-posts.md) | ~0.0012 | sync | Search public LinkedIn posts by keyword (text, link, publish date). Results come from search-engine matches over… |
| [`linkedin/search-posts-full`](../models/linkedin/search-posts-full.md) | ~0.004 | sync | Search public LinkedIn posts with rich author, engagement, attachment, and poll details. |
| [`linkedin/search-profiles`](../models/linkedin/search-profiles.md) | ~0.198 | sync | Search LinkedIn profiles by keyword with optional location and job-title filters. Each match returns a full profile… |
| [`linkedin/search-profiles-thin`](../models/linkedin/search-profiles-thin.md) | ~0.036 | sync | Cheap people search: name/handle, headline, VANITY profile URL, location. No full profile or email - for full profiles… |
| [`linkedin/user-detail`](../models/linkedin/user-detail.md) | 0.028571 / call | sync | Get a LinkedIn profile by username, including documented core profile fields such as name and headline. Use it to… |
| [`linkedin/web-v2/company-posts`](../models/linkedin/web-v2/company-posts.md) | 0.05 / call | sync | Returns posts from a LinkedIn organization page using the company URL. Supports ordering by top or recent posts and… |
| [`linkedin/web-v2/company-profile`](../models/linkedin/web-v2/company-profile.md) | 0.008 / call | sync | Returns LinkedIn company profile details, including affiliated organizations, using a direct company page URL. |
| [`linkedin/web-v2/job-detail`](../models/linkedin/web-v2/job-detail.md) | 0.05 / call | sync | Returns detailed information for a specific LinkedIn job posting via its URL. Allows optional inclusion of required… |
| [`linkedin/web-v2/post-comments`](../models/linkedin/web-v2/post-comments.md) | 0.05 / call | sync | Returns comments for a specific LinkedIn post using its activity URN. Supports filtering by share URN, sorting by… |
| [`linkedin/web-v2/post-detail`](../models/linkedin/web-v2/post-detail.md) | 0.008 / call | sync | Returns content and metadata for a LinkedIn post or article using its web address. Works with both standard post and… |
| [`linkedin/web-v2/user-posts`](../models/linkedin/web-v2/user-posts.md) | 0.05 / call | sync | Retrieves a member's posts, commented posts, or reacted posts using their profile URL. Supports filtering by activity… |
| [`linkedin/web-v2/user-profile`](../models/linkedin/web-v2/user-profile.md) | 0.008 / call | sync | Retrieves public profile details for a LinkedIn member. Input the full profile link to look up member information. |
| [`linktree/profile`](../models/linktree/profile.md) | ~0.0011 | sync | Get a public Linktree page by URL: title, bio, picture, contact email, linked social accounts, and every link card… |

Page 28 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-27.md) · [Next page](api-29.md)
