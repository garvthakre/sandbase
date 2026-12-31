# Microsoft Ad Library Advertiser Details API: pricing, parameters and code examples

`adlibrary-ads-microsoft/get-advertiser` · data API · Microsoft Ad Library · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/microsoft-ad-library.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=adlibrary-ads-microsoft%2Fget-advertiser#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use to check who is behind an ad (advertiser_id from search_ads or get_ad) or a https://adlibrary.ads.microsoft.com/advertiser/<id> link.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=adlibrary-ads-microsoft%2Fget-advertiser#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=adlibrary-ads-microsoft%2Fget-advertiser#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "adlibrary-ads-microsoft/get-advertiser", "advertiser_id": 4295000966}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('adlibrary-ads-microsoft/get-advertiser', {'advertiser_id': 4295000966})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("adlibrary-ads-microsoft/get-advertiser", {
  "advertiser_id": 4295000966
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
	result, err := c.Run(ctx, "adlibrary-ads-microsoft/get-advertiser", sandbase.Params{
		"advertiser_id": 4295000966,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/adlibrary-ads-microsoft/get-advertiser` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Pasted advertiser page URL, https://adlibrary.ads.microsoft.com/advertiser/<id> (exclusive with advertiser_id).  |
| `advertiser_id` | number |  | Ad Library advertiser id.  |

## Details

This API retrieves profile details for an advertiser in the Microsoft Ad Library, including verification status, legal or display name, and country of registration. It accepts either a numeric advertiser ID or a direct Microsoft Ad Library advertiser page URL.

### Use cases

- Identify the legal organization behind an ad discovered through ad search endpoints.
- Resolve child advertiser account IDs to their verified parent advertiser profile.
- Confirm whether a competitor or vendor has completed advertiser identity verification.
- Extract structured advertiser metadata from a pasted Microsoft Ad Library profile link.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/adlibrary-ads-microsoft/get-advertiser" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"advertiser_id": 4295000966}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `advertiser_id` | number | No | Ad Library advertiser id. |
| `url` | string | No | Pasted advertiser page URL, https://adlibrary.ads.microsoft.com/advertiser/<id> (exclusive with advertiser_id). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "advertiser_id": 4295000966,
  "country": "Netherlands",
  "name": "Nike - EMEA",
  "observed_at_ms": 1798477883314,
  "requested_id": 4295000966,
  "url": "https://adlibrary.ads.microsoft.com/advertiser/4295000966",
  "verified": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `advertiser_id` | The canonical advertiser ID in the Microsoft Ad Library, which maps to the parent ID if verified. |
| `country` | The country where the advertiser is registered. |
| `name` | The advertiser name, showing their legal entity name when verified. |
| `observed_at_ms` | Unix timestamp in milliseconds when the advertiser profile was recorded. |
| `requested_id` | The advertiser ID originally supplied in the request query. |
| `url` | The direct public URL to the advertiser page on the Microsoft Ad Library. |
| `verified` | Boolean indicating whether Microsoft has completed identity verification for this advertiser. |

### Notes

- Pass either advertiser_id or url; the two parameters are mutually exclusive.
- When a verified account is queried, advertiser_id resolves to its parent verified organization and can differ from requested_id.
- Unrecognized advertiser IDs or URLs return a not found error.
- Advertiser IDs can be sourced from [adlibrary-ads-microsoft/search-advertisers](search-advertisers.md) or extracted from individual ads returned by [adlibrary-ads-microsoft/get-ad](get-ad.md).
- Data comes from Microsoft Ad Library and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/adlibrary-ads-microsoft/get-advertiser.json`](../../../catalog/models/adlibrary-ads-microsoft/get-advertiser.json) · Store page: https://www.sandbase.ai/model/adlibrary-ads-microsoft/get-advertiser
