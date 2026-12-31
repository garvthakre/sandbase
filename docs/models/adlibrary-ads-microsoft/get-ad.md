# Microsoft Ad Library Advertisement Details API: pricing, parameters and code examples

`adlibrary-ads-microsoft/get-ad` · data API · Microsoft Ad Library · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/microsoft-ad-library.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=adlibrary-ads-microsoft%2Fget-ad#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use with an ad_id from search_ads, or a https://adlibrary.ads.microsoft.com/ad/<id> link, to answer how long an ad has run, how many impressions it got and where.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=adlibrary-ads-microsoft%2Fget-ad#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=adlibrary-ads-microsoft%2Fget-ad#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "adlibrary-ads-microsoft/get-ad", "ad_id": 71056221548107}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('adlibrary-ads-microsoft/get-ad', {'ad_id': 71056221548107})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("adlibrary-ads-microsoft/get-ad", {
  "ad_id": 71056221548107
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
	result, err := c.Run(ctx, "adlibrary-ads-microsoft/get-ad", sandbase.Params{
		"ad_id": 71056221548107,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/adlibrary-ads-microsoft/get-ad` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Pasted ad page URL, https://adlibrary.ads.microsoft.com/ad/<id> (exclusive with ad_id).  |
| `ad_id` | number |  | Ad Library ad id.  |

## Details

This API retrieves the full record for a single Microsoft Ad Library ad, including its copy, creative assets, destination URLs, serving dates, and targeting parameters. It accepts either a numeric ad identifier or a direct Microsoft Ad Library ad URL as input.

### Use cases

- Inspect the image assets, headline, and destination URL used in a specific ad.
- Determine how long an ad has been active by comparing its start and end dates.
- Examine the geographic share of impressions across EU and EEA countries.
- Identify targeting criteria such as age, gender, or location exclusions applied to the campaign.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/adlibrary-ads-microsoft/get-ad" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ad_id": 71056221548107}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `ad_id` | number | No | Ad Library ad id. |
| `url` | string | No | Pasted ad page URL, https://adlibrary.ads.microsoft.com/ad/<id> (exclusive with ad_id). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "ad_id": 71056221548107,
  "advertiser_id": 4295000301,
  "advertiser_name": "Karavel Comptabilité Fournisseurs",
  "advertiser_url": "https://adlibrary.ads.microsoft.com/advertiser/4295000301",
  "assets": [
    {
      "height": 628,
      "type": "Image",
      "url": "https://www.bing.com/th?id=OADD2.7696665621510_10MAFH6YRAGV62604U&pid=21.2",
      "width": 1200
    }
  ],
  "description": "Découvrez les îles grecques avec nos offres tout compris. Vol + Hôtel inclus !",
  "destination_url": "https://www.promovacances.com/vacances-sejour-hotel/voyage-grece/",
  "display_url": "www.promovacances.com",
  "end_date": "2026-12-26",
  "impressions_by_country": [
    {
      "country": "Belgium",
      "country_code": "BE",
      "impression_share": "0.0%",
      "share_percent": 0
    }
  ],
  "impressions_high": 250000000,
  "impressions_low": 100000000,
  "impressions_range": "100M - 250M",
  "observed_at_ms": 1798477880180,
  "paid_for_by": null,
  "restriction": null,
  "start_date": "2025-12-05",
  "targeting": [
    {
      "type": "Gender",
      "used_for_exclusion": false
    }
  ],
  "title": "Hôtels et Resorts 3* à 5*",
  "url": "https://adlibrary.ads.microsoft.com/ad/71056221548107"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `ad_id` | Unique numeric identifier of the ad. |
| `assets[].url` | Direct URL pointing to an ad creative image. |
| `destination_url` | Landing page URL users are directed to after clicking the ad. |
| `start_date` | Date when the ad was first observed serving, in YYYY-MM-DD format. |
| `end_date` | Date when the ad was last observed serving, in YYYY-MM-DD format. |
| `impressions_range` | Estimated range of total impressions served, measured exclusively within the EU/EEA. |
| `impressions_by_country[].share_percent` | Integer percentage representing the country's share of total EU/EEA impressions. |
| `targeting[].used_for_exclusion` | Boolean indicating whether the specified targeting category was applied to exclude users. |

### Notes

- The `ad_id` and `url` parameters are mutually exclusive; pass exactly one in the request body.
- Impression figures reflect coarse estimate bands (such as '100M - 250M') and only count delivery within EU and EEA member states.
- Querying an unknown or inactive identifier returns a `not_found` error status.
- To find IDs to pass to this endpoint, use [adlibrary-ads-microsoft/search-ads](search-ads.md).
- Data comes from Microsoft Ad Library and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/adlibrary-ads-microsoft/get-ad.json`](../../../catalog/models/adlibrary-ads-microsoft/get-ad.json) · Store page: https://www.sandbase.ai/model/adlibrary-ads-microsoft/get-ad
