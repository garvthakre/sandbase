# GlobeNewswire latest press releases Latest API: pricing, parameters and code examples

`globenewswire/latest` · data API · GlobeNewswire latest press releases · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/globenewswire-latest-press-releases.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=globenewswire%2Flatest#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Polling GlobeNewswire for new press releases, site-wide, for public companies, by subject (earnings, M&A, dividends, clinical studies, class actions...) or by industry (technology, health care, banks...).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=globenewswire%2Flatest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=globenewswire%2Flatest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "globenewswire/latest"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('globenewswire/latest', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("globenewswire/latest", {});
console.log(result.output ?? result.outputs ?? result);
```

**Go** · [Set up the Go module](../../../sdk/go) and save as `main.go`. Run with `go run .`.

```go
package main

import (
	"context"
	"encoding/json"
	"log"
	"os"
	"time"

	sandbase "github.com/sandbaseai/sandbase/sdk/go"
)

func main() {
	c, err := sandbase.NewClient("")
	if err != nil {
		log.Fatal(err)
	}
	ctx, cancel := context.WithTimeout(context.Background(), 15*time.Minute)
	defer cancel()
	result, err := c.Run(ctx, "globenewswire/latest", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/globenewswire/latest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum items (1-100). A GlobeNewswire feed holds 20 releases.  |
| `since` | string |  | RFC 3339 date-time; return only items with publishedAt at or after it.  |
| `filter` | string |  | GlobeNewswire feed to read. Omit for the site-wide feed of all releases (/RssFeed). "orgclass:1": News about Public Companies (/RssFeed/orgclass/1). "subject:<code>": one subject feed (/RssFeed/subjectcode/<code>): 1…  |
| `publishedSince` | string |  | Alias of since. When both are given the later instant applies.  |

## Details

This endpoint returns the latest press releases published on GlobeNewswire, sorted newest first and deduplicated by URL. It reads from GlobeNewswire RSS feeds, returning metadata such as the title, publication timestamp, and canonical link. Requests accept optional parameters to filter by subject code, industry code, public company status, or minimum publication time.

### Use cases

- Poll for site-wide breaking news and general corporate press releases in real time.
- Track public company disclosures, regulatory filings, and earnings announcements using subject filters.
- Monitor sector-specific industry updates such as biotechnology, energy, or retail.
- Retrieve new release URLs to pass directly to downstream parsers for full-text extraction.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/globenewswire/latest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `filter` | string | No | GlobeNewswire feed to read. Omit for the site-wide feed of all releases (/RssFeed). "orgclass:1": News about Public Companies (/RssFeed/orgclass/1). "subject:<code>": one subject feed (/RssFeed/subjectcode/<code>): 1 Advisory; 2 Annual Meetings & Shareholder Rights; 3 Analyst Recommendations; 4 Arts & Entertainment; 5 Bankruptcy; 6 Bond Market News; 7 Business Contracts; 8 Calendar Of Events; 9 Company Announcement; 10 Company Regulatory Filings; 11 Directors And Officers; 12 Dividend Reports And Estimates; 13 Earnings Releases And Operating Results; 14 Economic Research And Reports; 15 Fashion; 16 Feature Article; 17 Financing Agreements; 18 Food; 19 Government News; 20 Health; 21 Initial Public Offerings; 22 Insider's Buy/Sell; 23 Joint Venture; 24 Law & Legal Issues; 25 Licensing Agreements; 26 Lifestyle; 27 Mergers And Acquisitions; 28 Other News; 29 Partnerships; 30 Patents; 31 Pre-Release Comments; 32 Product / Services Announcement; 33 Proxy Statements And Analysis; 34 Politics; 35 Religion; 36 Research Analysis And Reports; 37 Restructuring / Recapitalization; 38 Sports; 39 Stock Market News; 40 Tax Issues/Accounting; 41 Trade Show; 42 Travel; 43 Technical Analysis; 57 Changes In Share Capital And Votes; 58 Changes In Company's Own Shares; 59 Major Shareholder Announcements; 61 Corporate Action; 62 Net Asset Value; 63 Prospectus/Announcement Of Prospectus; 64 Mutual Fund Information; 65 Annual Report; 66 Interim Information; 67 Management Statements; 68 Trading Information; 69 First North Announcement; 70 Exchange Announcement; 71 Changes To Observation Segment; 72 Press Releases; 73 Regulatory Information; 74 Bonds Market Information; 75 Derivative Market Information; 76 Equity Market Information; 77 Exchange Members; 78 Exchange News; 79 First North Information; 80 Investment Fund Information; 81 Market Research Reports; 82 Warrants And Certificates; 83 Investment Opinion; 84 Class Action; 85 European Regulatory News; 86 Management Changes; 87 Philanthropy; 88 Contests/Awards; 89 Conference Calls/ Webcasts; 90 Clinical Study; 91 Environmental, Social, And Governance Criteria. "industry:<ICB code>": one industry feed (/RssFeed/industry/<code>): 1 Energy; 35 Real Estate; 533 Exploration and Production; 537 Integrated Oil and Gas; 573 Oil Equipment and Services; 577 Pipelines; 583 Renewable Energy Equipment; 587 Alternative Fuels; 1000 Basic Materials; 1353 Commodity Chemicals; 1357 Specialty Chemicals; 1733 Forestry; 1737 Paper; 1753 Aluminum; 1755 Nonferrous Metals; 1757 Iron and Steel; 1771 Coal; 1773 Diamonds and Gemstones; 1775 General Mining; 1777 Gold Mining; 1779 Platinum and Precious Metals; 2000 Industrials; 2353 Building Materials and Fixtures; 2357 Heavy Construction; 2713 Aerospace; 2717 Defense; 2723 Containers and Packaging; 2727 Diversified Industrials; 2733 Electrical Components and Equipment; 2737 Electronic Equipment; 2753 Commercial Vehicles and Trucks; 2757 Industrial Machinery; 2771 Delivery Services; 2773 Marine Transportation; 2775 Railroads; 2777 Transportation Services; 2779 Trucking; 2791 Business Support Services; 2793 Business Training and Employment Agencies; 2795 Financial Administration; 2797 Industrial Suppliers; 2799 Waste and Disposal Services; 3000 Consumer Goods; 3353 Automobiles; 3355 Auto Parts; 3357 Tires; 3533 Brewers; 3535 Distillers and Vintners; 3537 Soft Drinks; 3573 Farming and Fishing; 3577 Food Products; 3722 Durable Household Products; 3724 Nondurable Household Products; 3726 Furnishings; 3728 Home Construction; 3743 Consumer Electronics; 3745 Recreational Products; 3747 Toys; 3763 Clothing and Accessories; 3765 Footwear; 3767 Personal Products; 3785 Tobacco; 4000 Health Care; 4533 Health Care Providers; 4535 Medical Equipment; 4537 Medical Supplies; 4573 Biotechnology; 4577 Pharmaceuticals; 5000 Consumer Services; 5333 Drug Retailers; 5337 Food Retailers and Wholesalers; 5371 Apparel Retailers; 5373 Broadline Retailers; 5375 Home Improvement Retailers; 5377 Specialized Consumer Services; 5379 Specialty Retailers; 5553 Broadcasting and Entertainment; 5555 Media Agencies; 5557 Publishing; 5751 Airlines; 5752 Gambling; 5753 Hotels; 5755 Recreational Services; 5757 Restaurants and Bars; 5759 Travel and Tourism; 6000 Telecommunications; 6535 Fixed Line Telecommunications; 6575 Mobile Telecommunications; 7000 Utilities; 7535 Conventional Electricity; 7537 Alternative Electricity; 7573 Gas Distribution; 7575 Multiutilities; 7577 Water; 8000 Financials; 8355 Banks; 8532 Full Line Insurance; 8534 Insurance Brokers; 8536 Property and Casualty Insurance; 8538 Reinsurance; 8575 Life Insurance; 8633 Real Estate Holding and Development; 8637 Real Estate Services; 8671 Industrial and Office REITs; 8672 Retail REITs; 8673 Residential REITs; 8674 Diversified REITs; 8675 Specialty REITs; 8676 Mortgage REITs; 8677 Hotel and Lodging REITs; 8771 Asset Managers and Custodians; 8773 Consumer Finance; 8775 Specialty Finance; 8777 Investment Services; 8779 Mortgage Finance; 8985 Equity Investment Instruments; 8995 Nonequity Investment Instruments; 9000 Technology; 9533 Computer Services; 9535 Internet; 9537 Software; 9572 Computer Hardware; 9574 Electronic Office Equipment; 9576 Semiconductors; 9578 Telecommunications Equipment; 10102020 Production Technology Equipment; 20102020 Medical Services; 20103020 Cannabis Producers; 30201030 Financial Data Providers; 30202000 Diversified Financial Services; 30204000 Closed End Investments; 30205000 Open End and Miscellaneous Investment Vehicles; 35101010 Real Estate Holding and Development; 35102010 Health Care REITs; 35102020 Industrial REITs; 35102025 Infrastructure REITs; 35102030 Office REITs; 35102050 Storage REITs; 35102060 Timber REITs; 35102070 Other Specialty REITs; 40101010 Auto Services; 50101010 Construction; 50101015 Engineering and Contracting Services; 50101020 Building, Roofing, Wallboard and Plumbing; 50101025 Building Climate Control; 50101030 Cement; 50101035 Building Materials Other; 50202010 Electrical Components; 50202020 Electronic Equipment Control and Filter; 50202025 Electronic Equipment Gauges and Meters; 50202030 Electronic Equipment Pollution Control; 50202040 Electronic Equipment Other; 50203010 Paints and Coatings; 50203015 Plastics; 50203020 Glass; 50204000 Machinery Industrial; 50204010 Machinery Agricultural; 50204020 Machinery Construction and Handling; 50204030 Machinery Engines; 50204040 Machinery Tools; 50204050 Machinery Specialty; 50205015 Transaction Processing Services; 50205020 Professional Business Support Services; 50205025 Business Training and Employment Agencies; 50205030 Forms and Bulk Printing Services; 50205040 Security Services; 50206015 Commercial Vehicles and Parts; 50206025 Railroad Equipment; 50206050 Commercial Vehicle Equipment Leasing; 55101000 Diversified Materials; 55101020 Textile Products; 55102015 Metal Fabricating; 55102040 Copper; 55201000 Chemicals Diversified; 55201010 Chemicals and Synthetic Fibers; 55201015 Fertilizers. |
| `limit` | number | No | Maximum items (1-100). A GlobeNewswire feed holds 20 releases. |
| `publishedSince` | string | No | Alias of since. When both are given the later instant applies. |
| `since` | string | No | RFC 3339 date-time; return only items with publishedAt at or after it. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "publishedAt": "2026-12-28T15:42:00Z",
      "source": "globenewswire",
      "title": "LULU Investor Alert: Lululemon Athletica Inc. Securities Class Action Notice - Contact Levi & Korsinsky",
      "url": "https://www.globenewswire.com/news-release/2026/12/28/3427753/3080/en/lulu-investor-alert-lululemon-athletica-inc-securities-class-action-notice-contact-levi..."
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | The list of press release items returned from the selected feed. |
| `items[].publishedAt` | The publication date and time formatted as an RFC 3339 UTC timestamp. |
| `items[].source` | The wire service source identifier, which is consistently set to "globenewswire". |
| `items[].title` | The headline of the press release. |
| `items[].url` | The canonical web URL pointing to the published release on GlobeNewswire. |

### Notes

- Each feed returns up to 20 items per request regardless of any limit set.
- Filtering by publication time using `since` (or `publishedSince`) returns an empty list rather than an error if no releases have occurred since that timestamp.
- Pass an item's `url` to [globenewswire/release](release.md) to fetch the full text and body content of the press release.
- Data comes from GlobeNewswire latest press releases and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/globenewswire/latest.json`](../../../catalog/models/globenewswire/latest.json) · Store page: https://www.sandbase.ai/model/globenewswire/latest
