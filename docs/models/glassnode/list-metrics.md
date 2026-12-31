# Glassnode Metric Catalog API: pricing, parameters and code examples

`glassnode/list-metrics` · data API · Glassnode · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/glassnode.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=glassnode%2Flist-metrics#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find all available metrics and workbench presets for a target asset. Filter catalog results by group, access tier, entry type, or keyword query.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=glassnode%2Flist-metrics#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=glassnode%2Flist-metrics#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "glassnode/list-metrics", "asset": "BTC"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('glassnode/list-metrics', {'asset': 'BTC'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("glassnode/list-metrics", {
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
	result, err := c.Run(ctx, "glassnode/list-metrics", sandbase.Params{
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

Same call via the path form: `POST /v1/api/glassnode/list-metrics` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `tier` | number |  | Keep entries of this plan tier only: 1 free (guest session), 2 advanced, 3 professional.  |
| `type` | string |  | Keep API-backed metrics or Studio workbench presets only.  |
| `asset` | string | yes | Glassnode asset id (ticker), case-insensitive: BTC, ETH, SOL, USDT, ... Pattern: ^[A-Za-z0-9$._-]+$.  |
| `group` | string |  | Keep entries whose group or subgroup label equals this (case-insensitive), e.g. Exchanges, Exchange Flows, Supply, Indicators.  |
| `limit` | number |  | Limit.  |
| `query` | string |  | Case-insensitive substring matched against key and label, e.g. `exchange` or `Inflow`.  |
| `offset` | number |  | Number of matching entries to skip; use `next_offset` from the previous page.  |

## Details

This endpoint returns the complete catalog of metrics and workbench presets available for a specific asset. It requires a target asset identifier such as BTC or ETH, with optional parameters to filter by group name, access tier, entry type, or search keywords.

### Use cases

- Discover available metric keys for an asset before requesting historical time-series data.
- Filter for metrics available under specific categories such as Exchanges or Supply.
- Find all free-tier metrics accessible on basic plan levels.
- Search for specific metrics matching keywords like inflow, balance, or volume.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/glassnode/list-metrics" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"asset": "BTC"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asset` | string | Yes | Glassnode asset id (ticker), case-insensitive: BTC, ETH, SOL, USDT, ... Pattern: ^[A-Za-z0-9$._-]+$. |
| `group` | string | No | Keep entries whose group or subgroup label equals this (case-insensitive), e.g. Exchanges, Exchange Flows, Supply, Indicators. |
| `limit` | number | No | Limit. |
| `offset` | number | No | Number of matching entries to skip; use `next_offset` from the previous page. |
| `query` | string | No | Case-insensitive substring matched against key and label, e.g. `exchange` or `Inflow`. |
| `tier` | number | No | Keep entries of this plan tier only: 1 free (guest session), 2 advanced, 3 professional. |
| `type` | string | No | Keep API-backed metrics or Studio workbench presets only. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "asset": "BTC",
  "groups": [
    "Addresses"
  ],
  "limit": 100,
  "metrics": [
    {
      "group": "Addresses",
      "key": "addresses.ActiveCount",
      "label": "Active Addresses",
      "studio_url": "https://studio.glassnode.com/charts/addresses.ActiveCount?a=BTC",
      "subgroup": "Address Activity",
      "tier": 1,
      "type": "metric"
    }
  ],
  "next_offset": 100,
  "observed_at_ms": 1798474877144,
  "offset": 0,
  "total": 1089,
  "url": "https://cms.glassnode.com/api/charts/sidebar-v2/BTC"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `asset` | Ticker symbol of the queried asset. |
| `groups[]` | Category name available for organizing metrics on this asset. |
| `metrics[].key` | Unique Studio metric identifier required for downstream metadata and series queries. |
| `metrics[].label` | Display name describing the metric or workbench preset. |
| `metrics[].group` | Primary category grouping for the metric. |
| `metrics[].subgroup` | Secondary category grouping within the primary group. |
| `metrics[].tier` | Minimum required plan tier, where 1 is free, 2 is advanced, and 3 is professional. |
| `metrics[].type` | Entry classification, indicating whether the item is an API-backed metric or a workbench preset. |
| `next_offset` | Offset value to supply in the next request to retrieve the following page of results. |
| `total` | Total number of metrics and presets matching the requested filters. |

### Notes

- Valid asset symbols can be discovered using [glassnode/list-assets](list-assets.md); requesting an uncataloged asset returns a not_found error.
- Results use offset pagination controlled by the limit and offset parameters, advancing via next_offset.
- The tier filter accepts integer values 1 (free), 2 (advanced), and 3 (professional).
- Data comes from Glassnode and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/glassnode/list-metrics.json`](../../../catalog/models/glassnode/list-metrics.json) · Store page: https://www.sandbase.ai/model/glassnode/list-metrics
