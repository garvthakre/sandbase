# Google Ads Transparency Political Creatives API: pricing, parameters and code examples

`google/ads-transparency-political-ads` · data API · Google · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/google.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=google%2Fads-transparency-political-ads#inspect)

**Price:** $0.011 per run in this example (actual price may vary) · **Modes:** sync

List election and political ads from the Google Ads Transparency Center for specified regions, advertisers, or keywords. Returns ad creatives, estimated impressions, spend ranges, and active run dates.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.011 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.011)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=google%2Fads-transparency-political-ads#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=google%2Fads-transparency-political-ads#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "google/ads-transparency-political-ads", "region": "US"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('google/ads-transparency-political-ads', {'region': 'US'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("google/ads-transparency-political-ads", {
  "region": "US"
});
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
	result, err := c.Run(ctx, "google/ads-transparency-political-ads", sandbase.Params{
		"region": "US",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/google/ads-transparency-political-ads` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | Sort order: last_shown puts the most recently shown first (the default), impressions the most shown, spend the highest spend.  |
| `spend` | string |  | Optional: spend bands in the region's currency, comma-separated; in US dollars they are 0-100, 100-1k, 1k-5k, 5k-10k, 10k-50k, 50k-100k, 100k-250k, 250k-500k, 500k-1m, 1m-3m, 3m+. When filtering by spend, region must…  |
| `format` | string |  | Keep only one ad format: text, image or video.  |
| `region` | string | yes | The region: a two-letter country code, or EU for the 27 EU member states; separate several with commas, such as US,IN. US includes US overseas territories. Countries with political ad data: US, GB, AR, AU, BR, CL, IL,…  |
| `keyword` | string |  | Words in the advertiser's name or domain, such as nike, up to 100 characters.  |
| `page_token` | string |  | Page token. Leave it out for the first page, then pass back the previous response's next_page_token exactly as received, with the other parameters unchanged. Each page counts as one call; the last page has no…  |
| `impressions` | string |  | Optional: impression bands, comma-separated: 0-1k, 1k-10k, 10k-50k, 50k-100k, 100k-250k, 250k-500k, 500k-1m, 1m-2500k, 2500k-5m, 5m-10m, 10m+.  |
| `advertiser_id` | string |  | An advertiser ID starting with AR, such as AR16735076323512287233 (the advertiser_id on ads and advertiser_search rows), or a Transparency Center advertiser link. Other forms are rejected before any charge.  |
| `shown_end_date` | string |  | Optional: the last day the ads were shown, YYYY-MM-DD, inclusive; not before shown_start_date.  |
| `shown_start_date` | string |  | Optional: the first day the ads were shown, YYYY-MM-DD, inclusive.  |

## Details

This API retrieves political and election advertisements displayed across Google platforms, including ad URLs, estimated spend, impressions, and date ranges. It requires a region parameter and accepts optional filters for advertisers, keywords, formats, spend tiers, and date ranges. Results are returned with pagination support and can be sorted by recency, impressions, or spend.

### Use cases

- Track ad spend ranges and audience reach for political candidates during election cycles.
- Monitor competitor messaging and creative strategies across specific geographic regions.
- Audit regulatory transparency compliance for political ad disclosures in supported countries.
- Analyze historical run dates and media formats used by issue-advocacy groups.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/google/ads-transparency-political-ads" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"region": "US"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `region` | string | Yes | The region: a two-letter country code, or EU for the 27 EU member states; separate several with commas, such as US,IN. US includes US overseas territories. Countries with political ad data: US, GB, AR, AU, BR, CL, IL, IN, MX, NZ, TW, ZA, and each of the 27 EU member states. Other countries return zero counts or an empty list. |
| `advertiser_id` | string | No | An advertiser ID starting with AR, such as AR16735076323512287233 (the advertiser_id on ads and advertiser_search rows), or a Transparency Center advertiser link. Other forms are rejected before any charge. |
| `format` | string | No | Keep only one ad format: text, image or video. |
| `impressions` | string | No | Optional: impression bands, comma-separated: 0-1k, 1k-10k, 10k-50k, 50k-100k, 100k-250k, 250k-500k, 500k-1m, 1m-2500k, 2500k-5m, 5m-10m, 10m+. |
| `keyword` | string | No | Words in the advertiser's name or domain, such as nike, up to 100 characters. |
| `page_token` | string | No | Page token. Leave it out for the first page, then pass back the previous response's next_page_token exactly as received, with the other parameters unchanged. Each page counts as one call; the last page has no next_page_token. |
| `shown_end_date` | string | No | Optional: the last day the ads were shown, YYYY-MM-DD, inclusive; not before shown_start_date. |
| `shown_start_date` | string | No | Optional: the first day the ads were shown, YYYY-MM-DD, inclusive. |
| `sort` | string | No | Sort order: last_shown puts the most recently shown first (the default), impressions the most shown, spend the highest spend. |
| `spend` | string | No | Optional: spend bands in the region's currency, comma-separated; in US dollars they are 0-100, 100-1k, 1k-5k, 5k-10k, 10k-50k, 50k-100k, 100k-250k, 250k-500k, 500k-1m, 1m-3m, 3m+. When filtering by spend, region must only hold regions with one currency. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "political_ads",
  "count": 100,
  "next_page_token": "pt1.PGLHq9ggSCx5eoK7A4AXbCPHCTKDeQlWVyRDpjsPySOfL-hv-2D-ffQ67CacDfEMeAsHLxMiLI_70Vg2X1gJ3mLgmTv5uzUGfF1ozCqavKa6Sskii1_MQ4k4NfFbvYKc4iP6pYN2cTrzGkR_QwsmBAK13...",
  "pagination": {
    "has_more": true,
    "page": 1,
    "stop_reason": null
  },
  "platform": "google_ads_transparency",
  "results": [
    {
      "ad_count": 968361,
      "ad_id": "CR07663170852426350593",
      "advertiser_id": "AR05536076986138492929",
      "advertiser_name": "SmartNews International, Inc",
      "collected_at": "2026-12-27T14:50:53+00:00",
      "currency": "USD",
      "first_shown_at": "2026-10-31T01:32:58+00:00",
      "format": "video",
      "impression_count_max": 20000,
      "impression_count_min": 15000,
      "last_shown_at": "2026-12-27T14:20:23+00:00",
      "platform": "google_ads_transparency",
      "preview_url": "https://displayads-formats.googleusercontent.com/ads/preview/content.js?client=ads-integrity-transparency&obfuscatedCustomerId=4944281048&creativeId=83009112...",
      "rank": 1,
      "region_codes": [
        "US"
      ],
      "shown_day_count": 53,
      "spend_max": 400,
      "spend_min": 300,
      "url": "https://adstransparency.google.com/advertiser/AR05536076986138492929/creative/CR07663170852426350593?topic=political&region=US"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `next_page_token` | Pagination token used in subsequent requests to retrieve the next set of results. |
| `results[].ad_id` | Unique identifier assigned to the specific ad creative. |
| `results[].advertiser_id` | Unique identifier for the advertiser account. |
| `results[].advertiser_name` | Verified entity or legal name of the advertiser. |
| `results[].format` | Media type of the ad, such as video, image, or text. |
| `results[].first_shown_at` | Timestamp indicating when the ad first appeared in the region. |
| `results[].last_shown_at` | Timestamp indicating the most recent display of the ad in the region. |
| `results[].impression_count_min` | Minimum estimated impressions generated by the ad. |
| `results[].spend_max` | Maximum estimated spend allocated to the ad in the local currency. |

### Notes

- Region input accepts two-letter ISO country codes or EU for the 27 EU member states, and multiple codes can be comma-separated.
- Filtering by spend bands requires that all selected regions share the same currency.
- Pagination requires passing the next_page_token value into page_token on subsequent calls while keeping other query parameters identical.
- Requests targeting countries outside the supported political reporting regions return empty lists or zero counts.

### Pricing

$0.011 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/google/ads-transparency-political-ads.json`](../../../catalog/models/google/ads-transparency-political-ads.json) · Store page: https://www.sandbase.ai/model/google/ads-transparency-political-ads
