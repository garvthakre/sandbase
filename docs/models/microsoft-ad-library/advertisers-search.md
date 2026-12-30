# Microsoft Ad Library Advertisers Search API: pricing, parameters and code examples

`microsoft-ad-library/advertisers-search` · data API · Microsoft Ad Library · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/microsoft-ad-library.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=microsoft-ad-library%2Fadvertisers-search#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Find the Microsoft Advertising advertiser id for a company name, before listing its Bing ads with ads/search.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=microsoft-ad-library%2Fadvertisers-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=microsoft-ad-library%2Fadvertisers-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "microsoft-ad-library/advertisers-search", "searchText": "Lovable"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('microsoft-ad-library/advertisers-search', {'searchText': 'Lovable'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("microsoft-ad-library/advertisers-search", {
  "searchText": "Lovable"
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
	result, err := c.Run(ctx, "microsoft-ad-library/advertisers-search", sandbase.Params{
		"searchText": "Lovable",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/microsoft-ad-library/advertisers-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `top` | number |  | Advertisers per page, 1 to 24. The API defaults to 3.  |
| `skip` | number |  | Advertisers to skip, for the next page.  |
| `searchText` | string | yes | Advertiser name to search for, such as Lovable.  |

## Details

This API searches for registered Microsoft Advertising advertiser accounts matching a text query. It takes a company name search term with optional pagination parameters and returns a list of matching advertisers. Each record includes the account's advertiser ID, registered country, official name, and verification status.

### Use cases

- Look up a company's advertiser ID before fetching its creative assets with the ad search endpoint.
- Distinguish between regional entities sharing a brand name using country and verification tags.
- Confirm whether a competitor has a verified advertiser account on the Microsoft Advertising network.
- Power company search autocomplete within a competitive intelligence dashboard.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/microsoft-ad-library/advertisers-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"searchText": "Lovable"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `searchText` | string | Yes | Advertiser name to search for, such as Lovable. |
| `top` | number | No | Advertisers per page, 1 to 24. The API defaults to 3. |
| `skip` | number | No | Advertisers to skip, for the next page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "@odata.context": "https://adlibrary.api.bingads.microsoft.com/api/v1/$metadata#Advertisers",
  "@odata.count": 4,
  "value": [
    {
      "AdvertiserCountry": "United States",
      "AdvertiserId": 4295350120,
      "AdvertiserName": "Lovable Labs Incorporated",
      "IsVerified": true
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `value[]` | Array of advertiser profiles matching the search text. |
| `value[].AdvertiserCountry` | Registered country name of the advertiser entity. |
| `value[].AdvertiserId` | Unique numeric identifier for the advertiser account. |
| `value[].AdvertiserName` | Full registered legal or trade name of the advertiser. |
| `value[].IsVerified` | Boolean flag indicating if Microsoft has validated the advertiser's identity. |

### Notes

- Results are paginated using `top` (integer from 1 to 24, defaults to 3) and `skip` (zero-based offset).
- Because different businesses may share identical trade names, check `AdvertiserCountry` and `IsVerified` to identify the correct profile.
- Pass the returned `AdvertiserId` into [microsoft-ad-library/ads-search](ads-search.md) to query their active Bing advertisements.
- Data comes from Microsoft Ad Library and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/microsoft-ad-library/advertisers-search.json`](../../../catalog/models/microsoft-ad-library/advertisers-search.json) · Store page: https://www.sandbase.ai/model/microsoft-ad-library/advertisers-search
