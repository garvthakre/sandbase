# Microsoft Ad Library Search Advertisers API: pricing, parameters and code examples

`adlibrary-ads-microsoft/search-advertisers` · data API · Microsoft Ad Library · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/microsoft-ad-library.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=adlibrary-ads-microsoft%2Fsearch-advertisers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here for 'Bing ads for <brand>' or 'which ads does <company> run on Microsoft Advertising': take the advertiser_id into search_ads.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=adlibrary-ads-microsoft%2Fsearch-advertisers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=adlibrary-ads-microsoft%2Fsearch-advertisers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "adlibrary-ads-microsoft/search-advertisers", "query": "nike"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('adlibrary-ads-microsoft/search-advertisers', {'query': 'nike'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("adlibrary-ads-microsoft/search-advertisers", {
  "query": "nike"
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
	result, err := c.Run(ctx, "adlibrary-ads-microsoft/search-advertisers", sandbase.Params{
		"query": "nike",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/adlibrary-ads-microsoft/search-advertisers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Page size, 1-24 (the API's anonymous maximum).  |
| `query` | string | yes | Advertiser or brand name. Double quotes are not accepted (the API refuses exact-phrase requests).  |
| `continuation` | string |  | Token from a previous page's `continuation` (a result offset). Pattern: ^[0-9]{1,4}$.  |

## Details

This API searches the Microsoft (Bing) Ad Library for advertiser accounts matching a text query. It takes a brand or company name and returns matching advertiser profiles with their IDs, registration countries, verification status, and profile URLs. It is typically used as the initial step to map brand names to IDs for ad creative lookups.

### Use cases

- Convert a company or brand name into a Microsoft Ad Library advertiser ID.
- Check whether an entity has completed Microsoft Advertising identity verification.
- Locate regional subsidiary accounts for multinational companies across different registration countries.
- Obtain the direct Microsoft Ad Library URL for an advertiser profile.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/adlibrary-ads-microsoft/search-advertisers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "nike"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Token from a previous page's `continuation` (a result offset). Pattern: ^[0-9]{1,4}$. |
| `limit` | number | No | Page size, 1-24 (the API's anonymous maximum). |
| `query` | string | Yes | Advertiser or brand name. Double quotes are not accepted (the API refuses exact-phrase requests). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "advertisers": [
    {
      "advertiser_id": 4295000966,
      "country": "Netherlands",
      "name": "Nike - EMEA",
      "url": "https://adlibrary.ads.microsoft.com/advertiser/4295000966",
      "verified": true
    }
  ],
  "continuation": "10",
  "count": 10,
  "observed_at_ms": 1798475133961,
  "offset": 0,
  "query": "nike",
  "total": 18
}
```

### Response fields

| Field | Meaning |
|---|---|
| `advertisers[].advertiser_id` | The unique numerical identifier for the advertiser in the Microsoft Ad Library. |
| `advertisers[].name` | The registered legal or display name of the advertising entity. |
| `advertisers[].country` | The country where the advertiser's account is registered. |
| `advertisers[].url` | The public URL to the advertiser's profile in the Microsoft Ad Library. |
| `advertisers[].verified` | Boolean indicating whether Microsoft has verified the advertiser's identity. |
| `continuation` | A pagination token representing the next offset, passed to the continuation parameter in subsequent calls. |
| `count` | The number of advertiser records returned in the current response. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the search query was executed. |
| `total` | The total count of matching advertiser records found across all pages. |

### Notes

- The query parameter does not accept double quotes; exact-phrase searches are rejected by the upstream service.
- Pagination is controlled by limit (maximum of 24 per request) and the numeric continuation token from previous responses.
- Text matching is loose and includes substrings, so filter by both name and country to select the correct account.
- Pass the resulting advertiser_id into [adlibrary-ads-microsoft/search-ads](search-ads.md) to retrieve their active advertisements.
- Data comes from Microsoft Ad Library and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/adlibrary-ads-microsoft/search-advertisers.json`](../../../catalog/models/adlibrary-ads-microsoft/search-advertisers.json) · Store page: https://www.sandbase.ai/model/adlibrary-ads-microsoft/search-advertisers
