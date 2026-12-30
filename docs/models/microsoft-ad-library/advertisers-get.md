# Microsoft Ad Library Advertisers Get API: pricing, parameters and code examples

`microsoft-ad-library/advertisers-get` · data API · Microsoft Ad Library · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/microsoft-ad-library.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=microsoft-ad-library%2Fadvertisers-get#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Read one Microsoft Advertising advertiser by id.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=microsoft-ad-library%2Fadvertisers-get#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=microsoft-ad-library%2Fadvertisers-get#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "microsoft-ad-library/advertisers-get", "advertiserId": "4295350120"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('microsoft-ad-library/advertisers-get', {'advertiserId': '4295350120'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("microsoft-ad-library/advertisers-get", {
  "advertiserId": "4295350120"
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
	result, err := c.Run(ctx, "microsoft-ad-library/advertisers-get", sandbase.Params{
		"advertiserId": "4295350120",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/microsoft-ad-library/advertisers-get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `advertiserId` | string | yes | Advertiser id from advertisers/search, such as 4295350120.  |

## Details

This API retrieves metadata for a single Microsoft Advertising advertiser using their account ID. It requires an advertiser identifier and returns profile details including registered name, country, and verification status.

### Use cases

- Verify the legal entity name and registration country behind a specific ad account.
- Check whether an advertiser has completed Microsoft's advertiser identity verification process.
- Resolve an account ID found in ad disclosures to its parent verified advertiser entity.
- Validate advertiser profile details before querying their historical or active ad campaigns.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/microsoft-ad-library/advertisers-get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"advertiserId": "4295350120"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `advertiserId` | string | Yes | Advertiser id from advertisers/search, such as 4295350120. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "@odata.context": "https://adlibrary.api.bingads.microsoft.com/api/v1/$metadata#Advertisers/$entity",
  "AdvertiserCountry": "United States",
  "AdvertiserId": 4295350120,
  "AdvertiserName": "Lovable Labs Incorporated",
  "IsVerified": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `AdvertiserCountry` | Country or jurisdiction where the advertiser is registered. |
| `AdvertiserId` | Unique numeric identifier assigned to the advertiser. |
| `AdvertiserName` | Official display or legal name of the advertiser. |
| `IsVerified` | Boolean flag indicating whether the advertiser has verified identity status with Microsoft. |

### Notes

- You can find valid identifiers using [microsoft-ad-library/advertisers-search](advertisers-search.md).
- If you submit an ID for a sub-account, the API resolves and returns the parent verified advertiser profile.
- The returned `AdvertiserId` can be passed to [microsoft-ad-library/ads-search](ads-search.md) to inspect their advertisements.
- Data comes from Microsoft Ad Library and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/microsoft-ad-library/advertisers-get.json`](../../../catalog/models/microsoft-ad-library/advertisers-get.json) · Store page: https://www.sandbase.ai/model/microsoft-ad-library/advertisers-get
