# SandBase data APIs · `tiktok/creator/video-analytics-summary` to `trademarks-ipo-gov-uk/search-owners`

Page 44 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-43.md) · [Next page](api-45.md)

[Search all data APIs](https://sandbaseai.github.io/cli/catalog/#filters=type=api) · [Compare USD per call (1882 of 7680)](https://sandbaseai.github.io/cli/catalog/#filters=type=api&sort=call) · [Check free API quota](https://sandbaseai.github.io/cli/api-quota/) · [查询免费额度](https://sandbaseai.github.io/cli/zh/api-quota/)

Snapshot prices in USD. ~ marks a reference price. [Check current pricing](https://sandbaseai.github.io/cli/#inspect) before running a request.

[Browse by platform](../platforms/README.md) · [Search offline](../guides/offline-catalog.md)

| name | price (USD) | modes | description |
|---|---|---|---|
| [`tiktok/creator/video-analytics-summary`](../models/tiktok/creator/video-analytics-summary.md) | 0.001 / call | sync | Returns a video performance overview for a TikTok Shop creator account over a time range. Provides metrics including… |
| [`tiktok/creator/video-associated-product-list`](../models/tiktok/creator/video-associated-product-list.md) | 0.001 / call | sync | Returns products tied to specified TikTok Shop videos along with promotional performance metrics. Filter results by… |
| [`tiktok/creator/video-audience-stats`](../models/tiktok/creator/video-audience-stats.md) | 0.001 / call | sync | Returns audience profile statistics for a TikTok video by ID, covering gender, age, and regional breakdowns. Supports… |
| [`tiktok/creator/video-detailed-stats`](../models/tiktok/creator/video-detailed-stats.md) | 0.001 / call | sync | Returns segmented performance statistics for a TikTok video, including follower growth, completion rates, and… |
| [`tiktok/creator/video-list-analytics`](../models/tiktok/creator/video-list-analytics.md) | 0.001 / call | sync | Returns video records and performance metrics for a TikTok Shop creator within a specific date range. Supports… |
| [`tiktok/creator/video-to-product-stats`](../models/tiktok/creator/video-to-product-stats.md) | 0.001 / call | sync | Returns promotional metrics linking a TikTok video to a specific product, including views, clicks, orders, and revenue… |
| [`tiktok/discover`](../models/tiktok/discover.md) | 0.01 / call | sync | Search and retrieve video listings from TikTok Discover topic pages using keyword queries. Returns engagement metrics,… |
| [`tiktok/followers`](../models/tiktok/followers.md) | ~0.0008 | sync | List the followers of a TikTok account by username, returning each follower's profile basics. |
| [`tiktok/following`](../models/tiktok/following.md) | ~0.0008 | sync | List the accounts a TikTok user follows (handle, display name, follower count, bio) by username. |
| [`tiktok/hashtag-videos`](../models/tiktok/hashtag-videos.md) | ~0.0012 | sync | List recent TikTok videos for a hashtag (creator, caption, views, likes, shares). |
| [`tiktok/live`](../models/tiktok/live.md) | ~0.0012 | sync | Check whether a TikTok creator is live and get the current live room (title, viewers, start time) by handle. |
| [`tiktok/photos`](../models/tiktok/photos.md) | ~0.0012 | sync | Get every image in a TikTok photo-mode (slideshow) post by URL, in order, with pixel dimensions and both the clean and… |
| [`tiktok/post-comment`](../models/tiktok/post-comment.md) | 0.014286 / call | sync | Get comments for a TikTok post with cursor pagination. Use it to review audience discussion, continue through comment… |
| [`tiktok/post-detail`](../models/tiktok/post-detail.md) | 0.014286 / call | sync | Get details for a TikTok post identified by its post ID. Use it to look up a known TikTok video before content review,… |
| [`tiktok/post-sub-comment`](../models/tiktok/post-sub-comment.md) | 0.014286 / call | sync | Get replies to a specific comment on a TikTok post with cursor pagination. Use it to inspect threaded discussions and… |
| [`tiktok/profile-region`](../models/tiktok/profile-region.md) | ~0.0012 | sync | Resolve the home region (country) of a TikTok creator by handle. |
| [`tiktok/search-hashtag`](../models/tiktok/search-hashtag.md) | ~0.0012 | sync | Search TikTok by hashtag and get matching videos (caption, views, likes, comments, shares) as normalized JSON. |
| [`tiktok/search-post`](../models/tiktok/search-post.md) | 0.014286 / call | sync | Search TikTok posts by keyword with offset pagination plus sorting, publish-time, and region controls. Use it to… |
| [`tiktok/shop-web/product-detail`](../models/tiktok/shop-web/product-detail.md) | 0.001 / call | sync | Retrieves full product details and page component information from TikTok Shop by product ID. Supports regional… |
| [`tiktok/shop-web/product-detail-v2`](../models/tiktok/shop-web/product-detail-v2.md) | 0.001 / call (free quota) | sync | Returns basic product details from TikTok Shop for a specified item. Query by product identifier with optional region… |
| [`tiktok/shop-web/product-detail-v3`](../models/tiktok/shop-web/product-detail-v3.md) | 0.001 / call | sync | Returns comprehensive TikTok Shop product data including shop information, videos, and recommendations for a given… |
| [`tiktok/shop-web/product-id-by-share-link`](../models/tiktok/shop-web/product-id-by-share-link.md) | 0.001 / call (free quota) | sync | Returns the TikTok Shop product identifier extracted from a provided product share link. Takes a required share URL to… |
| [`tiktok/shop-web/product-reviews-v2`](../models/tiktok/shop-web/product-reviews-v2.md) | 0.001 / call | sync | Get TikTok Shop product reviews by product ID: rating, review text, SKU, reviewer country and time, with star filters,… |
| [`tiktok/shop-web/products-category-list`](../models/tiktok/shop-web/products-category-list.md) | 0.001 / call | sync | Returns the available product categories for TikTok Shop across supported regional marketplaces. Allows filtering the… |
| [`tiktok/shop-web/search-products-list`](../models/tiktok/shop-web/search-products-list.md) | 0.001 / call (free quota) | sync | Searches TikTok Shop listings matching a keyword query and returns product details, seller profiles, ratings, and… |
| [`tiktok/shop-web/search-products-list-v2`](../models/tiktok/shop-web/search-products-list-v2.md) | 0.001 / call (free quota) | sync | Returns search results for items listed on TikTok Shop by keyword, including ratings, seller details, and sales volume… |
| [`tiktok/shop-web/search-word-suggestion-v2`](../models/tiktok/shop-web/search-word-suggestion-v2.md) | 0.001 / call | sync | Returns e-commerce search keyword suggestions based on an input query. Supports filtering by target region and… |
| [`tiktok/shop-web/seller-products-list`](../models/tiktok/shop-web/seller-products-list.md) | 0.001 / call | sync | Returns product listings and SKU details for a designated TikTok Shop merchant. Filter items by seller ID, target… |
| [`tiktok/shop-web/seller-products-list-v2`](../models/tiktok/shop-web/seller-products-list-v2.md) | 0.001 / call | sync | Returns a streamlined product list with SKU details and catalog information from TikTok Shop. Filter listings by… |
| [`tiktok/shop-web/shop-id-by-share-link`](../models/tiktok/shop-web/shop-id-by-share-link.md) | 0.001 / call | sync | Resolves a TikTok Shop share URL into its corresponding store identifiers. Returns the numeric shop ID and internal… |
| [`tiktok/shop/search-products`](../models/tiktok/shop/search-products.md) | 0.014286 / call | sync | Search TikTok Shop products by keyword within a selected region, with offset and page-token pagination. Use it to… |
| [`tiktok/song`](../models/tiktok/song.md) | ~0.0006 | sync | Fetch details for a TikTok song or sound (title, author, duration, cover art, and how many videos use it). |
| [`tiktok/song-videos`](../models/tiktok/song-videos.md) | ~0.0006 | sync | List TikTok videos that use a given song or sound (with descriptions, authors, and engagement stats). |
| [`tiktok/top-ads-search`](../models/tiktok/top-ads-search.md) | ~0.0012 | sync | Search TikTok Creative Center top video ads by keyword, with campaign objective, performance percentile, and… |
| [`tiktok/trending-feed`](../models/tiktok/trending-feed.md) | ~0.0008 | sync | Sample TikTok's For You feed as served to a viewer in one country (caption, views, likes, comments, author). Returns a… |
| [`tiktok/trending-hashtags`](../models/tiktok/trending-hashtags.md) | ~0.0012 | sync | Rank TikTok's trending hashtags for one country and industry, with each hashtag's daily popularity curve, post count,… |
| [`tiktok/trending-hashtags-history`](../models/tiktok/trending-hashtags-history.md) | example: 0.001209 | sync | Retrieve historical snapshots of trending TikTok hashtags across countries, industries, and custom date ranges. |
| [`tiktok/user-post`](../models/tiktok/user-post.md) | 0.014286 / call | sync | Get posts published by a TikTok user identified by secUid, with cursor pagination and latest or popular sorting. Use… |
| [`tiktok/user-stories`](../models/tiktok/user-stories.md) | ~0.0011 | sync | Get active public stories and engagement metrics for a TikTok user by handle. |
| [`tiktok/video`](../models/tiktok/video.md) | ~0.0004 | sync | Fetch a single TikTok video by URL with its caption and engagement counts (views, likes, comments, shares, saves). |
| [`tiktok/video-download`](../models/tiktok/video-download.md) | ~0.0008 | sync | Get the playable media files behind a TikTok video URL: the clean no-watermark MP4, the watermarked one TikTok's own… |
| [`tiktok/video-transcript`](../models/tiktok/video-transcript.md) | ~0.0011 | sync | Fetch the caption track TikTok itself published for a video, as TikTok wrote it. It is the cheapest way to get the… |
| [`tiktok/video-transcript-full`](../models/tiktok/video-transcript-full.md) | ~0.0085 | sync | Transcribe the spoken audio of a TikTok video with speech-to-text: timed sentence-level segments, speaker labels,… |
| [`tiktok/web/all-aweme-id`](../models/tiktok/web/all-aweme-id.md) | 0.001 / call | sync | Resolves and extracts TikTok video IDs from a list of video URLs. Takes a list of video links to return corresponding… |
| [`tiktok/web/all-sec-user-id`](../models/tiktok/web/all-sec-user-id.md) | 0.001 / call | sync | Returns a list of sec_user_id identifiers corresponding to TikTok user profile URLs. Provide an array of user homepage… |
| [`tiktok/web/all-unique-id`](../models/tiktok/web/all-unique-id.md) | 0.001 / call | sync | Resolves a batch of TikTok user homepage links to retrieve their corresponding unique identifiers. Accepts a list of… |
| [`tiktok/web/aweme-id`](../models/tiktok/web/aweme-id.md) | 0.001 / call | sync | Extracts and returns the unique single video ID from a provided TikTok video link. Enables quick identification of… |
| [`tiktok/web/batch-check-live-alive`](../models/tiktok/web/batch-check-live-alive.md) | 0.05 / call | sync | Checks whether multiple TikTok broadcast rooms are currently active. Accepts a comma-separated list of room… |
| [`tiktok/web/check-live-alive`](../models/tiktok/web/check-live-alive.md) | 0.002 / call | sync | Checks the active broadcast state of a specified TikTok room. Returns room identifier data and a boolean flag… |
| [`tiktok/web/decrypt-str-data`](../models/tiktok/web/decrypt-str-data.md) | 0.001 / call | sync | Decrypts encrypted strData captured from TikTok web network traffic. Pass the captured string to reveal the underlying… |
| [`tiktok/web/device-register`](../models/tiktok/web/device-register.md) | 0.002 / call | sync | Registers a virtual client session to generate a device ID and guest cookie for TikTok Web requests. Returns device… |
| [`tiktok/web/encrypt-str-data`](../models/tiktok/web/encrypt-str-data.md) | 0.001 / call | sync | Encrypts raw fingerprint string data for TikTok web requests. Takes a stringified JSON fingerprint payload via the… |
| [`tiktok/web/explore-post`](../models/tiktok/web/explore-post.md) | 0.001 / call | sync | Returns explore feed posts from TikTok Web, filtered by video category and page count, along with author metrics and… |
| [`tiktok/web/general-search`](../models/tiktok/web/general-search.md) | 0.001 / call | sync | Returns general TikTok search results matching a specified keyword. Supports pagination through offset and search ID… |
| [`tiktok/web/generate-fingerprint`](../models/tiktok/web/generate-fingerprint.md) | 0.001 / call | sync | Returns browser fingerprint configurations for web requests. Allows tailoring the profile based on an optional browser… |
| [`tiktok/web/generate-hashed-id`](../models/tiktok/web/generate-hashed-id.md) | 0.001 / call | sync | Calculates a hashed identifier for TikTok Web based on a provided email address. This endpoint takes an email input… |
| [`tiktok/web/generate-real-ms-token`](../models/tiktok/web/generate-real-ms-token.md) | 0.001 / call | sync | Produces a real msToken for TikTok web requests. Accepts optional configuration parameters including browser type and… |
| [`tiktok/web/generate-ttwid`](../models/tiktok/web/generate-ttwid.md) | 0.001 / call | sync | Returns a valid TikTok ttwid cookie value for web session handling. Accepts an optional user_agent string to match… |
| [`tiktok/web/generate-webid`](../models/tiktok/web/generate-webid.md) | 0.001 / call | sync | Returns a TikTok web_id value for web session handling. Accepts optional parameters including url, app_id, referer,… |
| [`tiktok/web/generate-wss-xb-signature`](../models/tiktok/web/generate-wss-xb-signature.md) | 0.001 / call | sync | Generates the X-Bogus signature required for TikTok WebSocket connections. Accepts an optional custom browser… |
| [`tiktok/web/generate-x-mssdk-info`](../models/tiktok/web/generate-x-mssdk-info.md) | 0.002 / call | sync | Generates X-Mssdk-Info and X-Mssdk-RC values for TikTok Web authentication scenarios, accepting an optional user agent… |
| [`tiktok/web/generate-xbogus`](../models/tiktok/web/generate-xbogus.md) | 0.001 / call | sync | Returns a signed TikTok Web request URL containing the required X-Bogus token. The endpoint takes an unsigned target… |
| [`tiktok/web/generate-xgnarly`](../models/tiktok/web/generate-xgnarly.md) | 0.002 / call | sync | Returns generated X-Gnarly signature values for TikTok web requests based on a target endpoint URL and optional… |
| [`tiktok/web/generate-xgnarly-and-xbogus`](../models/tiktok/web/generate-xgnarly-and-xbogus.md) | 0.005 / call | sync | Generates X-Gnarly and X-Bogus signature tokens for TikTok web requests using a target endpoint URL and optional… |
| [`tiktok/web/gift-name-by-id`](../models/tiktok/web/gift-name-by-id.md) | 0.001 / call | sync | Returns the gift name associated with a specific TikTok gift identifier. Look up gift metadata using the required gift… |
| [`tiktok/web/gift-names-by-ids`](../models/tiktok/web/gift-names-by-ids.md) | 0.025 / call | sync | Returns gift names for a batch of TikTok gift identifiers. Provide a list of gift IDs to look up their corresponding… |
| [`tiktok/web/home-feed`](../models/tiktok/web/home-feed.md) | 0.001 / call | sync | Returns recommended video items and metadata from the TikTok web home feed. Supports filtering by target region code… |
| [`tiktok/web/live-data`](../models/tiktok/web/live-data.md) | 0.001 / call | sync | Returns information about a TikTok stream room using a broadcast link. Supports retrieving details for offline stream… |
| [`tiktok/web/live-gift-list`](../models/tiktok/web/live-gift-list.md) | 0.025 / call | sync | Returns the catalog of gifts available in a TikTok broadcast, including gift identifiers, names, and diamond values.… |
| [`tiktok/web/live-im-fetch`](../models/tiktok/web/live-im-fetch.md) | 0.001 / call | sync | Retrieves real-time danmaku and chat messages from a TikTok broadcast room. Requires a room ID and supports both… |
| [`tiktok/web/live-recommend`](../models/tiktok/web/live-recommend.md) | 0.001 / call | sync | Returns recommended livestreams from the TikTok homepage for a specified category tag. Requires selecting a category… |
| [`tiktok/web/live-recommend-tabs`](../models/tiktok/web/live-recommend-tabs.md) | 0.001 / call | sync | Returns available recommendation tabs and category tags for TikTok broadcast homepages. Supports pagination via a log… |
| [`tiktok/web/live-room`](../models/tiktok/web/live-room.md) | 0.0015 / call | sync | Returns danmaku and chat messages from a TikTok livestream room based on the provided room URL and message type. |
| [`tiktok/web/live-room-id`](../models/tiktok/web/live-room-id.md) | 0.001 / call (free quota) | sync | Resolves a TikTok stream room ID from a given room URL. Supports both standard profile stream URLs and shortened links… |
| [`tiktok/web/post-ai-article`](../models/tiktok/web/post-ai-article.md) | 0.001 / call | sync | Get AI-generated article of a single video on TikTok. Returns the platform data as structured JSON. |
| [`tiktok/web/post-comment`](../models/tiktok/web/post-comment.md) | 0.001 / call | sync | Returns user comments for a specific TikTok video using its video ID. Supports cursor-based pagination and optional… |
| [`tiktok/web/post-detail`](../models/tiktok/web/post-detail.md) | 0.001 / call (free quota) | sync | Returns detailed data for a single TikTok video using its item ID. Supports filtering by region code to view localized… |
| [`tiktok/web/post-detail-v2`](../models/tiktok/web/post-detail-v2.md) | 0.001 / call | sync | Returns detailed data for a specific TikTok video by ID. Supports filtering content by region code such as US, GB, JP,… |
| [`tiktok/web/search-keyword-suggest`](../models/tiktok/web/search-keyword-suggest.md) | 0.001 / call | sync | Returns autocomplete and related search suggestions for a given query term on TikTok Web. Use this to discover… |
| [`tiktok/web/search-live`](../models/tiktok/web/search-live.md) | 0.001 / call | sync | Searches active TikTok web broadcasts matching a specified keyword. Returns stream details with pagination controls… |
| [`tiktok/web/search-photo`](../models/tiktok/web/search-photo.md) | 0.001 / call (free quota) | sync | Searches TikTok photo posts matching a query keyword. Returns post details, author statistics, music metadata, and… |
| [`tiktok/web/sec-user-id`](../models/tiktok/web/sec-user-id.md) | 0.001 / call | sync | Returns the internal TikTok sec_user_id string for a specified user homepage URL. This identifier serves as a key… |
| [`tiktok/web/tag-detail`](../models/tiktok/web/tag-detail.md) | 0.001 / call | sync | Retrieves detail information for a specified TikTok hashtag via the web platform based on the provided tag name… |
| [`tiktok/web/tag-post`](../models/tiktok/web/tag-post.md) | 0.001 / call | sync | Returns a list of TikTok videos associated with a specific tag or challenge ID. Supports pagination using cursor and… |
| [`tiktok/web/trending-searchwords`](../models/tiktok/web/trending-searchwords.md) | 0.001 / call | sync | Returns daily trending search terms and keywords from TikTok Web. Use this endpoint to monitor popular search queries… |
| [`tiktok/web/unique-id`](../models/tiktok/web/unique-id.md) | 0.001 / call | sync | Returns the unique ID for a TikTok account from a provided profile link. Useful for converting public user URLs into… |
| [`tiktok/web/user-fans`](../models/tiktok/web/user-fans.md) | 0.001 / call | sync | Returns a list of followers for a specified TikTok profile along with follower account stats. Supports pagination… |
| [`tiktok/web/user-id`](../models/tiktok/web/user-id.md) | 0.001 / call | sync | Resolves a TikTok profile URL to extract and return the corresponding user ID. Input the profile homepage link to… |
| [`tiktok/web/user-like`](../models/tiktok/web/user-like.md) | 0.001 / call | sync | Returns a list of videos liked by a specific TikTok profile based on their secUid. Supports pagination via cursor… |
| [`tiktok/web/user-live-detail`](../models/tiktok/web/user-live-detail.md) | 0.001 / call | sync | Returns current broadcast information for a TikTok user based on their unique handle. Provides stream quality options… |
| [`tiktok/web/user-mix`](../models/tiktok/web/user-mix.md) | 0.001 / call | sync | Returns videos compiled inside a specific TikTok user mix or playlist. Supports pagination through cursor and count… |
| [`tiktok/web/user-play-list`](../models/tiktok/web/user-play-list.md) | 0.001 / call | sync | Returns the public playlists or mixes associated with a TikTok user using their secure user ID. Includes playlist… |
| [`tiktok/web/user-post`](../models/tiktok/web/user-post.md) | 0.001 / call (free quota) | sync | Returns a list of posts from a specific TikTok user using their `secUid`, including video details, author metrics, and… |
| [`tiktok/web/user-profile`](../models/tiktok/web/user-profile.md) | 0.001 / call (free quota) | sync | Returns public profile information for a specified TikTok user. Look up accounts by providing either the unique handle… |
| [`tiktok/web/user-repost`](../models/tiktok/web/user-repost.md) | 0.001 / call (free quota) | sync | Returns a list of reposted videos for a specified TikTok profile. Results include video metadata, author statistics,… |
| [`tiktok/web/web-guest-cookie`](../models/tiktok/web/web-guest-cookie.md) | 0.002 / call | sync | Returns guest session cookies for TikTok Web based on a specified browser user agent string. Helps maintain session… |
| [`tipranks/get-price-history`](../models/tipranks/get-price-history.md) | ~0.01 | sync | Chart or compute returns for a stock or ETF over a recent window. |
| [`tipranks/get-stock`](../models/tipranks/get-stock.md) | ~0.01 | sync | Answer what analysts think of a stock: rating, price target, Smart Score. |
| [`tipranks/search-stocks`](../models/tipranks/search-stocks.md) | ~0.01 | sync | Resolve a company name to its TipRanks ticker before get_stock, or find a non-US listing such as GB:0LQQ. |
| [`tjba-jus-br/get-decision`](../models/tjba-jus-br/get-decision.md) | ~0.002 | sync | Reading the complete text of a specific Bahia State Court of Justice ruling once you have its CNJ case number. |
| [`tjba-jus-br/list-filters`](../models/tjba-jus-br/list-filters.md) | ~0.001 | sync | Looking up chamber_ids, class_ids, or rapporteur_ids before filtering TJBA jurisprudence searches. |
| [`tjba-jus-br/list-news`](../models/tjba-jus-br/list-news.md) | ~0.002 | sync | Monitoring recent Bahia State Court of Justice news, rulings highlights, and institutional press releases. |
| [`tjba-jus-br/search-decisions`](../models/tjba-jus-br/search-decisions.md) | ~0.002 | sync | Finding Bahia State Court of Justice precedents, rulings, and case numbers before reading full decision text with… |
| [`tjpr-jus-br/get-process-decisions`](../models/tjpr-jus-br/get-process-decisions.md) | ~0.002 | sync | Looking up published TJPR acordaos and decisions for a known Parana court case number. |
| [`tjpr-jus-br/search-jurisprudencia`](../models/tjpr-jus-br/search-jurisprudencia.md) | ~0.002 | sync | Searching Parana state court (TJPR) case law, ementas, rapporteurs, chambers, and judgment dates by keyword. |
| [`tmdb/get-credits`](../models/tmdb/get-credits.md) | ~0.01 | sync | Who is in a film or show and who made it, beyond the top-billed strip get_title returns. |
| [`tmdb/get-person`](../models/tmdb/get-person.md) | ~0.01 | sync | Who someone is and what they have been in or worked on. |
| [`tmdb/get-release-dates`](../models/tmdb/get-release-dates.md) | ~0.01 | sync | Is a film out yet, where and when it was or will be released, and with which rating. |
| [`tmdb/get-season`](../models/tmdb/get-season.md) | ~0.01 | sync | Episode list and air dates of a season; is a new episode out yet. |
| [`tmdb/get-title`](../models/tmdb/get-title.md) | ~0.01 | sync | Details of a known movie or show: when it came out, what it is about, who is in it, how it is rated, and whether TMDB… |
| [`tmdb/get-watch-providers`](../models/tmdb/get-watch-providers.md) | ~0.01 | sync | Streaming availability: where to stream, rent or buy a title in a given country (ISO 3166-1 alpha-2, default US). |
| [`tmdb/search`](../models/tmdb/search.md) | ~0.01 | sync | Resolve a title or person name to a TMDB id and media type before calling get_title, get_credits, get_watch_providers,… |
| [`todaytix/locations`](../models/todaytix/locations.md) | ~0.01 | sync | First hop of discovery: resolve a city name to a TodayTix location id, timezone and currency. |
| [`todaytix/search-shows`](../models/todaytix/search-shows.md) | ~0.01 | sync | Find shows by city, keyword or date, then pass a show id to show or showtimes. |
| [`todaytix/show`](../models/todaytix/show.md) | ~0.01 | sync | Detail for a show id from search_shows, or for a pasted todaytix.com show URL. |
| [`todaytix/showtimes`](../models/todaytix/showtimes.md) | ~0.01 | sync | Availability and prices per performance for a show id; filter by date window to keep pages small. |
| [`todaytix/venue`](../models/todaytix/venue.md) | ~0.01 | sync | Where a show plays: pass venue.slug from a show card, or a todaytix.com venue URL. |
| [`tokopedia/categories`](../models/tokopedia/categories.md) | example: 0.0045 | sync | List Tokopedia top-level and second-level product categories, optionally filtered by keyword or parent category… |
| [`tokopedia/category-products`](../models/tokopedia/category-products.md) | example: 0.007188 | sync | List products in a Tokopedia category with options to filter by price, condition, store tier, and rating. |
| [`tokopedia/deals`](../models/tokopedia/deals.md) | example: 0.007188 | sync | List discounted products and active promotions from Tokopedia's daily deals showcase by category. |
| [`tokopedia/product-detail`](../models/tokopedia/product-detail.md) | example: 0.001 | sync | Look up full product data from a Tokopedia product URL, including pricing, description text, stock, review metrics,… |
| [`tokopedia/product-rating-summary`](../models/tokopedia/product-rating-summary.md) | example: 0.004041 | sync | Get aggregate rating scores and review distributions for a Tokopedia item using its product identifier. The response… |
| [`tokopedia/related-products`](../models/tokopedia/related-products.md) | example: 0.004313 | sync | Retrieve recommended and similar items displayed on a Tokopedia product listing using a product ID. |
| [`tokopedia/reviews`](../models/tokopedia/reviews.md) | example: 0.007791 | sync | List buyer reviews, rating scores, review media, and variant tags for a Tokopedia listing using its product ID. |
| [`tokopedia/search`](../models/tokopedia/search.md) | example: 0.013188 | sync | Search for products on Tokopedia by keyword with price filters and sorting options. |
| [`tokopedia/search-suggestions`](../models/tokopedia/search-suggestions.md) | example: 0.0045 | sync | Get autocomplete search suggestions, categories, and store recommendations matching a partial search query on Tokopedia. |
| [`tokopedia/shop-info`](../models/tokopedia/shop-info.md) | example: 0.002146 | sync | Retrieve profile details, follower counts, verification badges, and listing counts for a Tokopedia merchant using a… |
| [`tokopedia/shop-products`](../models/tokopedia/shop-products.md) | example: 0.013188 | sync | List products on sale from a Tokopedia merchant store with pricing, ratings, and platform sales counts. Filter by… |
| [`tokopedia/shop-rating-summary`](../models/tokopedia/shop-rating-summary.md) | example: 0.002146 | sync | Look up the rating score, total review counts, and star-level distribution for a Tokopedia store using its domain,… |
| [`tokopedia/shop-reviews`](../models/tokopedia/shop-reviews.md) | example: 0.006478 | sync | List customer reviews across all products sold by a Tokopedia store, with optional filters for ratings, topics, and… |
| [`tokopedia/shop-search`](../models/tokopedia/shop-search.md) | example: 0.003583 | sync | Search Tokopedia stores by keyword to retrieve merchant metadata, verification badges, locations, and catalog preview… |
| [`tokopedia/shop-showcases`](../models/tokopedia/shop-showcases.md) | example: 0.0045 | sync | List product shelves and showcases configured by a Tokopedia store using its domain, URL, or store ID. |
| [`tokopedia/trending-keywords`](../models/tokopedia/trending-keywords.md) | example: 0.0045 | sync | List current trending search terms on Tokopedia in rank order with associated search URLs and image links. Takes no… |
| [`tokopedia/variants`](../models/tokopedia/variants.md) | example: 0.001 | sync | Get variant groups, SKU inventory levels, and pricing details for a specific Tokopedia item using its product ID. |
| [`toutiao/app/article-info`](../models/toutiao/app/article-info.md) | 0.001 / call | sync | Returns details and interface settings for a specified Toutiao post. Provide the post ID to inspect article properties… |
| [`toutiao/app/comments`](../models/toutiao/app/comments.md) | 0.001 / call | sync | Returns user comments and interaction metrics for a specific Toutiao post. Results can be paginated through comment… |
| [`toutiao/app/user-id`](../models/toutiao/app/user-id.md) | 0.001 / call | sync | Resolves a Toutiao user profile URL into numeric and secure user identifiers. Returns the user ID and sec_user_id… |
| [`toutiao/app/user-info`](../models/toutiao/app/user-info.md) | 0.001 / call (free quota) | sync | Get a Toutiao (Jinri Toutiao) user profile by user ID: name, bio, avatar, follower, following and like counts, and… |
| [`toutiao/app/video-info`](../models/toutiao/app/video-info.md) | 0.001 / call (free quota) | sync | Returns detailed information for a specified Toutiao video using its post identifier. Useful for retrieving metadata… |
| [`toutiao/comment-replies`](../models/toutiao/comment-replies.md) | example: 0.025001 | sync | List nested replies under a specific top-level Toutiao comment using its comment ID. |
| [`toutiao/hot`](../models/toutiao/hot.md) | example: 0.009959 | sync | List current trending topics and articles from Toutiao, including ranks, hot values, and category labels. Accepts an… |
| [`toutiao/profile-search`](../models/toutiao/profile-search.md) | examples: 0.001–0.005 | sync | Search and list posts from a specific Toutiao user profile using keywords and a profile identifier. |
| [`toutiao/search`](../models/toutiao/search.md) | 0.071429 / call | sync | Search Toutiao web articles by keyword. Use it to discover relevant articles for topic research, media monitoring, or… |
| [`toutiao/user-posts`](../models/toutiao/user-posts.md) | examples: 0.001–0.005 | sync | Retrieve posts, articles, and videos from a specific Toutiao user profile using their secUid token or profile URL.… |
| [`toutiao/web/article-info`](../models/toutiao/web/article-info.md) | 0.001 / call | sync | Returns detailed post information and interface action settings for a specified Toutiao article based on its unique… |
| [`toutiao/web/video-info`](../models/toutiao/web/video-info.md) | 0.001 / call | sync | Returns detailed information for a specified Toutiao video post. Retrieve post metadata and related video attributes… |
| [`trademarks-ipo-gov-uk/get-trade-mark`](../models/trademarks-ipo-gov-uk/get-trade-mark.md) | ~0.01 | sync | When you have a trade mark number (UK000..., UK009... |
| [`trademarks-ipo-gov-uk/get-trade-mark-history`](../models/trademarks-ipo-gov-uk/get-trade-mark-history.md) | ~0.01 | sync | For assignment, ownership-change and status timelines of a known trade mark number. |
| [`trademarks-ipo-gov-uk/list-owner-marks`](../models/trademarks-ipo-gov-uk/list-owner-marks.md) | ~0.01 | sync | After search_owners returned a client_id, or from the owner link on a case detail. |
| [`trademarks-ipo-gov-uk/search-owners`](../models/trademarks-ipo-gov-uk/search-owners.md) | ~0.01 | sync | Start here when you know a company or person name but not a trade mark number. |

Page 44 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-43.md) · [Next page](api-45.md)
