# SandBase data APIs · `zhuanzhuan/trending-searches` to `zumper/trend`

Page 52 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-51.md)

[Search all data APIs](https://sandbaseai.github.io/cli/catalog/#filters=type=api) · [Compare USD per call (1882 of 7680)](https://sandbaseai.github.io/cli/catalog/#filters=type=api&sort=call) · [Check free API quota](https://sandbaseai.github.io/cli/api-quota/) · [查询免费额度](https://sandbaseai.github.io/cli/zh/api-quota/)

Snapshot prices in USD. ~ marks a reference price. [Check current pricing](https://sandbaseai.github.io/cli/#inspect) before running a request.

[Browse by platform](../platforms/README.md) · [Search offline](../guides/offline-catalog.md)

| name | price (USD) | modes | description |
|---|---|---|---|
| [`zhuanzhuan/trending-searches`](../models/zhuanzhuan/trending-searches.md) | example: 0.0045 | sync | List ranked search box keywords and suggested terms for a specific Zhuanzhuan category. |
| [`zillow/agent-profile`](../models/zillow/agent-profile.md) | 0.0008 / call (free quota) | sync | Fetch one Zillow real estate agent's profile by URL: name, phone, email, brokerage, rating, review count, sales, and… |
| [`zillow/agents`](../models/zillow/agents.md) | examples: 0.002084–0.02084 | sync | Search real estate agents on Zillow by state abbreviation, with optional filters for city, brokerage, and rating.… |
| [`zillow/mortgage-rates`](../models/zillow/mortgage-rates.md) | 0.05 / call | async | Retrieve current mortgage interest rates from Zillow Home Loans. Returns rates for various loan types including… |
| [`zillow/open-houses`](../models/zillow/open-houses.md) | 0.03 / call | async | Retrieve the scheduled open houses for a property listing by its Zillow property ID (zpid), together with the… |
| [`zillow/property-details`](../models/zillow/property-details.md) | 0.0008 / call (free quota) | sync | Fetch full details for a single Zillow property listing by URL (price, facts and features, photos, and price/tax… |
| [`zillow/search`](../models/zillow/search.md) | 0.01 / call | sync | Search Zillow listings by region or map bounds with status, price, beds, baths, home type and size filters, returning… |
| [`zillow/zestimate`](../models/zillow/zestimate.md) | ~0.0008 | sync | Get a home's Zestimate and rent Zestimate from Zillow by its listing URL, along with price, facts and features,… |
| [`zippopotam-us/lookup-place`](../models/zippopotam-us/lookup-place.md) | ~0.001 | sync | Use when you have a country, state abbreviation, and city name and want all associated postal codes. |
| [`zippopotam-us/lookup-postal-code`](../models/zippopotam-us/lookup-postal-code.md) | ~0.001 | sync | Use when you have a 2-letter ISO country code and a postal/ZIP code and need the matching city, state, and coordinates. |
| [`ziprecruiter/company-jobs`](../models/ziprecruiter/company-jobs.md) | ~0.01 | sync | Find open positions and total listing counts for a specified employer by company slug, target US city and state, and… |
| [`ziprecruiter/job`](../models/ziprecruiter/job.md) | ~0.01 | sync | After search_jobs or company_jobs, with a card's url. |
| [`ziprecruiter/salary`](../models/ziprecruiter/salary.md) | ~0.01 | sync | salary benchmark for a title and city; not a posting's salary (that is on the job card). |
| [`ziprecruiter/search-jobs`](../models/ziprecruiter/search-jobs.md) | ~0.01 | sync | Start here to find job detail URLs and company slugs; pass page=next_page to continue. |
| [`ziprecruiter/suggest-locations`](../models/ziprecruiter/suggest-locations.md) | ~0.01 | sync | Resolve a place name to the "City, ST" form that search_jobs, company_jobs and salary take. |
| [`ziprecruiter/suggest-titles`](../models/ziprecruiter/suggest-titles.md) | ~0.01 | sync | Normalize free text into a title ZipRecruiter knows before search_jobs or salary. |
| [`zockify/class-guide`](../models/zockify/class-guide.md) | ~0.01 | sync | Answer what changed for a class in WoW Forever, which talents are new or gone, or whether Zockify has published builds… |
| [`zockify/gear-items`](../models/zockify/gear-items.md) | ~0.01 | sync | Answer which items are best for a WoW Forever character's slot at its level (for example `level 20 warrior head`), or… |
| [`zockify/stat-weights`](../models/zockify/stat-weights.md) | ~0.01 | sync | Answer which stats matter most for a WoW Forever class or role (stat priority), or pick a `preset` id for `gear_items`. |
| [`zockify/talents`](../models/zockify/talents.md) | ~0.01 | sync | Answer what talents a WoW Forever class has, what a talent does at each rank, or plan a build (one point per level… |
| [`zoopla/property-listing-details`](../models/zoopla/property-listing-details.md) | 0.09 / call | sync | Get full details of a specific property listing by its Zoopla listing ID. Tries for-sale first, then to-rent if not… |
| [`zoopla/search-estate-agents`](../models/zoopla/search-estate-agents.md) | 0.03 / call | sync | Search for estate agents in a specific location. Returns a paginated list of agents with contact details, logo,… |
| [`zoopla/search-properties-for-sale`](../models/zoopla/search-properties-for-sale.md) | 0.09 / call | sync | Search properties for sale in a specific UK location. |
| [`zoopla/search-properties-to-rent`](../models/zoopla/search-properties-to-rent.md) | 0.03 / call | sync | Search properties to rent in a specific UK location. Returns paginated results including featured and regular rental… |
| [`zoopla/search-sold-house-prices`](../models/zoopla/search-sold-house-prices.md) | 0.06 / call | sync | Search sold house prices in a specific area. Returns paginated results with property sale history including last sale… |
| [`zumper/market`](../models/zumper/market.md) | ~0.01 | sync | Median rent and trends for a city or neighborhood by name slug; use `trend` for the monthly series and `markets` to… |
| [`zumper/markets`](../models/zumper/markets.md) | ~0.01 | sync | First step: turn a place name into the `slug` that `market` and `trend` take, or list all covered markets. |
| [`zumper/metro-report`](../models/zumper/metro-report.md) | ~0.01 | sync | Metro-level rankings of cities by one-bedroom rent; `market` for a single city's statistics. |
| [`zumper/national-report`](../models/zumper/national-report.md) | ~0.01 | sync | Cross-city ranking of US rents; `market` for one city, `metro_report` for a metro's city ranking. |
| [`zumper/trend`](../models/zumper/trend.md) | ~0.01 | sync | Rent trend history / chart data for a market; `market` for the current statistics. |

Page 52 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-51.md)
