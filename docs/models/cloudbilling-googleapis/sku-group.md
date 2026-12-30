# Google Cloud SKU list prices Sku Group API: pricing, parameters and code examples

`cloudbilling-googleapis/sku-group` · data API · Google Cloud SKU list prices · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/google-cloud-sku-list-prices.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cloudbilling-googleapis%2Fsku-group#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List member SKUs and service mappings for a Google Cloud SKU group using a group slug. Access SKU identifiers, descriptions, and group display names.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cloudbilling-googleapis%2Fsku-group#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cloudbilling-googleapis%2Fsku-group#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cloudbilling-googleapis/sku-group", "group_slug": "on-demand-e2-vms"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cloudbilling-googleapis/sku-group', {'group_slug': 'on-demand-e2-vms'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cloudbilling-googleapis/sku-group", {
  "group_slug": "on-demand-e2-vms"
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
	result, err := c.Run(ctx, "cloudbilling-googleapis/sku-group", sandbase.Params{
		"group_slug": "on-demand-e2-vms",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cloudbilling-googleapis/sku-group` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `offset` | number |  | Offset.  |
| `group_slug` | string | yes | Path segment from sku_groups, e.g. `on-demand-e2-vms`. Pattern: ^[a-z0-9][a-z0-9-]{0,120}$.  |

## Details

This endpoint returns membership details for a Google Cloud SKU group, including its display name and member SKU entries with their service mappings. It requires a `group_slug` parameter and accepts optional `limit` and `offset` parameters for pagination. The response provides SKU identifiers and descriptions without pricing rates.

### Use cases

- Resolve a curated group identifier like on-demand-e2-vms into its complete list of SKU IDs.
- Map all SKUs in a predefined group to their parent Google Cloud service names and IDs.
- Track when individual SKUs were added to a specific SKU group.
- Extract SKU IDs to fetch current list pricing through cloudbilling-googleapis/records-get.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cloudbilling-googleapis/sku-group" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"group_slug": "on-demand-e2-vms"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `group_slug` | string | Yes | Path segment from sku_groups, e.g. `on-demand-e2-vms`. Pattern: ^[a-z0-9][a-z0-9-]{0,120}$. |
| `limit` | number | No | Limit. |
| `offset` | number | No | Offset. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "group_name": "On-Demand E2 VMs",
  "group_slug": "on-demand-e2-vms",
  "next_cursor": null,
  "observed_at_ms": 1798475643960,
  "offset": 0,
  "published_at": "2026-12-10T18:02:47Z",
  "retrieved_at": "2026-12-28T16:34:03Z",
  "rows": [
    {
      "date_added": "October 7, 2022",
      "description": "E2 Custom Instance Core running in APAC",
      "service_id": "6F81-5844-456A",
      "service_name": "Compute Engine",
      "sku_id": "F1F0-D469-8A46",
      "source_url": "https://cloud.google.com/skus/?currency=USD&filter=F1F0-D469-8A46"
    }
  ],
  "source_url": "https://cloud.google.com/skus/sku-groups/on-demand-e2-vms",
  "total_rows": 156
}
```

### Response fields

| Field | Meaning |
|---|---|
| `group_name` | Display name of the SKU group. |
| `group_slug` | URL-friendly identifier for the SKU group matching the input parameter. |
| `total_rows` | Total number of member SKUs present in this group. |
| `offset` | Starting row index used for the current page. |
| `rows[].sku_id` | Unique alphanumeric identifier for the SKU. |
| `rows[].description` | Text description of the SKU, usually noting instance type and location. |
| `rows[].service_id` | Unique alphanumeric identifier of the associated Google Cloud service. |
| `rows[].service_name` | Display name of the associated Google Cloud service. |
| `rows[].date_added` | Calendar date when the SKU was added to the group, formatted as Month Day, Year. |

### Notes

- The `group_slug` must match the pattern `^[a-z0-9][a-z0-9-]{0,120}$`; requests for unknown slugs return a `not_found` error.
- Use `offset` and `limit` to page through member rows up to `total_rows`.
- This endpoint only lists group membership; retrieve rate cards and tier pricing using [cloudbilling-googleapis/records-get](records-get.md).
- Data comes from Google Cloud SKU list prices and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cloudbilling-googleapis/sku-group.json`](../../../catalog/models/cloudbilling-googleapis/sku-group.json) · Store page: https://www.sandbase.ai/model/cloudbilling-googleapis/sku-group
