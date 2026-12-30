# SandBase data APIs · `flickr/photo-detail` to `gazzettaufficiale-it/list-latest-acts`

Page 20 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-19.md) · [Next page](api-21.md)

[Search all data APIs](https://sandbaseai.github.io/cli/catalog/#filters=type=api) · [Compare USD per call (1882 of 7680)](https://sandbaseai.github.io/cli/catalog/#filters=type=api&sort=call) · [Check free API quota](https://sandbaseai.github.io/cli/api-quota/) · [查询免费额度](https://sandbaseai.github.io/cli/zh/api-quota/)

Snapshot prices in USD. ~ marks a reference price. [Check current pricing](https://sandbaseai.github.io/cli/#inspect) before running a request.

[Browse by platform](../platforms/README.md) · [Search offline](../guides/offline-catalog.md)

| name | price (USD) | modes | description |
|---|---|---|---|
| [`flickr/photo-detail`](../models/flickr/photo-detail.md) | example: 0.001 | sync | Get metadata, dimensions, direct image links, and license information for a single Flickr photo using its web URL or… |
| [`flickr/related-tags`](../models/flickr/related-tags.md) | example: 0.013416 | sync | List the most frequent co-occurring tags for a given Flickr tag based on the newest public photo uploads. Returns… |
| [`flickr/search`](../models/flickr/search.md) | examples: 0.036–0.18 | sync | Search Flickr photos and videos matching a query keyword. Returns media URLs, titles, author details, and timestamp… |
| [`flickr/tag`](../models/flickr/tag.md) | example: 0.014395 | sync | Retrieve the latest public photos matching one or more tags on Flickr. Accepts up to ten comma-separated tags and an… |
| [`flickr/user-favorites`](../models/flickr/user-favorites.md) | example: 0.014395 | sync | List up to 20 of the most recently favorited photos for a specified Flickr user account. |
| [`flickr/user-posts`](../models/flickr/user-posts.md) | examples: 0.036–0.18 | sync | List uploaded photos and videos for a target Flickr account using its internal NSID. |
| [`flightaware/flights-status`](../models/flightaware/flights-status.md) | ~0.06 | sync | Get one flight's status by flight number and date: scheduled, estimated and actual times, delay, gates, cancelled or… |
| [`flightradar24/flights`](../models/flightradar24/flights.md) | 0.01 / call | sync | Get live flights from Flightradar24 by airport, flight number, airline, aircraft type or map bounds, with position,… |
| [`flightstats/flight-status`](../models/flightstats/flight-status.md) | ~0.01 | sync | Status, delay, gate or diversion of a specific flight. |
| [`flipkart/product`](../models/flipkart/product.md) | 0.01 / call | sync | Get detailed product specifications, pricing, stock status, seller ratings, and bank offers from Flipkart using a… |
| [`flipkart/search`](../models/flipkart/search.md) | 0.01 / call | sync | Search Flipkart product listings and retrieve prices, ratings, discounts, and item details. Accepts search keywords or… |
| [`flipp/get-flyer`](../models/flipp/get-flyer.md) | ~0.01 | sync | Reading a retailer's weekly ad item by item. |
| [`flipp/list-flyers`](../models/flipp/list-flyers.md) | ~0.01 | sync | Finding which retailers post a weekly ad near a location, or a flyer id for get_flyer. |
| [`flipp/search-deals`](../models/flipp/search-deals.md) | ~0.01 | sync | Comparing who has an item on sale this week near a location, or finding coupons for a brand. |
| [`flooranddecor/find-stores`](../models/flooranddecor/find-stores.md) | ~0.01 | sync | Find a store id for get_store, or to price and filter products by store in search_products and get_product. |
| [`flooranddecor/get-product`](../models/flooranddecor/get-product.md) | ~0.01 | sync | After search_products or suggest returned a product id, or when the id is known from a product URL (the trailing… |
| [`flooranddecor/get-store`](../models/flooranddecor/get-store.md) | ~0.01 | sync | After find_stores, or when a store id is known from a /store/... |
| [`flooranddecor/product-questions`](../models/flooranddecor/product-questions.md) | ~0.01 | sync | Read customer Q&A for a product id from search_products or get_product. |
| [`flooranddecor/search-products`](../models/flooranddecor/search-products.md) | ~0.01 | sync | Start here to find product ids (and category slugs) for get_product and product_questions. |
| [`flsenate/get-bill`](../models/flsenate/get-bill.md) | ~0.001 | sync | Inspecting a specific Florida Senate bill's title, summary, and chronological bill history. |
| [`flsenate/get-statute`](../models/flsenate/get-statute.md) | ~0.001 | sync | Reading the official statutory text and catchline of a Florida Statutes section. |
| [`flsenate/list-bills`](../models/flsenate/list-bills.md) | ~0.002 | sync | Browsing or filtering Florida legislative bills by session, bill number, title, or sponsor. |
| [`flsenate/list-committees`](../models/flsenate/list-committees.md) | ~0.001 | sync | Discovering Florida Senate committees, their short codes, and committee pages. |
| [`flsenate/list-senators`](../models/flsenate/list-senators.md) | ~0.001 | sync | Looking up current Florida State Senators by name, county, district, or party. |
| [`fly/get-pricing`](../models/fly/get-pricing.md) | ~0.001 | sync | Checking current Fly.io Machine CPU/RAM, GPU, storage, or egress pricing. |
| [`fly/get-status`](../models/fly/get-status.md) | ~0.001 | sync | Checking whether Fly.io services, machines, or dashboard are operational. |
| [`fly/list-incidents`](../models/fly/list-incidents.md) | ~0.002 | sync | Reviewing recent outages, degradations, or maintenance on Fly.io. |
| [`fly/list-regions`](../models/fly/list-regions.md) | ~0.001 | sync | Selecting Fly.io deployment regions or checking Gateway and Managed Postgres availability. |
| [`food-nutrition-canada-ca/get-food`](../models/food-nutrition-canada-ca/get-food.md) | ~0.01 | sync | After `search_foods` or `search_foods_by_nutrient` returned a food code, or when the user pastes a… |
| [`food-nutrition-canada-ca/list-food-groups`](../models/food-nutrition-canada-ca/list-food-groups.md) | ~0.01 | sync | To pick a `food_group_id` before `search_foods_by_nutrient`, or to list the CNF food groups. |
| [`food-nutrition-canada-ca/list-nutrients`](../models/food-nutrition-canada-ca/list-nutrients.md) | ~0.01 | sync | To pick `nutrient_ids` for `get_food` or the `nutrient_id` for `search_foods_by_nutrient`, or to decode unit, group… |
| [`food-nutrition-canada-ca/search-foods`](../models/food-nutrition-canada-ca/search-foods.md) | ~0.01 | sync | Start here to find CNF food codes by name, in English or French; then call `get_food` for nutrients and measures. |
| [`food-nutrition-canada-ca/search-foods-by-nutrient`](../models/food-nutrition-canada-ca/search-foods-by-nutrient.md) | ~0.01 | sync | To compare foods on one nutrient ('protein across cheeses': nutrient 203, food group 1), or to list the foods of a… |
| [`football-data-co-uk/football-fixtures-get-fixtures`](../models/football-data-co-uk/football-fixtures-get-fixtures.md) | ~0.01 | sync | Use to inspect upcoming scheduled matches and opening odds across European leagues. |
| [`football-data-co-uk/football-leagues-list-leagues`](../models/football-data-co-uk/football-leagues-list-leagues.md) | ~0.001 | sync | Use first to discover league_page slugs (such as englandm.php or china.php) before calling list_seasons. |
| [`football-data-co-uk/football-leagues-list-seasons`](../models/football-data-co-uk/football-leagues-list-seasons.md) | ~0.001 | sync | Use to discover valid season_code and div_code values (main leagues) or extra_code values (extra leagues) before… |
| [`football-data-co-uk/football-matches-get-extra-league-matches`](../models/football-data-co-uk/football-matches-get-extra-league-matches.md) | ~0.01 | sync | Use for non-core global leagues like Chinese Super League (CHN), MLS (USA), Argentina (ARG), Brazil (BRA), or Japan… |
| [`football-data-co-uk/football-matches-get-matches`](../models/football-data-co-uk/football-matches-get-matches.md) | ~0.01 | sync | Use for main European leagues (E0-E3, EC, SC0-SC3, D1-D2, I1-I2, SP1-SP2, F1-F2, N1, B1, P1, T1, G1). |
| [`football-fantasysports-yahoo/list-players`](../models/football-fantasysports-yahoo/list-players.md) | ~0.01 | sync | Browse or rank players by projected or actual fantasy points in a public league. |
| [`football-fantasysports-yahoo/player-news`](../models/football-fantasysports-yahoo/player-news.md) | ~0.01 | sync | Recent news about a player resolved by search_players (news_url / player_id). |
| [`football-fantasysports-yahoo/player-rankings`](../models/football-fantasysports-yahoo/player-rankings.md) | ~0.01 | sync | Compare players by Yahoo's projected vs actual rank windows in a public league. |
| [`football-fantasysports-yahoo/public-team-roster`](../models/football-fantasysports-yahoo/public-team-roster.md) | ~0.01 | sync | Pull weekly team rosters, player lineup positions, and fantasy points from public Yahoo leagues using a team URL or… |
| [`football-fantasysports-yahoo/search-players`](../models/football-fantasysports-yahoo/search-players.md) | ~0.01 | sync | Resolve a player name to Yahoo player ids/keys before list_players, public_team_roster or player_news. |
| [`foreplay/ad-search`](../models/foreplay/ad-search.md) | ~0.0525 | sync | Search the Foreplay library of live and past social ads from Facebook, Instagram, TikTok, YouTube and more by keyword,… |
| [`foreplay/brand-ads`](../models/foreplay/brand-ads.md) | ~0.0525 | sync | List the social ads a brand has run by Foreplay brand ID, with creative, copy, platforms, run dates and landing page,… |
| [`foreplay/brand-analytics`](../models/foreplay/brand-analytics.md) | ~0.1225 | sync | Get ad analytics for a brand by Foreplay brand ID: active and total ads, formats, platforms, launch cadence and… |
| [`foreplay/brands-by-domain`](../models/foreplay/brands-by-domain.md) | ~0.0175 | sync | Find the advertiser brands Foreplay tracks for a website domain, with brand ID, name, logo and ad counts, to use in… |
| [`forever-codex/dungeon`](../models/forever-codex/dungeon.md) | ~0.01 | sync | Read one instance found through `dungeons` (pass its `slug`, like `deadmines` or `the-hall-of-thanes`). |
| [`forever-codex/dungeons`](../models/forever-codex/dungeons.md) | ~0.01 | sync | Answer which dungeons a WoW Forever character should run at its level and what they drop for its class. |
| [`forever-codex/talents`](../models/forever-codex/talents.md) | ~0.01 | sync | Answer which talents a WoW Forever character can take or should consider at its level (one point per level from 10;… |
| [`foreverdb/bis`](../models/foreverdb/bis.md) | ~0.01 | sync | Answer what gear a WoW Forever character should wear or aim for at its level: pass class, spec, level and mode. |
| [`foreverdb/dungeon`](../models/foreverdb/dungeon.md) | ~0.01 | sync | Answer what drops in a WoW Forever dungeon or raid, how its bosses work, or where it is. |
| [`foreverdb/dungeons`](../models/foreverdb/dungeons.md) | ~0.01 | sync | Answer which dungeons or raids a WoW Forever character should run at its level, or what instances exist. |
| [`foreverdb/item`](../models/foreverdb/item.md) | ~0.01 | sync | Look up an item from a `bis` pick or alternative, or any game item id (ids are shared with Wowhead). |
| [`foreverdb/sim`](../models/foreverdb/sim.md) | ~0.01 | sync | Answer how much damage a WoW Forever DPS spec does, which stats are worth most for it, or what rotation and gear the… |
| [`foreverdb/talent-builds`](../models/foreverdb/talent-builds.md) | ~0.01 | sync | Answer what talents a WoW Forever character should take: pass class, and spec and level when known. |
| [`forexfactory/event-detail`](../models/forexfactory/event-detail.md) | ~0.01 | sync | After list_events gave an event_id; for the full history use event_history (paged) or event_graph (numeric series). |
| [`forexfactory/event-graph`](../models/forexfactory/event-graph.md) | ~0.01 | sync | For charting or computing over an indicator's history; event_history gives the same releases as paged strings with… |
| [`forexfactory/event-history`](../models/forexfactory/event-history.md) | ~0.01 | sync | To read an indicator's release history further back than the five rows event_detail returns; event_graph gives the… |
| [`forexfactory/list-events`](../models/forexfactory/list-events.md) | ~0.01 | sync | To see what is scheduled or was released in a date window, or to find an event_id to pass to event_detail,… |
| [`forexfactory/search-events`](../models/forexfactory/search-events.md) | ~0.01 | sync | Search Forex Factory indicators by name fragment with a text query. Retrieve matching series identifiers, slugs,… |
| [`fragrantica/brand-perfumes`](../models/fragrantica/brand-perfumes.md) | ~0.004 | sync | Finding a perfume by brand and name, or ranking a brand's perfumes by how much they are reviewed. |
| [`fragrantica/brands`](../models/fragrantica/brands.md) | ~0.001 | sync | Finding how Fragrantica writes a brand before calling brand_perfumes. |
| [`fragrantica/perfume`](../models/fragrantica/perfume.md) | ~0.004 | sync | Notes, accords, perfumer or overall rating of a perfume whose Fragrantica address or id is known. |
| [`fragrantica/reviews`](../models/fragrantica/reviews.md) | ~0.004 | sync | What wearers say about a perfume and how long it lasts for them. |
| [`framer/get-marketplace-item`](../models/framer/get-marketplace-item.md) | ~0.002 | sync | Inspecting details of a specific Framer template, plugin, or component by URL or kind + slug. |
| [`framer/list-plugins`](../models/framer/list-plugins.md) | ~0.002 | sync | Discovering Framer plugins for AI, MCP, CMS, SEO, analytics, or integrations. |
| [`framer/list-templates`](../models/framer/list-templates.md) | ~0.002 | sync | Discovering Framer website templates by category or search term. |
| [`frankfurter/currencies`](../models/frankfurter/currencies.md) | ~0.001 | sync | Use to discover valid 3-letter currency codes before querying latest_rates or historical_rates. |
| [`frankfurter/historical-rates`](../models/frankfurter/historical-rates.md) | ~0.002 | sync | Use to look up historical ECB FX rates on a specific date. |
| [`frankfurter/latest-rates`](../models/frankfurter/latest-rates.md) | ~0.002 | sync | Use to get current ECB FX rates or convert an amount from a base currency into one or more target currencies. |
| [`fred/category`](../models/fred/category.md) | 1e-05 / call | sync | category from FRED. Returns the official FRED API response unchanged. |
| [`fred/category-children`](../models/fred/category-children.md) | 1e-05 / call | sync | Get Category Children from FRED. Returns the official FRED API response unchanged. |
| [`fred/category-related`](../models/fred/category-related.md) | 1e-05 / call | sync | Get Category Related from FRED. Returns the official FRED API response unchanged. |
| [`fred/category-related-tags`](../models/fred/category-related-tags.md) | 1e-05 / call | sync | Get Category Related Tags from FRED. Returns the official FRED API response unchanged. |
| [`fred/category-series`](../models/fred/category-series.md) | 1e-05 / call | sync | Get Category Series from FRED. Returns the official FRED API response unchanged. |
| [`fred/category-tags`](../models/fred/category-tags.md) | 1e-05 / call | sync | Get Category Tags from FRED. Returns the official FRED API response unchanged. |
| [`fred/geo-regional-data`](../models/fred/geo-regional-data.md) | 1e-05 / call | sync | GeoFRED Regional Data from FRED. Returns the official FRED API response unchanged. |
| [`fred/geo-series-data`](../models/fred/geo-series-data.md) | 1e-05 / call | sync | GeoFRED Series Data from FRED. Returns the official FRED API response unchanged. |
| [`fred/geo-series-group`](../models/fred/geo-series-group.md) | 1e-05 / call | sync | GeoFRED Series Group from FRED. Returns the official FRED API response unchanged. |
| [`fred/geo-shapes-file`](../models/fred/geo-shapes-file.md) | 1e-05 / call | sync | GeoFRED Shape Files from FRED. Returns the official FRED API response unchanged. |
| [`fred/related-tags`](../models/fred/related-tags.md) | 1e-05 / call | sync | Get Related Tags from FRED. Returns the official FRED API response unchanged. |
| [`fred/release`](../models/fred/release.md) | 1e-05 / call | sync | Get Release from FRED. Returns the official FRED API response unchanged. |
| [`fred/release-dates`](../models/fred/release-dates.md) | 1e-05 / call | sync | Get Release Dates from FRED. Returns the official FRED API response unchanged. |
| [`fred/release-related-tags`](../models/fred/release-related-tags.md) | 1e-05 / call | sync | Get Release Related Tags from FRED. Returns the official FRED API response unchanged. |
| [`fred/release-series`](../models/fred/release-series.md) | 1e-05 / call | sync | Get Release Series from FRED. Returns the official FRED API response unchanged. |
| [`fred/release-sources`](../models/fred/release-sources.md) | 1e-05 / call | sync | Get Release Sources from FRED. Returns the official FRED API response unchanged. |
| [`fred/release-tables`](../models/fred/release-tables.md) | 1e-05 / call | sync | Get Release Tables from FRED. Returns the official FRED API response unchanged. |
| [`fred/release-tags`](../models/fred/release-tags.md) | 1e-05 / call | sync | Get Release Tags from FRED. Returns the official FRED API response unchanged. |
| [`fred/releases`](../models/fred/releases.md) | 1e-05 / call | sync | Get Releases from FRED. Returns the official FRED API response unchanged. |
| [`fred/releases-dates`](../models/fred/releases-dates.md) | 1e-05 / call | sync | Get Releases Dates from FRED. Returns the official FRED API response unchanged. |
| [`fred/series`](../models/fred/series.md) | 1e-05 / call (free quota) | sync | Get Series from FRED. Returns the official FRED API response unchanged. |
| [`fred/series-categories`](../models/fred/series-categories.md) | 1e-05 / call | sync | Get Series Categories from FRED. Returns the official FRED API response unchanged. |
| [`fred/series-observations`](../models/fred/series-observations.md) | 1e-05 / call (free quota) | sync | Get Series Observations from FRED. Returns the official FRED API response unchanged. |
| [`fred/series-release`](../models/fred/series-release.md) | 1e-05 / call | sync | Get Series Release from FRED. Returns the official FRED API response unchanged. |
| [`fred/series-search`](../models/fred/series-search.md) | 1e-05 / call (free quota) | sync | Search Series from FRED. Returns the official FRED API response unchanged. |
| [`fred/series-search-related-tags`](../models/fred/series-search-related-tags.md) | 1e-05 / call | sync | Search Series Related Tags from FRED. Returns the official FRED API response unchanged. |
| [`fred/series-search-tags`](../models/fred/series-search-tags.md) | 1e-05 / call | sync | Search Series Tags from FRED. Returns the official FRED API response unchanged. |
| [`fred/series-tags`](../models/fred/series-tags.md) | 1e-05 / call | sync | Get Series Tags from FRED. Returns the official FRED API response unchanged. |
| [`fred/series-updates`](../models/fred/series-updates.md) | 1e-05 / call | sync | Get Series Updates from FRED. Returns the official FRED API response unchanged. |
| [`fred/series-vintagedates`](../models/fred/series-vintagedates.md) | 1e-05 / call | sync | Get Series Vintage Dates from FRED. Returns the official FRED API response unchanged. |
| [`fred/source`](../models/fred/source.md) | 1e-05 / call | sync | Get Source from FRED. Returns the official FRED API response unchanged. |
| [`fred/source-releases`](../models/fred/source-releases.md) | 1e-05 / call | sync | Get Source Releases from FRED. Returns the official FRED API response unchanged. |
| [`fred/sources`](../models/fred/sources.md) | 1e-05 / call | sync | Get Sources from FRED. Returns the official FRED API response unchanged. |
| [`fred/tags`](../models/fred/tags.md) | 1e-05 / call | sync | Get Tags from FRED. Returns the official FRED API response unchanged. |
| [`fred/tags-series`](../models/fred/tags-series.md) | 1e-05 / call | sync | Get Tags Series from FRED. Returns the official FRED API response unchanged. |
| [`freelancer/get-project`](../models/freelancer/get-project.md) | ~0.01 | sync | After search_projects returned a project, or when the user pastes a freelancer.com/projects/ URL, to read the full… |
| [`freelancer/search-projects`](../models/freelancer/search-projects.md) | ~0.01 | sync | Finding freelance work or customer requests on Freelancer.com: projects for a skill or keyword, small fixed-price… |
| [`freep-nl/assignment-stats`](../models/freep-nl/assignment-stats.md) | ~0.01 | sync | Pull annual interim assignment statistics by segment and year. Review monthly posting volumes alongside maximum hourly… |
| [`freep-nl/get-assignment`](../models/freep-nl/get-assignment.md) | ~0.01 | sync | The full description, deadline, source posting and requirements of an assignment found through list_assignments or… |
| [`freep-nl/list-assignments`](../models/freep-nl/list-assignments.md) | ~0.01 | sync | A complete export or a category / province slice of currently open Dutch public-sector interim assignments; the slug… |
| [`freep-nl/list-staffingdesks`](../models/freep-nl/list-staffingdesks.md) | ~0.01 | sync | Which public-sector organisations post interim assignments, through which broker and on which platform, by province or… |
| [`freep-nl/search-assignments`](../models/freep-nl/search-assignments.md) | ~0.01 | sync | Search Dutch interim assignments using keyword queries. Filter by province and segment to retrieve matching contract… |
| [`fresha/professionals-professional-detail`](../models/fresha/professionals-professional-detail.md) | ~0.01 | sync | Detail read after search_professionals or autocomplete, or for a pasted fresha.com/p/ link. |
| [`fresha/professionals-search-professionals`](../models/fresha/professionals-search-professionals.md) | ~0.01 | sync | Find a stylist, therapist or barber near a place; then pass the slug to professional_detail. |
| [`fresha/venues-autocomplete`](../models/fresha/venues-autocomplete.md) | ~0.01 | sync | Resolve a treatment name to a taxonomy id before search_venues, or find a venue/professional slug by name. |
| [`fresha/venues-search-venues`](../models/fresha/venues-search-venues.md) | ~0.01 | sync | Discovery: find venues offering a treatment near a place, or check which venues have openings on a date; then pass a… |
| [`frontiersin/get-article`](../models/frontiersin/get-article.md) | ~0.01 | sync | To read a Frontiers paper's actual text (methods, cohort design, results, evaluation), quote it, or cite it formally,… |
| [`frontiersin/get-research-topic`](../models/frontiersin/get-research-topic.md) | ~0.01 | sync | To see what a Frontiers Research Topic covers and which articles it contains, given a /research-topics/{id}/... |
| [`fss-or-kr/get-post`](../models/fss-or-kr/get-post.md) | ~0.002 | sync | Extracting the full text and PDF/HWP attachments of a specific FSS press release or notice returned by… |
| [`fss-or-kr/list-english-press-releases`](../models/fss-or-kr/list-english-press-releases.md) | ~0.002 | sync | Reading official English-language announcements and market statistics published by Korea's Financial Supervisory… |
| [`fss-or-kr/list-press-releases`](../models/fss-or-kr/list-press-releases.md) | ~0.002 | sync | Monitoring Korean FSS regulatory announcements, supervisory actions, financial market statistics, and policy press… |
| [`ftc/list-blog-posts`](../models/ftc/list-blog-posts.md) | ~0.002 | sync | Reading official FTC business guidance, competition analysis, and consumer fraud data spotlights. |
| [`ftc/list-early-termination-notices`](../models/ftc/list-early-termination-notices.md) | ~0.002 | sync | Monitoring HSR antitrust merger clearance early termination notices published by the FTC. |
| [`ftc/list-press-releases`](../models/ftc/list-press-releases.md) | ~0.002 | sync | Tracking Federal Trade Commission enforcement actions, antitrust cases, consumer protection settlements, and press… |
| [`fueleconomy/fuel-prices`](../models/fueleconomy/fuel-prices.md) | ~0.01 | sync | Context for fuelCost08 / fuelCostA08 on vehicle records. |
| [`fueleconomy/records-get`](../models/fueleconomy/records-get.md) | ~0.01 | sync | Looking up one vehicle whose id came from records_list, search (options level) or a fueleconomy.gov URL… |
| [`fueleconomy/records-list`](../models/fueleconomy/records-list.md) | ~0.01 | sync | Collecting the whole fuel_economy_emissions table or one model year. |
| [`fueleconomy/search`](../models/fueleconomy/search.md) | ~0.01 | sync | Finding a vehicle id for records_get, or enumerating the years/makes/models the dataset covers. |
| [`fueleconomy/source-status`](../models/fueleconomy/source-status.md) | ~0.01 | sync | Before a collection run, to decide whether records_list needs to run again; with fetch_file for the content hash and… |
| [`funda-nl/get-listing`](../models/funda-nl/get-listing.md) | ~0.01 | sync | When the user pastes a funda.nl listing link, or after search_listings, to read everything Funda posts about one home. |
| [`funda-nl/search-listings`](../models/funda-nl/search-listings.md) | ~0.01 | sync | To find Dutch homes for sale or rent in a place, monitor new listings, or check recent sales; follow up with… |
| [`fundable/deals`](../models/fundable/deals.md) | ~0.06 | async | Search and filter funding rounds by company, investor, and round details |
| [`fundable/industry-search`](../models/fundable/industry-search.md) | example: 0 | async | Search industries and super categories by name |
| [`fundable/location-search`](../models/fundable/location-search.md) | example: 0 | async | Search locations by name and optionally filter by type |
| [`g2/alternatives`](../models/g2/alternatives.md) | ~0.00085 | sync | List alternative software products ranked by G2 for a specified product slug or URL. |
| [`g2/categories`](../models/g2/categories.md) | 0.05 / call | async | Retrieve the full list of software categories and subcategories available on G2. Returns all categories with name,… |
| [`g2/category-products`](../models/g2/category-products.md) | 0.05 / call | async | List software products within a given G2 category. Returns products with name, slug, rating, and review count. |
| [`g2/compare`](../models/g2/compare.md) | ~0.00085 | sync | Get side-by-side comparison metrics for two software products on G2 using their slugs or page URLs. |
| [`g2/product-overview`](../models/g2/product-overview.md) | 0.01 / call | async | Retrieve product overview information for a given product slug, including name, description, rating, review count, and… |
| [`g2/product-reviews`](../models/g2/product-reviews.md) | ~0.0025 | sync | Pull G2 software reviews for any product: star rating, what reviewers like and dislike, problems solved, market… |
| [`g2/search-software`](../models/g2/search-software.md) | 0.02 / call | async | Full-text search over G2's software product catalog. Returns matching products with name, slug, rating, review count,… |
| [`g2/vendor`](../models/g2/vendor.md) | ~0.00213 | sync | Look up G2 seller profile information, overall ratings, and listed products using a vendor slug or URL. |
| [`gab/post`](../models/gab/post.md) | example: 0.002084 | sync | Get content, author information, media links, and engagement counts for an individual Gab post using its URL. |
| [`gab/profile`](../models/gab/profile.md) | example: 0.002084 | sync | Get public profile information and account statistics for a Gab user using their handle or profile URL. |
| [`gab/replies`](../models/gab/replies.md) | examples: 0.002084–0.01042 | sync | List replies to a specific Gab post using its URL. |
| [`gab/user-posts`](../models/gab/user-posts.md) | examples: 0.002084–0.01042 | sync | List timeline posts from a specific Gab user profile by username. Returns post text, timestamps, engagement metrics,… |
| [`gazzettaufficiale-it/get-act`](../models/gazzettaufficiale-it/get-act.md) | ~0.002 | sync | Extracting the official metadata and full legal text of an act published in Gazzetta Ufficiale. |
| [`gazzettaufficiale-it/get-issue`](../models/gazzettaufficiale-it/get-issue.md) | ~0.002 | sync | Inspecting the full table of contents of a specific Gazzetta Ufficiale issue. |
| [`gazzettaufficiale-it/list-latest-acts`](../models/gazzettaufficiale-it/list-latest-acts.md) | ~0.002 | sync | Listing or filtering the latest decrees, laws, court rulings, EU regulations, regional laws, or public procurement… |

Page 20 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-19.md) · [Next page](api-21.md)
