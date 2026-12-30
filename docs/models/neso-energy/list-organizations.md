# National Energy System Operator List Organizations API: pricing, parameters and code examples

`neso-energy/list-organizations` · data API · National Energy System Operator · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/national-energy-system-operator.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=neso-energy%2Flist-organizations#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering valid organization slugs and topic categories for search_datasets.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=neso-energy%2Flist-organizations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=neso-energy%2Flist-organizations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "neso-energy/list-organizations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('neso-energy/list-organizations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("neso-energy/list-organizations", {});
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
	result, err := c.Run(ctx, "neso-energy/list-organizations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/neso-energy/list-organizations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum organizations to return (default 25, max 100).  |
| `query` | string |  | Optional case-insensitive filter matched against organization slug, title, or description.  |
| `offset` | number |  | Zero-based pagination offset (default 0).  |

## Details

This API lists organizations and data domains available on the National Energy System Operator (NESO) Data Portal, such as ancillary services, balancing costs, and carbon intensity. It accepts optional parameters for text-based filtering and pagination to limit or offset the returned records.

### Use cases

- Retrieve valid organization slugs to filter results in the dataset search API.
- Browse available energy data categories along with descriptions of the topics they cover.
- Check the total number of datasets published under each organizational domain.
- Search for specific energy topics by keyword across organization titles, slugs, and descriptions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/neso-energy/list-organizations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum organizations to return (default 25, max 100). |
| `offset` | number | No | Zero-based pagination offset (default 0). |
| `query` | string | No | Optional case-insensitive filter matched against organization slug, title, or description. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "item_count": 16,
  "items": [
    {
      "description": "Data on services that balance demand and supply including Fast Reserve, Firm Frequency Response and STOR.",
      "id": "487b7d6e-ddc8-47bf-8746-425ad687e768",
      "name": "ancillary-services",
      "package_count": 31,
      "title": "Ancillary services"
    }
  ],
  "limit": 25,
  "offset": 0,
  "source_url": "https://api.neso.energy/api/3/action/organization_list?all_fields=true",
  "total": 16
}
```

### Response fields

| Field | Meaning |
|---|---|
| `item_count` | The number of organization records returned in the current response. |
| `items[].id` | The unique UUID identifier for the organization. |
| `items[].name` | The URL-friendly slug of the organization, used as an identifier in downstream queries. |
| `items[].title` | The human-readable display title of the organization or data category. |
| `items[].description` | A text summary describing the data and services categorized under this organization. |
| `items[].package_count` | The total number of datasets published under this organization. |
| `limit` | The maximum number of records requested to be returned per page. |
| `offset` | The zero-based index offset applied to the result set. |
| `total` | The total count of organizations matching the request criteria. |

### Notes

- Pagination is controlled using `limit` (default 25, maximum 100) and `offset` (default 0).
- The optional `query` parameter performs a case-insensitive search across the organization's name, title, and description fields.
- Organization slugs obtained from `items[].name` can be used to scope queries in [neso-energy/search-datasets](search-datasets.md).
- Data comes from National Energy System Operator and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/neso-energy/list-organizations.json`](../../../catalog/models/neso-energy/list-organizations.json) · Store page: https://www.sandbase.ai/model/neso-energy/list-organizations
