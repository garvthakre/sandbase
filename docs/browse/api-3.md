# SandBase data APIs · `amazon-com-mx/search` to `archlinux/get-news-article`

Page 3 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-2.md) · [Next page](api-4.md)

[Search all data APIs](https://sandbaseai.github.io/cli/catalog/#filters=type=api) · [Compare USD per call (1882 of 7680)](https://sandbaseai.github.io/cli/catalog/#filters=type=api&sort=call) · [Check free API quota](https://sandbaseai.github.io/cli/api-quota/) · [查询免费额度](https://sandbaseai.github.io/cli/zh/api-quota/)

Snapshot prices in USD. ~ marks a reference price. [Check current pricing](https://sandbaseai.github.io/cli/#inspect) before running a request.

[Browse by platform](../platforms/README.md) · [Search offline](../guides/offline-catalog.md)

| name | price (USD) | modes | description |
|---|---|---|---|
| [`amazon-com-mx/search`](../models/amazon-com-mx/search.md) | ~0.01 | sync | Start here to find ASINs for product, offers or prices; use node (from a category URL's node= or a best-seller rank… |
| [`amazon-com-mx/seller`](../models/amazon-com-mx/seller.md) | ~0.01 | sync | Look up a seller_id returned by offers or product. |
| [`amazon-com-mx/suggestions`](../models/amazon-com-mx/suggestions.md) | ~0.01 | sync | Expand or correct a query before search. |
| [`amazon-com-tr/bestsellers`](../models/amazon-com-tr/bestsellers.md) | ~0.01 | sync | Discover popular ASINs and browse-node ids per category. |
| [`amazon-com-tr/product`](../models/amazon-com-tr/product.md) | ~0.01 | sync | Exact-ASIN Turkish price, seller and availability. |
| [`amazon-com-tr/review-summary`](../models/amazon-com-tr/review-summary.md) | ~0.01 | sync | Rating and histogram only; there is no public review text on this storefront. |
| [`amazon-com-tr/search`](../models/amazon-com-tr/search.md) | ~0.01 | sync | Start here to find ASINs by keyword or to list a category (node). |
| [`amazon-com-tr/seller`](../models/amazon-com-tr/seller.md) | ~0.01 | sync | Who sells an ASIN: pass product.seller.id. |
| [`amazon-com-tr/specifications`](../models/amazon-com-tr/specifications.md) | ~0.01 | sync | Full specifications after product; same page, more fields. |
| [`amazon-com-tr/suggestions`](../models/amazon-com-tr/suggestions.md) | ~0.01 | sync | Expand or correct a query before search. |
| [`amazon-de/offers`](../models/amazon-de/offers.md) | ~0.01 | sync | You need who sells and ships an ASIN and at what displayed price; the seller set depends on the delivery location… |
| [`amazon-de/product`](../models/amazon-de/product.md) | ~0.01 | sync | You have an ASIN or an amazon.de product URL and need the visible listing facts in one call. |
| [`amazon-de/search`](../models/amazon-de/search.md) | ~0.01 | sync | You need ASINs for a keyword; then call product or offers on a result. |
| [`amazon-de/suggestions`](../models/amazon-de/suggestions.md) | ~0.01 | sync | You want the storefront's own query completions for a partial keyword before searching. |
| [`amazon-de/variations`](../models/amazon-de/variations.md) | ~0.01 | sync | You need the colour/size/style siblings of an ASIN; call product on a sibling for its price and stock. |
| [`amazon-es/offer`](../models/amazon-es/offer.md) | ~0.01 | sync | Get the featured buy-box offer for one Amazon.es ASIN or product URL: EUR price, list price and discount, stock state… |
| [`amazon-es/product`](../models/amazon-es/product.md) | ~0.01 | sync | Get public Amazon.es product details by ASIN or URL: title, brand, EUR price and list price, stock text, buy-box… |
| [`amazon-es/review-summary`](../models/amazon-es/review-summary.md) | ~0.01 | sync | Get the review summary the public Amazon.es product page shows: average rating, rating count, the 5-to-1 star… |
| [`amazon-es/search`](../models/amazon-es/search.md) | ~0.01 | sync | Search Amazon.es by keyword and return one result page: ASIN, title, EUR price and list price, rating and rating… |
| [`amazon-es/suggestions`](../models/amazon-es/suggestions.md) | ~0.01 | sync | Keyword autocomplete for the Amazon.es search box: the KEYWORD suggestions Amazon returns for a prefix (value, ref tag… |
| [`amazon-fr/product`](../models/amazon-fr/product.md) | ~0.01 | sync | You have an ASIN or an amazon.fr product URL and want the current offer, stock and delivery promise, optionally for a… |
| [`amazon-fr/search`](../models/amazon-fr/search.md) | ~0.01 | sync | Find amazon.fr products by keyword before reading one with `product`. |
| [`amazon-fr/suggestions`](../models/amazon-fr/suggestions.md) | ~0.01 | sync | Expand or correct a shopper's partial query before calling `search`. |
| [`amazon-it/offer`](../models/amazon-it/offer.md) | ~0.01 | sync | Get the featured buy-box offer for one Amazon.it ASIN or product URL: EUR price, list price and discount, stock state… |
| [`amazon-it/product`](../models/amazon-it/product.md) | ~0.01 | sync | Get public Amazon.it product details by ASIN or URL: title, brand, EUR price and list price, stock text, buy-box… |
| [`amazon-it/review-summary`](../models/amazon-it/review-summary.md) | ~0.01 | sync | Get the review summary the public Amazon.it product page shows: average rating, rating count, the 5-to-1 star… |
| [`amazon-it/search`](../models/amazon-it/search.md) | ~0.01 | sync | Search Amazon.it by keyword and return one result page: ASIN, title, EUR price and struck list price, rating and… |
| [`amazon-jobs/get-job`](../models/amazon-jobs/get-job.md) | ~0.002 | sync | Reading the full description and qualifications of a specific Amazon Jobs posting ID. |
| [`amazon-jobs/search-jobs`](../models/amazon-jobs/search-jobs.md) | ~0.002 | sync | Finding open roles at Amazon or AWS by keyword, country, city, or job category. |
| [`amazon-nl/offer`](../models/amazon-nl/offer.md) | ~0.01 | sync | Get the featured buy-box offer for one Amazon.nl ASIN or product URL: EUR price, list price and discount, stock state… |
| [`amazon-nl/product`](../models/amazon-nl/product.md) | ~0.01 | sync | Get public Amazon.nl product details by ASIN or URL: title, brand, EUR price and list price, stock text, buy-box… |
| [`amazon-nl/review-summary`](../models/amazon-nl/review-summary.md) | ~0.01 | sync | Get the review summary the public Amazon.nl product page shows: average rating, rating count, the 5-to-1 star… |
| [`amazon-nl/search`](../models/amazon-nl/search.md) | ~0.01 | sync | Search Amazon.nl by keyword and return one result page: ASIN, title, EUR price and list price, rating and rating… |
| [`amazon/asins`](../models/amazon/asins.md) | ~0.0033 | sync | Look up to 10 Amazon products in one call by ASIN (title, brand, price, ratings, images, and attributes) as normalized… |
| [`amazon/autocomplete`](../models/amazon/autocomplete.md) | 0.00015 / call | async | Get Amazon search box suggestions for a partial keyword, optionally for a specific Amazon domain and department. |
| [`amazon/best-sellers`](../models/amazon/best-sellers.md) | 0.014286 / call | sync | Get the Amazon Best Sellers list for a category path in a chosen marketplace country, with rank, title, price, rating… |
| [`amazon/bulk-search-volume`](../models/amazon/bulk-search-volume.md) | example: 0.017271 | sync | Look up estimated search volume for up to 20 search terms on the Amazon US store. |
| [`amazon/categories`](../models/amazon/categories.md) | example: 0.001 | sync | List one tier of the Amazon US Best Sellers category tree per request using an optional parent category identifier. |
| [`amazon/category-products`](../models/amazon/category-products.md) | 0.014286 / call | sync | Get paginated Amazon products for a numeric category node in a selected country marketplace, with configurable result… |
| [`amazon/deals`](../models/amazon/deals.md) | ~0.00085 | sync | List today's Amazon deals for one marketplace and get ASIN, title, deal price, list price, discount, deal type, badge… |
| [`amazon/fresh`](../models/amazon/fresh.md) | 0.01 / call | sync | Search Amazon Fresh grocery products for a delivery ZIP code, with title, price, unit price, rating and availability. |
| [`amazon/keyword-intersections`](../models/amazon/keyword-intersections.md) | example: 0.017271 | sync | Get shared search keywords and rank positions for 2 to 10 Amazon ASINs. Evaluates overlapping keywords from each… |
| [`amazon/offers`](../models/amazon/offers.md) | ~0.00085 | sync | List every offer for one Amazon product by ASIN or product URL, the Buy Box first and then the other sellers, and get… |
| [`amazon/pharmacy-product`](../models/amazon/pharmacy-product.md) | 0.01 / call | sync | Retrieve medication details, dosage forms, variant combinations, and supply options by ASIN. |
| [`amazon/pharmacy-search`](../models/amazon/pharmacy-search.md) | 0.01 / call | sync | Search Amazon Pharmacy for medications using keywords, category filters, and delivery zip codes. Retrieve product… |
| [`amazon/product`](../models/amazon/product.md) | 0.015 / call | async | Get an Amazon product by ASIN: title, brand, price, rating, reviews, images, variants, availability, purchase options,… |
| [`amazon/product-competitors`](../models/amazon/product-competitors.md) | example: 0.017271 | sync | Look up competing product ASINs and keyword-overlap metrics for a given Amazon US item. |
| [`amazon/product-detail`](../models/amazon/product-detail.md) | 0.014286 / call | sync | Get details for an Amazon product identified by ASIN in a selected country marketplace. Use it to look up a known… |
| [`amazon/product-stock`](../models/amazon/product-stock.md) | example: 0.008396 | sync | Look up current Buy Box inventory levels for an Amazon item using its product link or ASIN. |
| [`amazon/promotion`](../models/amazon/promotion.md) | 0.01 / call | sync | Get promotion terms, schedules, savings, and qualifying products from an Amazon promotion page using a promotion ID. |
| [`amazon/rank-overview`](../models/amazon/rank-overview.md) | example: 0.017271 | sync | Look up organic keyword ranking metrics and estimated search volume for up to 20 Amazon US product ASINs. |
| [`amazon/ranked-keywords`](../models/amazon/ranked-keywords.md) | examples: 0.42–2.1 | sync | List search keywords for which a specific Amazon product ranks using its ASIN. |
| [`amazon/ratings`](../models/amazon/ratings.md) | example: 0.025001 | sync | Look up product ratings, star distributions, and review feedback summaries for an Amazon product using its URL or ASIN. |
| [`amazon/reviews`](../models/amazon/reviews.md) | ~0.016 | sync | Pull customer reviews for any Amazon product by ASIN or URL: rating, title, text, date, and verified-buyer badge. |
| [`amazon/search`](../models/amazon/search.md) | 0.015 / call | async | Search Amazon by keyword: organic results with ASIN, title, price, old price, rating, reviews, Prime and delivery… |
| [`amazon/search-products`](../models/amazon/search-products.md) | 0.014286 / call | sync | Search Amazon marketplace products by keyword or ASIN with country, sort, condition, Prime-only, deals, and page… |
| [`amazon/seller`](../models/amazon/seller.md) | ~0.00085 | sync | Look up one Amazon seller by seller ID and get its name, star rating, positive feedback percentage, feedback counts… |
| [`amazon/seller-products`](../models/amazon/seller-products.md) | ~0.00085 | sync | List one Amazon seller's storefront by seller ID, a page at a time, and get ASIN, title, price, list price, rating,… |
| [`amazon/seller-reviews`](../models/amazon/seller-reviews.md) | example: 0.002084 | sync | List customer feedback entries and ratings for an Amazon US merchant using a seller ID. Results return newest first… |
| [`ambientcg/get-asset`](../models/ambientcg/get-asset.md) | ~0.01 | sync | A user names or pastes an asset (ambientcg.com/view?id=Metal049A, ambientcg.com/a/Bark016) or picked one from… |
| [`ambientcg/list-categories`](../models/ambientcg/list-categories.md) | ~0.01 | sync | Browsing what ambientCG has, or finding the category id to filter search_assets by. |
| [`ambientcg/list-collections`](../models/ambientcg/list-collections.md) | ~0.01 | sync | Finding themed sets of matching assets for one scene. |
| [`ambientcg/search-assets`](../models/ambientcg/search-assets.md) | ~0.01 | sync | Finding a texture, HDRI or model: 'worn metal 4K', 'sunset HDRI', 'paving stones'. |
| [`anthropic/get-post`](../models/anthropic/get-post.md) | ~0.01 | sync | To read the full text of an Anthropic post, such as building-effective-agents (workflows versus autonomous agents),… |
| [`anthropic/list-posts`](../models/anthropic/list-posts.md) | ~0.01 | sync | To find Anthropic engineering posts (agent evals, tool search and deferred tool loading, building effective agents,… |
| [`apartments-com/property`](../models/apartments-com/property.md) | 0.00015 / call | async | Get an Apartments.com rental property by URL with floor plans, rent, availability, amenities, fees, pet policy and… |
| [`apartments-com/search`](../models/apartments-com/search.md) | 0.00015 / call | async | Get rental listings from an Apartments.com search URL with property name, address, rent range, beds and listing link. |
| [`apexapps-oracle/records-get`](../models/apexapps-oracle/records-get.md) | ~0.01 | sync | To price one OCI SKU by its part number (from `records_list`, `search` or Oracle's price list page). |
| [`apexapps-oracle/records-list`](../models/apexapps-oracle/records-list.md) | ~0.01 | sync | To collect the whole OCI price panel for one currency page by page. |
| [`apexapps-oracle/search`](../models/apexapps-oracle/search.md) | ~0.01 | sync | Search Oracle Cloud Infrastructure price lists by keyword and currency to retrieve matching part details, metric… |
| [`apexapps-oracle/source-status`](../models/apexapps-oracle/source-status.md) | ~0.01 | sync | Before a collection to learn the current publication and hash, or to check whether the price list moved since the last… |
| [`api-column-us/facets`](../models/api-column-us/facets.md) | ~0.01 | sync | To enumerate states, notice types, papers or counties before segmenting. |
| [`api-column-us/records-get`](../models/api-column-us/records-get.md) | ~0.01 | sync | Re-read one record seen in records_list or search. |
| [`api-column-us/records-list`](../models/api-column-us/records-list.md) | ~0.01 | sync | A complete snapshot of a segment for a downstream combiner. |
| [`api-column-us/search`](../models/api-column-us/search.md) | ~0.01 | sync | Ad-hoc questions (`cadastral` notices in Montana, newest RFPs this month). |
| [`api-column-us/source-status`](../models/api-column-us/source-status.md) | ~0.01 | sync | Before or between records_list sweeps, to see whether the segment changed. |
| [`api-opentopodata/get-elevation`](../models/api-opentopodata/get-elevation.md) | ~0.002 | sync | Get the elevation of a single point using ETOPO1, SRTM, ASTER, or another public DEM dataset. |
| [`api-opentopodata/get-elevations-batch`](../models/api-opentopodata/get-elevations-batch.md) | ~0.002 | sync | Query elevations for multiple points or an elevation profile in one API call. |
| [`api-weather-gc-ca/air-quality`](../models/api-weather-gc-ca/air-quality.md) | ~0.01 | sync | Is the air quality safe today in a Canadian city, wildfire smoke, AQHI forecast. |
| [`api-weather-gc-ca/city-weather`](../models/api-weather-gc-ca/city-weather.md) | ~0.01 | sync | Weather now and the forecast for a Canadian city or a coordinate in Canada. |
| [`api-weather-gc-ca/climate-daily`](../models/api-weather-gc-ca/climate-daily.md) | ~0.01 | sync | Past weather for a date or period at a Canadian station: how cold was it on a day, rainfall last month. |
| [`api-weather-gc-ca/climate-monthly`](../models/api-weather-gc-ca/climate-monthly.md) | ~0.01 | sync | Get monthly climate summaries, normals, temperature extremes, and precipitation totals by ECCC station ID, filtered by… |
| [`api-weather-gc-ca/climate-normals`](../models/api-weather-gc-ca/climate-normals.md) | ~0.01 | sync | Typical climate of a place by month: normal January temperature, average annual snowfall, frost-free period. |
| [`api-weather-gc-ca/climate-stations`](../models/api-weather-gc-ca/climate-stations.md) | ~0.01 | sync | Find the Climate ID for climate_daily, climate_monthly or climate_normals, or see which stations have data for a period. |
| [`api-weather-gc-ca/find-cities`](../models/api-weather-gc-ca/find-cities.md) | ~0.01 | sync | Before city_weather when the user names a place loosely or you need every forecast location near a point. |
| [`api-weather-gc-ca/marine-forecast`](../models/api-weather-gc-ca/marine-forecast.md) | ~0.01 | sync | Boating or shipping weather on Canadian coastal waters and the Great Lakes. |
| [`api-weather-gc-ca/weather-alerts`](../models/api-weather-gc-ca/weather-alerts.md) | ~0.01 | sync | Is there a weather warning for this place or province right now. |
| [`api-weather/alert`](../models/api-weather/alert.md) | ~0.01 | sync | Read the full text of an alert returned by alerts_active or alerts_history. |
| [`api-weather/observations`](../models/api-weather/observations.md) | ~0.01 | sync | Readings from the last hours or days at a station (temperature, wind, rain, pressure every few minutes to hourly). |
| [`api-weather/observations-latest`](../models/api-weather/observations-latest.md) | ~0.01 | sync | What is the weather right now (observed temperature, wind, humidity, conditions) at this field, parcel or point, or at… |
| [`api-weather/stations`](../models/api-weather/stations.md) | ~0.01 | sync | Which observation stations are near this field or in this state, and their ids for observations and… |
| [`apollo/company-bulk-enrich`](../models/apollo/company-bulk-enrich.md) | example: 0.01975 | sync | Enrich up to 10 companies in one call. Body takes `domains`, an array of bare domains. |
| [`apollo/company-enrich`](../models/apollo/company-enrich.md) | 0.01975 / call | sync | Enrich one company by domain. `domain` is the only parameter and it must be the bare domain (apple.com), not a full URL. |
| [`apollo/company-job-postings`](../models/apollo/company-job-postings.md) | 0.01975 / call | sync | Live job postings for one company, by Apollo organization id. Each posting carries its title, location, posted date… |
| [`apollo/company-news-search`](../models/apollo/company-news-search.md) | 0.01975 / call | sync | News Articles Search from Apollo. Returns the official Apollo API response unchanged. |
| [`apollo/company-record`](../models/apollo/company-record.md) | 0.01975 / call | sync | The complete Apollo record for one company, by Apollo organization id (not by domain). |
| [`apollo/company-search`](../models/apollo/company-search.md) | 0.01975 / call | sync | Find companies matching criteria: name, domain, headcount, industry, location, funding stage and technologies in use. |
| [`apollo/people-match`](../models/apollo/people-match.md) | 0.01975 / call | sync | Enrich one person: give whatever identifiers you have and get back Apollo's full record for them. Send identifiers in… |
| [`apollo/people-search`](../models/apollo/people-search.md) | 0.012 / call | sync | Use the People API Search endpoint to find net new people in the Apollo database. Several filters are available to… |
| [`app-store/bulk-metrics`](../models/app-store/bulk-metrics.md) | example: 0.017271 | sync | Get keyword and ranking metrics for multiple iOS applications in the US App Store using their numeric Apple IDs. |
| [`app-store/competitors`](../models/app-store/competitors.md) | example: 0.017271 | sync | List competing iOS app IDs and keyword-overlap metrics for a specified application in the US App Store. |
| [`app-store/developer-apps`](../models/app-store/developer-apps.md) | example: 0.004791 | sync | List all iOS applications associated with a specific developer in a chosen App Store country storefront. |
| [`app-store/keyword-intersection`](../models/app-store/keyword-intersection.md) | example: 0.017271 | sync | Get shared search keywords and rank positions across multiple iOS apps in the US App Store. Takes 2 to 10 Apple app… |
| [`app-store/keywords-for-app`](../models/app-store/keywords-for-app.md) | example: 0.017271 | sync | List search keyword rankings for an iOS application in the United States App Store using its numeric app ID or store… |
| [`app-store/product`](../models/app-store/product.md) | 0.00015 / call | async | Read an iOS or Mac app's details, version history, ratings, privacy, and related apps. |
| [`app-store/reviews`](../models/app-store/reviews.md) | 0.00015 / call | async | Read Apple App Store reviews for an app in one storefront country, page by page. |
| [`app-store/search`](../models/app-store/search.md) | 0.00015 / call (free quota) | async | Search iPhone, iPad, and Mac apps or developers on the Apple App Store by storefront. |
| [`app-store/search-suggestions`](../models/app-store/search-suggestions.md) | example: 0.012 | sync | Get autocomplete search queries suggested by the App Store for a given text fragment and country. |
| [`app-store/top-chart`](../models/app-store/top-chart.md) | example: 0.004791 | sync | List top-ranking applications from the App Store by chart type, device, and category. |
| [`app-store/top-charts`](../models/app-store/top-charts.md) | 0.01 / call | sync | List top free and premium app rankings from the Apple App Store based on country, platform, and category. Filter… |
| [`apple-maps/place`](../models/apple-maps/place.md) | 0.01 / call | sync | Get an Apple Maps place by MUID with name, category, rating, address, phone, website, hours and coordinates. |
| [`apple-maps/search`](../models/apple-maps/search.md) | 0.01 / call | sync | Search places on Apple Maps by keyword and location, with name, category, rating, address, phone, hours and coordinates. |
| [`apple-maps/search-suggest`](../models/apple-maps/search-suggest.md) | example: 0.0015 | sync | Look up query completions and place recommendations for search terms on Apple Maps. |
| [`apple/mac-configuration-price`](../models/apple/mac-configuration-price.md) | ~0.01 | sync | Get total prices, upgrade deltas, and retail part numbers for custom Mac builds by storefront code, collection ID, and… |
| [`apple/mac-configurations`](../models/apple/mac-configurations.md) | ~0.01 | sync | First call for any Mac pricing question: discover the collection id, chip keys or core-count keys and dimension values… |
| [`apple/product-availability`](../models/apple/product-availability.md) | ~0.01 | sync | Answering 'is the iPhone Duo in stock near 94030', 'where can I pick up a MacBook Air today', or 'when would it… |
| [`apple/product-search`](../models/apple/product-search.md) | ~0.01 | sync | Going from a product name to the part numbers product_availability takes, or listing the configurations of a current… |
| [`apple/refurbished-listing`](../models/apple/refurbished-listing.md) | ~0.01 | sync | List certified refurbished Apple inventory by storefront and line of business. Retrieve available models, specs,… |
| [`apple/retail-stores`](../models/apple/retail-stores.md) | ~0.01 | sync | Listing Apple stores in a country or resolving a store number / slug seen in pickup availability to its address and… |
| [`apple/store-pickup-availability`](../models/apple/store-pickup-availability.md) | ~0.01 | sync | Checking where a stocked Apple product can be picked up. |
| [`applytojob/discover-employers`](../models/applytojob/discover-employers.md) | ~0.01 | sync | When you do not know an employer's subdomain, or want employers hiring for a title across the whole platform. |
| [`applytojob/get-application-questions`](../models/applytojob/get-application-questions.md) | ~0.01 | sync | The cheapest way to learn what an application requires beyond the standard contact and resume fields; ids match the… |
| [`applytojob/get-job`](../models/applytojob/get-job.md) | ~0.01 | sync | When you have a job_id from list_jobs or search_jobs, or a pasted https://<employer>.applytojob.com/apply/<job_id>/... |
| [`applytojob/list-jobs`](../models/applytojob/list-jobs.md) | ~0.01 | sync | Start here with an employer subdomain (the <employer> in <employer>.applytojob.com) or a pasted board URL to enumerate… |
| [`applytojob/search-jobs`](../models/applytojob/search-jobs.md) | ~0.01 | sync | When you need JazzHR's own keyword match or a filter by state, city or employment type instead of a substring over… |
| [`apps-calbar-ca/get-attorney`](../models/apps-calbar-ca/get-attorney.md) | ~0.01 | sync | Verify a specific California attorney's license status and discipline record once you have a bar_number from… |
| [`apps-calbar-ca/list-search-options`](../models/apps-calbar-ca/list-search-options.md) | ~0.01 | sync | Before a structured search_attorneys call when you need a county, specialty, language or practice-area code. |
| [`apps-calbar-ca/search-attorneys`](../models/apps-calbar-ca/search-attorneys.md) | ~0.01 | sync | Start here to find a bar_number for `get_attorney`, to verify that a named person holds a California law license, or… |
| [`apps-calbar-ca/search-provisional-lawyers`](../models/apps-calbar-ca/search-provisional-lawyers.md) | ~0.01 | sync | Verify a provisionally licensed lawyer (license numbers look like PL-492436) or list the provisional lawyers a… |
| [`apps-fcc/get-application-exhibits`](../models/apps-fcc/get-application-exhibits.md) | ~0.01 | sync | After search_authorizations or lookup_fcc_id, with a row's application_id and fcc_id, to list test reports, photos,… |
| [`apps-fcc/get-application-grant`](../models/apps-fcc/get-application-grant.md) | ~0.01 | sync | After search_authorizations or lookup_fcc_id, with a row's application_id and fcc_id, for the authorized technical… |
| [`apps-fcc/list-tcbs`](../models/apps-fcc/list-tcbs.md) | ~0.01 | sync | List FCC-recognized Telecommunication Certification Bodies, scopes, and contact details by filtering on TCB code,… |
| [`apps-fcc/list-test-firms`](../models/apps-fcc/list-test-firms.md) | ~0.01 | sync | To find accredited test laboratories recognized by the FCC, by name or city. |
| [`apps-fcc/lookup-fcc-id`](../models/apps-fcc/lookup-fcc-id.md) | ~0.01 | sync | When you have an FCC ID (from a device label) and want its filings and their application_id for exhibits and grant… |
| [`apps-fcc/search-authorizations`](../models/apps-fcc/search-authorizations.md) | ~0.01 | sync | To find FCC equipment authorization filings by grantee, applicant, date range or technical filters; use lookup_fcc_id… |
| [`apps-fcc/search-grantees`](../models/apps-fcc/search-grantees.md) | ~0.01 | sync | To resolve a company to its grantee code(s) before an FCC ID search, or to look up who holds a grantee code. |
| [`aptoide/app`](../models/aptoide/app.md) | ~0.01 | sync | Metadata for one Android package on Aptoide: latest APK (version name/code, size, md5, min SDK, signing certificate,… |
| [`aptoide/search`](../models/aptoide/search.md) | ~0.01 | sync | Search Aptoide's Android APK catalog by keyword (app name, developer or package fragment). |
| [`aptoide/versions`](../models/aptoide/versions.md) | ~0.01 | sync | Version history for one Android package: the APK uploads Aptoide holds across its stores, newest first, each with… |
| [`arbeitsagentur-de/get-salary-stats`](../models/arbeitsagentur-de/get-salary-stats.md) | ~0.002 | sync | Get gross monthly salary percentiles, median earnings, and skill levels from German Entgeltatlas data using a 5-digit… |
| [`arbeitsagentur-de/search-jobs`](../models/arbeitsagentur-de/search-jobs.md) | ~0.002 | sync | Finding active job postings in Germany and DACH listed on Bundesagentur für Arbeit Jobsuche. |
| [`arbeitsagentur-de/search-occupations`](../models/arbeitsagentur-de/search-occupations.md) | ~0.002 | sync | Looking up official German occupation names and BERUFENET IDs. |
| [`arcgis/describe-layer`](../models/arcgis/describe-layer.md) | ~0.01 | sync | Before query_layer: find the right layer id in a service and the exact field names and codes for a where clause… |
| [`arcgis/query-layer`](../models/arcgis/query-layer.md) | ~0.01 | sync | Search public ArcGIS layers using layer URLs, SQL where clauses, or coordinates to return tabular attribute records… |
| [`arcgis/search-datasets`](../models/arcgis/search-datasets.md) | ~0.01 | sync | Find which public ArcGIS layer holds the data (a county's parcels or zoning, FEMA flood zones, a park's trails, a… |
| [`archives/get-1950-census-page`](../models/archives/get-1950-census-page.md) | ~0.002 | sync | Listing everyone on a 1950 census schedule page (a household and its neighbours) after search_1950_census, or from a… |
| [`archives/get-record`](../models/archives/get-record.md) | ~0.002 | sync | Fetching complete archival metadata and digitized image/file URLs for a specific NARA Catalog NAID. |
| [`archives/search-1950-census`](../models/archives/search-1950-census.md) | ~0.002 | sync | Finding a person or household in the 1950 US federal census for genealogy or family history research; the only free,… |
| [`archives/search-records`](../models/archives/search-records.md) | ~0.002 | sync | Searching US National Archives historical documents, federal records, photographs, treaties, and digitized archival… |
| [`archlinux/get-news-article`](../models/archlinux/get-news-article.md) | ~0.002 | sync | Reading the full text of a specific Arch Linux news announcement or manual intervention guide. |

Page 3 of 52 · [All api ranges](../INDEX.md#api) · [Previous page](api-2.md) · [Next page](api-4.md)
