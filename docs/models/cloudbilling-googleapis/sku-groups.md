# Google Cloud SKU list prices Sku Groups API: pricing, parameters and code examples

`cloudbilling-googleapis/sku-groups` · data API · Google Cloud SKU list prices · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/google-cloud-sku-list-prices.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cloudbilling-googleapis%2Fsku-groups#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Enumerate the group slugs to feed sku_group.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cloudbilling-googleapis%2Fsku-groups#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cloudbilling-googleapis%2Fsku-groups#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cloudbilling-googleapis/sku-groups"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cloudbilling-googleapis/sku-groups', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cloudbilling-googleapis/sku-groups", {});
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
	result, err := c.Run(ctx, "cloudbilling-googleapis/sku-groups", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cloudbilling-googleapis/sku-groups` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `offset` | number |  | Offset.  |

## Details

This API returns the index of curated Google Cloud SKU groups, providing the display name, identifier slug, and documentation URL for each group. It accepts optional offset and limit parameters to page through the full collection of groups.

### Use cases

- Enumerate all valid SKU group slugs to iterate through detailed group pricing using [cloudbilling-googleapis/sku-group](sku-group.md).
- Map Google Cloud SKU group names to their corresponding web documentation URLs.
- Audit available Google Cloud service categories and commitment groups across the platform.
- Build a local catalog of SKU group metadata for automated cost tracking and categorization.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cloudbilling-googleapis/sku-groups" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `offset` | number | No | Offset. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "groups": [
    {
      "name": "3rd Party Software",
      "slug": "3rd-party-software",
      "url": "https://cloud.google.com/skus/sku-groups/3rd-party-software"
    }
  ],
  "next_cursor": "100",
  "observed_at_ms": 1798475645609,
  "offset": 0,
  "publication_id": "sku-groups:1059aa11ad06f051",
  "retrieved_at": "2026-12-28T16:34:05Z",
  "source_url": "https://cloud.google.com/skus/sku-groups",
  "total": 621
}
```

### Response fields

| Field | Meaning |
|---|---|
| `groups[]` | List of SKU group objects returned in the current page. |
| `groups[].name` | The human-readable display name of the SKU group. |
| `groups[].slug` | The URL-safe string identifier for the group, used as an input to group-specific endpoints. |
| `groups[].url` | The official Google Cloud web page URL for this SKU group. |
| `next_cursor` | The offset value for retrieving the next page of results, represented as a string. |
| `offset` | The starting zero-indexed position of the items returned in this response. |
| `retrieved_at` | The timestamp when the data was retrieved from the source, formatted as an ISO 8601 UTC string. |
| `total` | The total number of available SKU groups across all pages. |

### Notes

- Pagination is controlled using the numeric `offset` and `limit` parameters, with `next_cursor` providing the next offset index.
- The dataset originates from a single document index of 621 groups that is sliced into pages.
- Use the extracted `slug` values to query individual SKU listings in [cloudbilling-googleapis/sku-group](sku-group.md).
- Data comes from Google Cloud SKU list prices and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cloudbilling-googleapis/sku-groups.json`](../../../catalog/models/cloudbilling-googleapis/sku-groups.json) · Store page: https://www.sandbase.ai/model/cloudbilling-googleapis/sku-groups
