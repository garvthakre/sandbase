# GeckoTerminal Supported DEXes API: pricing, parameters and code examples

`geckoterminal/list-dexes` · data API · GeckoTerminal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/geckoterminal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=geckoterminal%2Flist-dexes#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discover dex ids such as `raydium`, `orca`, `uniswap_v3` for `list_pools` kind=top.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=geckoterminal%2Flist-dexes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=geckoterminal%2Flist-dexes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "geckoterminal/list-dexes", "network": "solana"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('geckoterminal/list-dexes', {'network': 'solana'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("geckoterminal/list-dexes", {
  "network": "solana"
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
	result, err := c.Run(ctx, "geckoterminal/list-dexes", sandbase.Params{
		"network": "solana",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/geckoterminal/list-dexes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `network` | string | yes | GeckoTerminal network id, e.g. `solana`, `eth`, `base`, `bsc` (see list_networks). Pattern: ^[A-Za-z0-9_-]+$.  |

## Details

This API returns the decentralized exchanges (DEXes) tracked by GeckoTerminal on a specified network, including their identifiers and names. It requires a network identifier string and accepts an optional page number for pagination.

### Use cases

- Look up valid DEX identifiers like `raydium` or `orca` to pass into pool listing endpoints.
- Display an exchange selector in a user interface filtered to a selected blockchain network.
- Audit which decentralized exchanges GeckoTerminal actively tracks on a specific chain.
- Direct users to GeckoTerminal's web interface using the provided exchange URLs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/geckoterminal/list-dexes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"network": "solana"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `network` | string | Yes | GeckoTerminal network id, e.g. `solana`, `eth`, `base`, `bsc` (see list_networks). Pattern: ^[A-Za-z0-9_-]+$. |
| `page` | number | No | Page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 40,
  "dexes": [
    {
      "id": "raydium",
      "name": "Raydium",
      "url": "https://www.geckoterminal.com/solana/raydium/pools"
    }
  ],
  "network": "solana",
  "next_page": null,
  "observed_at_ms": 1798474832717,
  "page": 1,
  "source_url": "https://api.geckoterminal.com/api/v2/networks/solana/dexes?page=1"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of DEX entries returned in the current response. |
| `dexes[].id` | The unique DEX identifier string used in downstream pool queries. |
| `dexes[].name` | The display name of the decentralized exchange. |
| `dexes[].url` | The URL to the exchange's pool listing page on GeckoTerminal. |
| `network` | The network identifier matching the requested network parameter. |
| `next_page` | The page number for the next set of results, or null if there are no further pages. |
| `observed_at_ms` | Unix timestamp in milliseconds when the data was retrieved. |
| `page` | The current page number of the paginated result set. |
| `source_url` | The upstream GeckoTerminal API endpoint URL queried to generate the response. |

### Notes

- You can find valid network identifiers such as `solana`, `eth`, or `base` using [geckoterminal/list-networks](list-networks.md).
- Use the returned `dexes[].id` values to query top pools for a specific exchange via [geckoterminal/list-pools](list-pools.md).
- Pagination is controlled using the `page` query parameter, and `next_page` will be null when the last page is reached.
- Data comes from GeckoTerminal and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/geckoterminal/list-dexes.json`](../../../catalog/models/geckoterminal/list-dexes.json) · Store page: https://www.sandbase.ai/model/geckoterminal/list-dexes
