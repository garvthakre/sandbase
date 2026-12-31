# Glassnode Outages and Caveats API: pricing, parameters and code examples

`glassnode/list-outages` · data API · Glassnode · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/glassnode.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=glassnode%2Flist-outages#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Check whether Glassnode flags a caveat for a metric or asset before relying on its values (deprecated protocols, exchange balance estimates, migrated contracts).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=glassnode%2Flist-outages#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=glassnode%2Flist-outages#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "glassnode/list-outages"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('glassnode/list-outages', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("glassnode/list-outages", {});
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
	result, err := c.Run(ctx, "glassnode/list-outages", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/glassnode/list-outages` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `asset` | string |  | Keep notices that name this asset (case-insensitive) or apply to all assets. Pattern: ^[A-Za-z0-9$._-]+$.  |

## Details

This API returns published data-quality notices, outage reports, and metric caveats from Glassnode. Each notice includes the impacted assets, metric codes, exchange scopes, explanatory messages, and lifecycle timestamps. Requests can optionally be filtered to a single asset identifier.

### Use cases

- Verify whether a metric has known estimation caveats before integrating it into automated valuation models.
- Check if an asset has undergone a contract migration or protocol upgrade that disrupts historical tracking.
- Detect whether exchange-specific balance anomalies stem from known reporting limitations or true market movements.
- Display warning banners in analytics dashboards when users view affected assets or metric series.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/glassnode/list-outages" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asset` | string | No | Keep notices that name this asset (case-insensitive) or apply to all assets. Pattern: ^[A-Za-z0-9$._-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "asset": null,
  "notices": [
    {
      "assets": [
        "ETH"
      ],
      "created_at": "2023-05-05T13:34:26.355Z",
      "exchange": "*",
      "id": "h87gqgeo4f6dum8arkf27qft",
      "message": "Please note that this metric does not reflect the current amount of staked value, but instead monitors the cumulative amount that has been deposited to the E...",
      "metric_codes": [
        "eth2.DepositedByProviderVolumeSum"
      ],
      "network": null,
      "published_at": "2023-05-05T13:34:45.747Z",
      "updated_at": "2025-10-16T13:47:11.151Z"
    }
  ],
  "observed_at_ms": 1798474876509,
  "total": 9,
  "url": "https://cms.glassnode.com/api/metric-outages"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `asset` | The asset ticker used to filter the request, or null if no filter was provided. |
| `notices[].id` | Unique string identifier for the notice entry. |
| `notices[].assets[]` | Asset ticker symbols affected by this notice. |
| `notices[].exchange` | Exchange identifier affected by the notice, or an asterisk (*) if it applies to all exchanges. |
| `notices[].metric_codes[]` | List of Glassnode Studio metric identifiers impacted by the notice, or an asterisk (*) if all metrics are affected. |
| `notices[].message` | Text explanation describing the data issue, methodology caveat, or protocol limitation. |
| `notices[].published_at` | ISO 8601 timestamp recording when the notice was published. |
| `total` | Total count of notices included in the response. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the notice feed was retrieved. |

### Notes

- The optional `asset` parameter accepts a single asset symbol matching pattern `^[A-Za-z0-9$._-]+$` and matches case-insensitively.
- Querying an asset with no active notices returns an empty `notices` array rather than an error.
- An asterisk (`*`) in `exchange` or `metric_codes[]` indicates that the caveat applies across all exchanges or all metrics for the given asset.
- To validate metric names found in `metric_codes`, refer to [glassnode/list-metrics](list-metrics.md).
- Data comes from Glassnode and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/glassnode/list-outages.json`](../../../catalog/models/glassnode/list-outages.json) · Store page: https://www.sandbase.ai/model/glassnode/list-outages
