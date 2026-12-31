# GeckoTerminal Supported Networks API: pricing, parameters and code examples

`geckoterminal/list-networks` · data API · GeckoTerminal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/geckoterminal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=geckoterminal%2Flist-networks#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List all blockchain networks tracked by GeckoTerminal, including network slugs and CoinGecko platform IDs, by querying an optional page number.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=geckoterminal%2Flist-networks#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=geckoterminal%2Flist-networks#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "geckoterminal/list-networks"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('geckoterminal/list-networks', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("geckoterminal/list-networks", {});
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
	result, err := c.Run(ctx, "geckoterminal/list-networks", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/geckoterminal/list-networks` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |

## Details

This API returns a paginated list of all blockchain networks indexed by GeckoTerminal, including their internal network identifiers and corresponding CoinGecko platform IDs. It accepts an optional page number to iterate through results 100 networks at a time.

### Use cases

- Look up valid network ID slugs like 'eth' or 'polygon_pos' required for querying pool and DEX endpoints.
- Map CoinGecko asset platform identifiers to GeckoTerminal network identifiers.
- Populate chain selection dropdowns or filters in multi-chain analytics interfaces.
- Retrieve direct URLs to view network pools on the GeckoTerminal web application.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/geckoterminal/list-networks" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 100,
  "networks": [
    {
      "coingecko_asset_platform_id": "ethereum",
      "id": "eth",
      "name": "Ethereum",
      "url": "https://www.geckoterminal.com/eth/pools"
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798474833133,
  "page": 1,
  "source_url": "https://api.geckoterminal.com/api/v2/networks?page=1"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of network records returned in the current page. |
| `networks[].id` | The unique network identifier used as the network parameter in other GeckoTerminal API endpoints. |
| `networks[].name` | The human-readable display name of the blockchain network. |
| `networks[].coingecko_asset_platform_id` | The corresponding platform identifier used on CoinGecko, or null if unmapped. |
| `networks[].url` | The web URL pointing to the network's pool list on GeckoTerminal. |
| `page` | The current page number returned by the query. |
| `next_page` | The page number for the next set of results, or null when on the final page. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the data was retrieved. |

### Notes

- Results are paginated with a fixed maximum of 100 networks per page.
- Pass the `next_page` value into the `page` query parameter to retrieve the next page of records.
- Network identifiers from `networks[].id` can be used to query DEXes in [geckoterminal/list-dexes](list-dexes.md) or pools in [geckoterminal/list-pools](list-pools.md).
- Data comes from GeckoTerminal and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/geckoterminal/list-networks.json`](../../../catalog/models/geckoterminal/list-networks.json) · Store page: https://www.sandbase.ai/model/geckoterminal/list-networks
