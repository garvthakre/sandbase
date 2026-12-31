# SandBase data APIs · `channel3-catalog/categories-details` to `claude-help/search-articles`

Page 8 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-7.md) · [Next page](api-9.md)

[Search all data APIs](https://sandbaseai.github.io/cli/catalog/#filters=type=api) · [Compare USD per call (1881 of 7678)](https://sandbaseai.github.io/cli/catalog/#filters=type=api&sort=call) · [Check free API quota](https://sandbaseai.github.io/cli/api-quota/) · [查询免费额度](https://sandbaseai.github.io/cli/zh/api-quota/)

Snapshot prices in USD. ~ marks a reference price. [Check current pricing](https://sandbaseai.github.io/cli/#inspect) before running a request.

[Browse by platform](../platforms/README.md) · [Search offline](../guides/offline-catalog.md)

| name | price (USD) | modes | description |
|---|---|---|---|
| [`channel3-catalog/categories-details`](../models/channel3-catalog/categories-details.md) | ~0.002 | sync | Use to read a category's children and the attributes its products carry. |
| [`channel3-catalog/categories-search`](../models/channel3-catalog/categories-search.md) | ~0.002 | sync | Use to turn words into the category slug the product filters take. |
| [`channel3-catalog/merchants-get`](../models/channel3-catalog/merchants-get.md) | ~0.002 | sync | Use to check one retailer's coverage from its domain or Channel3 id. |
| [`channel3-catalog/merchants-search`](../models/channel3-catalog/merchants-search.md) | ~0.002 | sync | Use to check whether Channel3 covers a retailer and to get the website id the product filters take. |
| [`channel3-catalog/products-browse`](../models/channel3-catalog/products-browse.md) | ~0.006 | sync | Use for a grid of a brand's, a retailer's or a category's top products when there is no search phrase. |
| [`channel3-catalog/products-lookup`](../models/channel3-catalog/products-lookup.md) | ~0.006 | sync | Use to turn a product page URL into structured product data: price, availability, brand, images and offers. |
| [`channel3-catalog/products-search`](../models/channel3-catalog/products-search.md) | ~0.006 | sync | Use to find products to buy across retailers from a description, or products that look like an image (pass image_url). |
| [`channel3-catalog/products-search-by-image`](../models/channel3-catalog/products-search-by-image.md) | ~0.006 | sync | Use when you have a photo or product image and want products that look like it. |
| [`channel3/brands`](../models/channel3/brands.md) | example: 0 | async | List top brands, optionally only those selling given categories, with cursor paging. |
| [`channel3/brands-search`](../models/channel3/brands-search.md) | example: 0 | async | Find brands by name or keyword, optionally within categories, to filter product searches. |
| [`channel3/browse`](../models/channel3/browse.md) | 0.007 / call | async | Page through products for a set of brands, retailers or categories, with offers. |
| [`channel3/categories`](../models/channel3/categories.md) | example: 0 | async | List product categories page by page, optionally only the top-level ones. |
| [`channel3/categories-search`](../models/channel3/categories-search.md) | example: 0 | async | Find product categories by keyword or meaning, to filter product searches by slug. |
| [`channel3/image-search`](../models/channel3/image-search.md) | 0.007 / call | async | Find products across retailers that match an image URL, with offers. |
| [`channel3/lookup`](../models/channel3/lookup.md) | 0.007 / call | async | Resolve a retailer product-page URL to a canonical product with offers and variants. |
| [`channel3/search`](../models/channel3/search.md) | 0.007 / call | async | Search products across retailers by text or image URL, with offers and pagination. |
| [`channel3/similar`](../models/channel3/similar.md) | 0.007 / call | async | Find products similar to a given product, in the same category, with offers. |
| [`channel3/websites`](../models/channel3/websites.md) | example: 0 | async | List top retailers, optionally only those selling given categories, with cursor paging. |
| [`channel3/websites-search`](../models/channel3/websites-search.md) | example: 0 | async | Find retailers by name or domain, optionally within categories, to filter product search. |
| [`charitycommission-gov-uk/get-charity`](../models/charitycommission-gov-uk/get-charity.md) | ~0.002 | sync | Retrieving a UK charity's legal name, activities summary, financial year ending, total income, total expenditure, and… |
| [`charitycommission-gov-uk/search-charities`](../models/charitycommission-gov-uk/search-charities.md) | ~0.002 | sync | Searching UK registered charities in England and Wales by name or keyword. |
| [`chatgpt/search`](../models/chatgpt/search.md) | ~0.0018 | sync | Ask ChatGPT a web-grounded question and receive an answer with source citations. ChatGPT composes each answer per… |
| [`chemicalbook/get-cas`](../models/chemicalbook/get-cas.md) | ~0.002 | sync | Looking up full chemical identification, structure strings (SMILES/InChI), and physical/safety properties for a known… |
| [`chemicalbook/get-product`](../models/chemicalbook/get-product.md) | ~0.002 | sync | Reading ChemicalBook's product property sheet for a known CBNumber returned by search_chemicals. |
| [`chemicalbook/search-chemicals`](../models/chemicalbook/search-chemicals.md) | ~0.002 | sync | Finding a compound's CBNumber, CAS registry number, molecular formula, and formula weight on ChemicalBook. |
| [`china-gov-procurement/latest-tenders`](../models/china-gov-procurement/latest-tenders.md) | example: 0.048 | sync | List recent public procurement notices across multiple categories with optional keyword, region, and government scope… |
| [`china-gov-procurement/tender-categories`](../models/china-gov-procurement/tender-categories.md) | example: 0.0045 | sync | List the procurement notice categories from China Government Procurement, including category codes and paging limits,… |
| [`china-gov-procurement/tender-detail`](../models/china-gov-procurement/tender-detail.md) | example: 0.001188 | sync | Look up Chinese government procurement notice details, including buyer information, budget amounts, and full text,… |
| [`china-gov-procurement/tenders`](../models/china-gov-procurement/tenders.md) | example: 0.024 | sync | List government procurement notices across China sorted by newest first, filtered by category, province, and keyword. |
| [`chinhphu-vn/get-legal-document`](../models/chinhphu-vn/get-legal-document.md) | ~0.002 | sync | Retrieving issuing agency, signer, effective date, abstract, and signed PDF download URL for a Vietnamese decree or… |
| [`chinhphu-vn/list-legal-documents`](../models/chinhphu-vn/list-legal-documents.md) | ~0.002 | sync | List Vietnamese legal normative documents, including decrees and decisions. Filter records newest first by keyword… |
| [`chinhphu-vn/list-news`](../models/chinhphu-vn/list-news.md) | ~0.002 | sync | List English news articles from the Vietnam Government Portal. Filter policy changes and central announcements by… |
| [`christies/get-auction`](../models/christies/get-auction.md) | ~0.01 | sync | A known sale id (from search_lots `sale.sale_id`, get_lot `sale.sale_id`) or a christies.com/en/auction/ URL. |
| [`christies/list-auction-lots`](../models/christies/list-auction-lots.md) | ~0.01 | sync | Full catalogue or results of a sale whose sale_id, sale_number and sale_room_code you have (get_auction returns all… |
| [`christies/search-auctions`](../models/christies/search-auctions.md) | ~0.01 | sync | Find a sale by name, collection or keyword; then get_auction with the returned `url` for its header and lot count. |
| [`christies/search-lots`](../models/christies/search-lots.md) | ~0.01 | sync | Find lots by artist, title or keyword across all Christie's sales; refine with the `filter_groups` option ids. |
| [`chrome-web-store/search`](../models/chrome-web-store/search.md) | 0.01 / call | sync | Search extensions and themes on the Chrome Web Store using keywords and filter parameters. Returns item metadata… |
| [`cis-scc-virginia/get-entity`](../models/cis-scc-virginia/get-entity.md) | ~0.01 | sync | After search_entities, to read the full record and current status of one entity. |
| [`cis-scc-virginia/get-entity-agent-history`](../models/cis-scc-virginia/get-entity-agent-history.md) | ~0.01 | sync | To see past and current registered agents of an entity. |
| [`cis-scc-virginia/get-entity-filings`](../models/cis-scc-virginia/get-entity-filings.md) | ~0.01 | sync | To list an entity's filings and their document ids after search_entities or get_entity. |
| [`cis-scc-virginia/get-entity-name-history`](../models/cis-scc-virginia/get-entity-name-history.md) | ~0.01 | sync | To see former and fictitious names of an entity. |
| [`cis-scc-virginia/search-entities`](../models/cis-scc-virginia/search-entities.md) | ~0.01 | sync | Start here to find an entity's business_id and SCC entity id; use get_entity for the full record. |
| [`cisa-kev/aa-advisory`](../models/cisa-kev/aa-advisory.md) | ~0.01 | sync | You have an AA- alert code or a cisa.gov advisory or alert URL and need what CISA says: who is behind it, which CVEs… |
| [`cisa-kev/aa-indicators`](../models/cisa-kev/aa-indicators.md) | ~0.01 | sync | You need the IOCs (IPs, hashes, domains) or the malware and techniques of a CISA advisory for detection or enrichment. |
| [`cisa-kev/aa-latest`](../models/cisa-kev/aa-latest.md) | ~0.01 | sync | What did CISA post this week or this month: the latest joint advisories or alerts, with their CVEs. |
| [`cisa-kev/aa-search`](../models/cisa-kev/aa-search.md) | ~0.01 | sync | You need the CISA advisories about an actor, malware, CVE, sector or period, or want to turn a filtered cisa.gov… |
| [`cisa-kev/ics-advisory`](../models/cisa-kev/ics-advisory.md) | ~0.01 | sync | You have an ICSA-/ICSMA- id (ICSA-24-284-20) or a cisa.gov/news-events/ics-advisories or ics-medical-advisories URL… |
| [`cisa-kev/ics-latest`](../models/cisa-kev/ics-latest.md) | ~0.01 | sync | What did CISA post or change for industrial control systems or medical devices this week? |
| [`cisa-kev/ics-search`](../models/cisa-kev/ics-search.md) | ~0.01 | sync | Find CISA's advisories for an OT or medical vendor or product (Rockwell ControlLogix, Siemens SIMATIC, Baxter), for a… |
| [`cisa-kev/kev-lookup`](../models/cisa-kev/kev-lookup.md) | ~0.01 | sync | You have CVE ids and need to know whether they are known exploited, whether ransomware uses them, and what CISA… |
| [`cisa-kev/kev-recent`](../models/cisa-kev/kev-recent.md) | ~0.01 | sync | You need what CISA added to KEV today, this week or this month, or to answer a 'CISA adds N known exploited… |
| [`cisa-kev/kev-search`](../models/cisa-kev/kev-search.md) | ~0.01 | sync | You want every known exploited vulnerability for a vendor or product, those used by ransomware, those added or due in… |
| [`cito/cod-match`](../models/cito/cod-match.md) | ~0.004 | sync | Get one Call of Duty match: teams, score, tournament and each map with its mode and score. |
| [`cito/cod-match-player-stats`](../models/cito/cod-match-player-stats.md) | ~0.004 | sync | Get every player's totals in one Call of Duty match: kills, deaths, K/D and damage. |
| [`cito/cod-matches-past`](../models/cito/cod-matches-past.md) | ~0.004 | sync | List completed Call of Duty esports matches, newest first, with the series score and winner. |
| [`cito/cod-matches-upcoming`](../models/cito/cod-matches-upcoming.md) | ~0.004 | sync | List scheduled Call of Duty League and CoD esports matches, soonest first. |
| [`cito/cod-player-stats`](../models/cito/cod-player-stats.md) | ~0.004 | sync | Get one Call of Duty pro player's statistics by season, team and mode: K/D, damage and mode-specific stats. |
| [`cito/cod-standings`](../models/cito/cod-standings.md) | ~0.004 | sync | Get the current Call of Duty League standings: rank, CDL points, and match and map records per team. |
| [`cito/cod-team-map-stats`](../models/cito/cod-team-map-stats.md) | ~0.004 | sync | Get one Call of Duty team's pick, ban and win rates by map and mode. |
| [`cito/cod-team-record`](../models/cito/cod-team-record.md) | ~0.004 | sync | Get one Call of Duty team's match and map record. |
| [`cito/cod-tournament-matches`](../models/cito/cod-tournament-matches.md) | ~0.004 | sync | List the matches of one Call of Duty tournament. |
| [`cito/cod-tournaments`](../models/cito/cod-tournaments.md) | ~0.004 | sync | List Call of Duty tournaments (CDL Majors, Championship, Challengers) with ids, season and dates, for… |
| [`cito/cs2-event`](../models/cito/cs2-event.md) | ~0.004 | sync | Get one Counter-Strike 2 tournament: dates, location, tier, LAN or online, format (stages and series lengths), prize… |
| [`cito/cs2-event-matches`](../models/cito/cs2-event-matches.md) | ~0.004 | sync | List every match of one Counter-Strike 2 tournament, scheduled, live and finished, with stage, teams, series score and… |
| [`cito/cs2-match`](../models/cito/cs2-match.md) | ~0.004 | sync | Get one Counter-Strike 2 match with a scoreboard for each map: map name, round score and halves, winner, who picked… |
| [`cito/cs2-match-player-stats`](../models/cito/cs2-match-player-stats.md) | ~0.004 | sync | Get every player's statistics on each map of one Counter-Strike 2 match as flat rows keyed by mapId, with CT-side and… |
| [`cito/cs2-matches-past`](../models/cito/cs2-matches-past.md) | ~0.004 | sync | List finished professional Counter-Strike 2 matches, newest first: series score, winner, each map's name and round… |
| [`cito/cs2-matches-upcoming`](../models/cito/cs2-matches-upcoming.md) | ~0.004 | sync | List scheduled professional Counter-Strike 2 matches, soonest first: tournament, stage, teams, start time, series… |
| [`cito/cs2-player-stats`](../models/cito/cs2-player-stats.md) | ~0.004 | sync | Get one Counter-Strike 2 player's career totals and a stat line for each map played, newest first, with the map name,… |
| [`cito/cs2-search`](../models/cito/cs2-search.md) | ~0.004 | sync | Find the Cito id or slug of a Counter-Strike 2 team, player, tournament or match by name, to pass to the other cs2… |
| [`cito/cs2-team-map-stats`](../models/cito/cs2-team-map-stats.md) | ~0.004 | sync | Get one Counter-Strike 2 team's record on each map: played, won, win rate, pick rate, rounds and CT and T win rates. |
| [`cito/dota2-match`](../models/cito/dota2-match.md) | ~0.004 | sync | Get one Dota 2 series: teams, score, tournament and each game. |
| [`cito/dota2-match-player-stats`](../models/cito/dota2-match-player-stats.md) | ~0.004 | sync | Get every player's line in one Dota 2 series: hero, kills, deaths, assists, GPM, XPM, damage, tower damage and last… |
| [`cito/dota2-matches-past`](../models/cito/dota2-matches-past.md) | ~0.004 | sync | List recent professional Dota 2 series, newest first, with the series score and winner; series still being played show… |
| [`cito/dota2-matches-upcoming`](../models/cito/dota2-matches-upcoming.md) | ~0.004 | sync | List scheduled professional Dota 2 series, soonest first, with tournament, stage and teams. |
| [`cito/dota2-player-stats`](../models/cito/dota2-player-stats.md) | ~0.004 | sync | Get one Dota 2 pro player's aggregate statistics and percentiles: KDA, GPM, XPM, damage and most-played heroes. |
| [`cito/dota2-rankings`](../models/cito/dota2-rankings.md) | ~0.004 | sync | Get the current Dota 2 team ranking: rank, team and region. |
| [`cito/dota2-search`](../models/cito/dota2-search.md) | ~0.004 | sync | Find the Cito id or slug of a Dota 2 team, player, tournament or match by name, for the other dota2 capabilities. |
| [`cito/dota2-team-stats`](../models/cito/dota2-team-stats.md) | ~0.004 | sync | Get one Dota 2 team's aggregate statistics: record, win rate, game length, kills and objectives. |
| [`cito/dota2-tournament-matches`](../models/cito/dota2-tournament-matches.md) | ~0.004 | sync | List the series of one Dota 2 tournament, played and scheduled. |
| [`cito/dota2-tournaments`](../models/cito/dota2-tournaments.md) | ~0.004 | sync | List Dota 2 tournaments with their slugs, prize pool and dates, for dota2/tournament-matches. |
| [`cito/fortnite-player-profile`](../models/cito/fortnite-player-profile.md) | ~0.004 | sync | Get one Fortnite competitive player's profile: org, region, earnings and tournament record. |
| [`cito/fortnite-player-tournaments`](../models/cito/fortnite-player-tournaments.md) | ~0.004 | sync | List one Fortnite competitive player's tournament placements and earnings, newest first. |
| [`cito/fortnite-pro-rankings`](../models/cito/fortnite-pro-rankings.md) | ~0.004 | sync | Rank Fortnite competitive players by Cito's power-ranking score from recent placements and earnings. |
| [`cito/fortnite-search`](../models/cito/fortnite-search.md) | ~0.004 | sync | Find a Fortnite competitive player, org or tournament by name, for the other fortnite capabilities. |
| [`cito/fortnite-top-earners`](../models/cito/fortnite-top-earners.md) | ~0.004 | sync | Rank Fortnite competitive players by career prize earnings, with wins, top-10 finishes and average placement. |
| [`cito/fortnite-tournament-leaderboard`](../models/cito/fortnite-tournament-leaderboard.md) | ~0.004 | sync | Get the final leaderboard of one Fortnite tournament: placement, players, points and earnings. |
| [`cito/fortnite-tournaments`](../models/cito/fortnite-tournaments.md) | ~0.004 | sync | List Fortnite competitive tournaments and cups with ids and region, for fortnite/tournament-leaderboard. |
| [`cito/lol-match`](../models/cito/lol-match.md) | ~0.004 | sync | Get one League of Legends match: teams, score, format, tournament and its games. |
| [`cito/lol-match-player-stats`](../models/cito/lol-match-player-stats.md) | ~0.004 | sync | Get every player's line in each game of one League of Legends match: champion, kills, deaths, assists, CS, gold and… |
| [`cito/lol-matches-past`](../models/cito/lol-matches-past.md) | ~0.004 | sync | List completed professional League of Legends matches, newest first, with each team's score and the winner. |
| [`cito/lol-matches-upcoming`](../models/cito/lol-matches-upcoming.md) | ~0.004 | sync | List scheduled professional League of Legends matches across every league (LCK, LPL, LEC, LCS and more), soonest first. |
| [`cito/lol-player-stats`](../models/cito/lol-player-stats.md) | ~0.004 | sync | Get one League of Legends pro player's statistics: games, win rate, KDA, CS per minute, damage and vision. |
| [`cito/lol-search`](../models/cito/lol-search.md) | ~0.004 | sync | Find the Cito id or slug of a League of Legends esports player, team or tournament by name, for the other lol… |
| [`cito/lol-standings`](../models/cito/lol-standings.md) | ~0.004 | sync | Get the current standings table of one League of Legends league: rank, wins and losses per team. |
| [`cito/lol-team-stats`](../models/cito/lol-team-stats.md) | ~0.004 | sync | Get one League of Legends team's statistics: record, win rate, game length and objective control. |
| [`cito/lol-tournament-matches`](../models/cito/lol-tournament-matches.md) | ~0.004 | sync | List the matches of one League of Legends tournament, played and scheduled. |
| [`cito/mma-bouts`](../models/cito/mma-bouts.md) | ~0.004 | sync | List bouts from non-UFC promotions, scheduled and fought, with fighters, weight class, result and method. |
| [`cito/mma-fighter`](../models/cito/mma-fighter.md) | ~0.004 | sync | Get one fighter's non-UFC career: record by promotion and the link to their UFC profile. |
| [`cito/mma-fighter-fights`](../models/cito/mma-fighter-fights.md) | ~0.004 | sync | List every non-UFC bout one fighter fought, newest first, with opponent, promotion, result and method. |
| [`cito/mma-search`](../models/cito/mma-search.md) | ~0.004 | sync | Find a fighter or event across PFL, Bellator, ONE, RIZIN, PRIDE, Strikeforce and other non-UFC promotions by name, for… |
| [`cito/tennis-match`](../models/cito/tennis-match.md) | ~0.004 | sync | Get one tennis match: players, score by set, round, surface, tournament and outcome. |
| [`cito/tennis-match-stats`](../models/cito/tennis-match-stats.md) | ~0.004 | sync | Get serve and return statistics for both players of one tennis match, for the match and each set. |
| [`cito/tennis-matches-past`](../models/cito/tennis-matches-past.md) | ~0.004 | sync | List finished ATP, WTA, Challenger and ITF matches, newest first, with the score by set. |
| [`cito/tennis-matches-upcoming`](../models/cito/tennis-matches-upcoming.md) | ~0.004 | sync | List scheduled ATP, WTA, Challenger and ITF matches, soonest first, with tournament, round, surface and players. |
| [`cito/tennis-player`](../models/cito/tennis-player.md) | ~0.004 | sync | Get one tennis player's profile: country, age, hand and current ranking. |
| [`cito/tennis-player-search`](../models/cito/tennis-player-search.md) | ~0.004 | sync | Find an ATP or WTA player's Cito id by name, for the other tennis capabilities. |
| [`cito/tennis-player-stats`](../models/cito/tennis-player-stats.md) | ~0.004 | sync | Get one tennis player's career and season serve, return and pressure statistics. |
| [`cito/tennis-rankings`](../models/cito/tennis-rankings.md) | ~0.004 | sync | Get the latest ATP or WTA singles ranking: rank, player and points. |
| [`cito/ufc-bout`](../models/cito/ufc-bout.md) | ~0.004 | sync | Get one UFC bout: fighters with their weigh-ins, result, method, round, time, judges' scorecards and event. |
| [`cito/ufc-bout-stats`](../models/cito/ufc-bout-stats.md) | ~0.004 | sync | Get each fighter's totals in one UFC bout, or in one round: strikes landed and attempted by target, takedowns,… |
| [`cito/ufc-event-bouts`](../models/cito/ufc-event-bouts.md) | ~0.004 | sync | Get every bout on one UFC card: fighters, weight class, card order, and the winner, method, round and time once fought. |
| [`cito/ufc-events-past`](../models/cito/ufc-events-past.md) | ~0.004 | sync | List completed UFC events, newest first. |
| [`cito/ufc-events-upcoming`](../models/cito/ufc-events-upcoming.md) | ~0.004 | sync | List scheduled UFC events and cards, soonest first, with venue and location. |
| [`cito/ufc-fighter`](../models/cito/ufc-fighter.md) | ~0.004 | sync | Get one UFC fighter's profile: bio, record, division, ranking and stat summary. |
| [`cito/ufc-fighter-fights`](../models/cito/ufc-fighter-fights.md) | ~0.004 | sync | List one UFC fighter's fights, newest first, with opponent, result, method and round. |
| [`cito/ufc-fighter-stats`](../models/cito/ufc-fighter-stats.md) | ~0.004 | sync | Get one UFC fighter's striking, grappling, accuracy, defense, win-method, target and position statistics. |
| [`cito/ufc-rankings`](../models/cito/ufc-rankings.md) | ~0.004 | sync | Get the current UFC rankings in every division, champion included. |
| [`cito/ufc-search`](../models/cito/ufc-search.md) | ~0.004 | sync | Find the Cito slug or id of a UFC fighter, event or bout by name, for the other ufc capabilities. |
| [`cito/valorant-event-matches`](../models/cito/valorant-event-matches.md) | ~0.004 | sync | List the matches of one Valorant event, played and scheduled. |
| [`cito/valorant-events`](../models/cito/valorant-events.md) | ~0.004 | sync | List Valorant events and tournaments with their ids, dates and prize pool, for valorant/event-matches. |
| [`cito/valorant-match`](../models/cito/valorant-match.md) | ~0.004 | sync | Get one Valorant match: teams, series score, event, stage and veto. |
| [`cito/valorant-match-maps`](../models/cito/valorant-match-maps.md) | ~0.004 | sync | Get each map of one Valorant match: score, halves, duration, agent picks and every player's box score. |
| [`cito/valorant-matches-past`](../models/cito/valorant-matches-past.md) | ~0.004 | sync | List completed professional Valorant matches, newest first, with the series score; valorant/match-maps has each map. |
| [`cito/valorant-matches-upcoming`](../models/cito/valorant-matches-upcoming.md) | ~0.004 | sync | List scheduled professional Valorant matches, soonest first, with event, stage and teams. |
| [`cito/valorant-player-matches`](../models/cito/valorant-player-matches.md) | ~0.004 | sync | List one Valorant pro player's recent matches, newest first. |
| [`cito/valorant-players`](../models/cito/valorant-players.md) | ~0.004 | sync | Find Valorant pro players by handle, with country, team and role, for valorant/player-matches. |
| [`cito/valorant-rankings`](../models/cito/valorant-rankings.md) | ~0.004 | sync | Get the latest regional Valorant team ranking: rank, team and points. |
| [`cito/valorant-team-matches`](../models/cito/valorant-team-matches.md) | ~0.004 | sync | List one Valorant team's recent and scheduled matches. |
| [`cito/valorant-teams`](../models/cito/valorant-teams.md) | ~0.004 | sync | Find Valorant teams by name, with region and active roster, for valorant/team-matches. |
| [`clarity-elections/get-contest-details`](../models/clarity-elections/get-contest-details.md) | 0.01 / call | sync | Where a candidate or ballot question is winning or losing inside a county or state, precinct-level margins, or which… |
| [`clarity-elections/get-results`](../models/clarity-elections/get-results.md) | 0.01 / call | sync | Election-night or canvass results for a county or state on Clarity, including down-ballot and local races (city… |
| [`clarity-elections/latest`](../models/clarity-elections/latest.md) | ~0.002 | sync | Polling official election-night results pages for updates: Iowa and Colorado statewide by default (open 2026 Senate… |
| [`clarity-elections/list-elections`](../models/clarity-elections/list-elections.md) | ~0.01 | sync | List past and current elections published on Clarity ENR portals by state, county, or results URL to retrieve election… |
| [`claude-code-docs/changelog`](../models/claude-code-docs/changelog.md) | ~0.01 | sync | To check when a Claude Code feature, flag or fix shipped, or what changed since a given version. |
| [`claude-code-docs/config-reference`](../models/claude-code-docs/config-reference.md) | ~0.01 | sync | To enumerate settings keys, hook events, environment variables or SKILL.md / subagent frontmatter fields, then read… |
| [`claude-code-docs/get-page`](../models/claude-code-docs/get-page.md) | ~0.01 | sync | To read primary Claude Code documentation such as hooks, memory (CLAUDE.md), skills, settings, permissions, headless… |
| [`claude-code-docs/list-pages`](../models/claude-code-docs/list-pages.md) | ~0.01 | sync | To discover every Claude Code docs page, or the pages of one area such as Agent SDK, Plugins or Configuration, before… |
| [`claude-code-docs/search-docs`](../models/claude-code-docs/search-docs.md) | ~0.01 | sync | To find which Claude Code docs page and section covers a topic (hooks, permissions, settings, headless mode,… |
| [`claude-com/get-page`](../models/claude-com/get-page.md) | ~0.01 | sync | To read a claude.com page an agent was given or found: a customer story, an announcement article, a product page such… |
| [`claude-com/get-pricing`](../models/claude-com/get-pricing.md) | ~0.01 | sync | To answer what a Claude plan costs, what each plan includes, how Team seats are priced, or what a Claude model costs… |
| [`claude-com/list-customers`](../models/claude-com/list-customers.md) | ~0.01 | sync | To find which companies use Claude for an industry, product or region (case studies), then read a story with get_page. |
| [`claude-com/list-marketplace`](../models/claude-com/list-marketplace.md) | ~0.01 | sync | To find which connectors or plugins exist for a tool or task (for example a CRM, Google Drive or code review), who… |
| [`claude-com/search-docs`](../models/claude-com/search-docs.md) | ~0.01 | sync | To find which claude.com help page covers a claude.ai feature or admin task, then read it with get_page using the… |
| [`claude-com/search-resources`](../models/claude-com/search-resources.md) | ~0.01 | sync | To find Claude announcements, best-practice articles, guides, webinars or videos about a topic or product, with dates,… |
| [`claude-help/get-article`](../models/claude-help/get-article.md) | ~0.01 | sync | To read a Claude Help Center article: plan and billing rules, usage and length limits, account and data controls, Team… |
| [`claude-help/list-articles`](../models/claude-help/list-articles.md) | ~0.01 | sync | To browse one area of the Claude Help Center, for example all Team and Enterprise plan articles or all Claude Code… |
| [`claude-help/list-collections`](../models/claude-help/list-collections.md) | ~0.01 | sync | To see how the Claude Help Center is organized (Claude, Pro and Max plans, Team and Enterprise, Claude Code, API and… |
| [`claude-help/release-notes`](../models/claude-help/release-notes.md) | ~0.01 | sync | To answer what changed in Claude and when: new features, model launches and plan changes since a date, or the latest… |
| [`claude-help/search-articles`](../models/claude-help/search-articles.md) | ~0.01 | sync | To find the Claude Help Center article that answers a question about Claude plans and what they include, billing,… |

Page 8 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-7.md) · [Next page](api-9.md)
