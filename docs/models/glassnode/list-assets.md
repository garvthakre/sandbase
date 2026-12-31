# Glassnode Asset Directory API: pricing, parameters and code examples

`glassnode/list-assets` · data API · Glassnode · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/glassnode.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=glassnode%2Flist-assets#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find Glassnode's asset id for a coin or token by name, or list which assets have a data category.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=glassnode%2Flist-assets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=glassnode%2Flist-assets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "glassnode/list-assets"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('glassnode/list-assets', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("glassnode/list-assets", {});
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
	result, err := c.Run(ctx, "glassnode/list-assets", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/glassnode/list-assets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `query` | string |  | Case-insensitive substring matched against id, symbol and name.  |
| `offset` | number |  | Offset.  |
| `category` | string |  | Keep assets whose categories contain this value (case-insensitive), e.g. exchanges, options, on-chain.  |
| `asset_type` | string |  | Keep assets of this Glassnode asset type (case-insensitive), e.g. BLOCKCHAIN, TOKEN.  |

## Details

This API returns Glassnode's catalog of tracked crypto assets, including their identifiers, symbols, contract addresses, and supported data categories. Requests can filter results by asset type, data category, or a text query matching asset names and symbols, or execute with an empty body to paginate through the full catalog.

### Use cases

- Look up Glassnode asset identifiers by token symbol or name to prepare metric queries.
- List all assets that support specific data categories such as on-chain, futures, or options.
- Retrieve contract addresses, decimal precision, and network deployment details for tokens.
- Map Glassnode assets to external identifiers on CoinGecko, CoinMarketCap, and CCData.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/glassnode/list-assets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asset_type` | string | No | Keep assets of this Glassnode asset type (case-insensitive), e.g. BLOCKCHAIN, TOKEN. |
| `category` | string | No | Keep assets whose categories contain this value (case-insensitive), e.g. exchanges, options, on-chain. |
| `limit` | number | No | Limit. |
| `offset` | number | No | Offset. |
| `query` | string | No | Case-insensitive substring matched against id, symbol and name. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "assets": [
    {
      "asset_type": "TOKEN",
      "blockchains": [
        {
          "address": "7atgF8KQo4wJrD5ATGX7t1V2zVvykPJbFfNeVf1icFv1",
          "blockchain": "SOL",
          "decimals": 2,
          "on_chain_support": true
        }
      ],
      "categories": [
        "exchanges"
      ],
      "default_network": "sol",
      "external_ids": {
        "ccdata": "12834",
        "coingecko": "catwifhat-2",
        "coinmarketcap": "8977"
      },
      "id": "$CWIF",
      "logo_url": "https://cdn.glassnode.com/images/crypto-icons/$cwif/$cwif_small.webp",
      "name": "catwifhat",
      "semantic_tags": [
        "memeToken"
      ],
      "studio_url": "https://studio.glassnode.com/dashboards/asset-overview?a=$CWIF",
      "symbol": "CWIF"
    }
  ],
  "limit": 50,
  "next_offset": 50,
  "observed_at_ms": 1798474877934,
  "offset": 0,
  "total": 2086,
  "url": "https://api.glassnode.com/v1/metadata/assets"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `assets[].id` | Unique Glassnode identifier for the asset, often prefixed with a dollar sign for tokens. |
| `assets[].symbol` | Trading ticker symbol associated with the asset. |
| `assets[].asset_type` | Classification of the asset, such as TOKEN or BLOCKCHAIN. |
| `assets[].categories[]` | Data domains available for the asset, such as on-chain, spot, futures, options, or exchanges. |
| `assets[].blockchains[].address` | Smart contract address for the token on the specified blockchain. |
| `assets[].blockchains[].on_chain_support` | Boolean indicating whether Glassnode tracks on-chain metrics for this network deployment. |
| `assets[].external_ids` | Object containing corresponding identifiers for CCData, CoinGecko, and CoinMarketCap. |
| `total` | Total count of assets matching the specified filter criteria. |
| `next_offset` | Offset integer to supply in the subsequent request to fetch the next page of results. |

### Notes

- Pagination is handled via `limit` and `offset`, and the response provides `next_offset` for traversing pages.
- The `query`, `asset_type`, and `category` filters are case-insensitive; searches with no matching assets return an empty `assets` array instead of an error.
- Once you obtain an asset ID, you can use [glassnode/get-asset](get-asset.md) to inspect an individual asset or [glassnode/list-metrics](list-metrics.md) to discover applicable metrics.
- Data comes from Glassnode and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/glassnode/list-assets.json`](../../../catalog/models/glassnode/list-assets.json) · Store page: https://www.sandbase.ai/model/glassnode/list-assets
