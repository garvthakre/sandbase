# Microsoft Ad Library Ads Get API: pricing, parameters and code examples

`microsoft-ad-library/ads-get` · data API · Microsoft Ad Library · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/microsoft-ad-library.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=microsoft-ad-library%2Fads-get#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Read one Bing ad with its details: first and last date it served in the EU or EEA, its total EU impressions as a range (such as 500K - 1M), its share of impressions by country, and the targeting types used.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=microsoft-ad-library%2Fads-get#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=microsoft-ad-library%2Fads-get#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "microsoft-ad-library/ads-get", "adId": "82738628275660"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('microsoft-ad-library/ads-get', {'adId': '82738628275660'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("microsoft-ad-library/ads-get", {
  "adId": "82738628275660"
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
	result, err := c.Run(ctx, "microsoft-ad-library/ads-get", sandbase.Params{
		"adId": "82738628275660",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/microsoft-ad-library/ads-get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `adId` | string | yes | Ad id from ads/search.  |

## Details

One ad with AdDetails.

### When to use

Read one Bing ad with its details: first and last date it served in the EU or EEA, its total EU impressions as a range (such as 500K - 1M), its share of impressions by country, and the targeting types used. 1 credit per call.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/microsoft-ad-library/ads-get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"adId": "82738628275660"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `adId` | string | Yes | Ad id from ads/search. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "@odata.context": "https://adlibrary.api.bingads.microsoft.com/api/v1/$metadata#Ads(AdDetails(ImpressionsByCountry(),Targets()))/$entity",
  "AdDetails": {
    "EndDate": "2026-01-21",
    "ImpressionsByCountry": [
      {
        "Country": "Austria",
        "ImpressionShare": "0.0%"
      }
    ],
    "PaidForByName": null,
    "RejectionJson": null,
    "StartDate": "2024-08-27",
    "Targets": [
      {
        "TargetType": "Location",
        "UsedForExclusion": false
      }
    ],
    "TotalImpressionsRange": "250K - 500K"
  },
  "AdId": 82738628275660,
  "AdvertiserId": 4295018816,
  "AdvertiserName": "Lovable Italy S.R.L.",
  "AssetJson": "",
  "Description": "Scopri l'abbigliamento intimo Lovable per sentirti bene.. Scopri i nuovissimi arrivi Lovable®.",
  "DestinationUrl": "http://www.lovable.it",
  "DisplayUrl": "www.lovable.it",
  "Title": "Intimo Donna - Novità Donna - L'Atelier Collection"
}
```

### Notes

- Data comes from Microsoft Ad Library and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/microsoft-ad-library/ads-get.json`](../../../catalog/models/microsoft-ad-library/ads-get.json) · Store page: https://www.sandbase.ai/model/microsoft-ad-library/ads-get
