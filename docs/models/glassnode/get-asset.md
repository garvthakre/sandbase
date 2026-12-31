# Glassnode Asset Coverage API: pricing, parameters and code examples

`glassnode/get-asset` · data API · Glassnode · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/glassnode.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=glassnode%2Fget-asset#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Confirm an asset id and see which data categories Glassnode covers for it before listing its metrics.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=glassnode%2Fget-asset#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=glassnode%2Fget-asset#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "glassnode/get-asset", "asset": "BTC"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('glassnode/get-asset', {'asset': 'BTC'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("glassnode/get-asset", {
  "asset": "BTC"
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
	result, err := c.Run(ctx, "glassnode/get-asset", sandbase.Params{
		"asset": "BTC",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/glassnode/get-asset` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `asset` | string | yes | Glassnode asset id (ticker), case-insensitive. Pattern: ^[A-Za-z0-9$._-]+$.  |

## Details

This API returns metadata for a single cryptocurrency asset tracked by Glassnode, including its symbols, supported data categories, external identifiers, and classification tags. It requires a single case-insensitive asset identifier such as a ticker symbol. If the specified identifier does not exist, the API returns a not_found error.

### Use cases

- Check which data categories, such as exchanges or on-chain data, Glassnode covers for an asset before fetching metrics.
- Map Glassnode asset identifiers to external IDs on CoinGecko, CoinMarketCap, and CCData.
- Fetch display assets such as the official name and hosted icon URL for user interfaces.
- Categorize tokens by their technical architecture using semantic tags like layer1Token or proofOfWork.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/glassnode/get-asset" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"asset": "BTC"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asset` | string | Yes | Glassnode asset id (ticker), case-insensitive. Pattern: ^[A-Za-z0-9$._-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "asset_type": "BLOCKCHAIN",
  "blockchains": [],
  "categories": [
    "dat"
  ],
  "default_network": null,
  "external_ids": {
    "ccdata": "1",
    "coingecko": "bitcoin",
    "coinmarketcap": "1"
  },
  "id": "BTC",
  "logo_url": "https://cdn.glassnode.com/images/crypto-icons/btc/btc_small.webp",
  "name": "Bitcoin",
  "observed_at_ms": 1798474876982,
  "semantic_tags": [
    "layer1Token"
  ],
  "studio_url": "https://studio.glassnode.com/dashboards/asset-overview?a=BTC",
  "symbol": "BTC",
  "url": "https://api.glassnode.com/v1/metadata/assets?filter=asset.id%3D%3D%22BTC%22"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The primary Glassnode asset identifier, typically matching the main ticker symbol. |
| `name` | The full common name of the cryptocurrency or token. |
| `asset_type` | The structural type of the asset, such as BLOCKCHAIN. |
| `categories[]` | Data domains covered by Glassnode for this asset, such as exchanges or efts. |
| `external_ids.coingecko` | The slug identifier used for this asset on CoinGecko. |
| `external_ids.coinmarketcap` | The numeric ID string assigned to this asset on CoinMarketCap. |
| `observed_at_ms` | The timestamp indicating when the metadata record was captured, expressed in Unix milliseconds. |
| `semantic_tags[]` | Descriptive classification labels defining features such as consensus mechanism or platform type. |
| `logo_url` | Direct URL to the asset's icon image hosted on Glassnode's CDN. |

### Notes

- The `asset` parameter is case-insensitive and must match the pattern `^[A-Za-z0-9$._-]+$`.
- If the requested asset ID is not supported by Glassnode, the endpoint responds with `not_found`.
- To retrieve all valid asset symbols prior to calling this endpoint, use [glassnode/list-assets](list-assets.md).
- Once an asset and its supported categories are verified, find available metric endpoints using [glassnode/list-metrics](list-metrics.md).
- Data comes from Glassnode and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/glassnode/get-asset.json`](../../../catalog/models/glassnode/get-asset.json) · Store page: https://www.sandbase.ai/model/glassnode/get-asset
