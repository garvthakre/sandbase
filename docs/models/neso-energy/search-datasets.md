# National Energy System Operator Search Datasets API: pricing, parameters and code examples

`neso-energy/search-datasets` · data API · National Energy System Operator · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/national-energy-system-operator.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=neso-energy%2Fsearch-datasets#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding NESO Great Britain electricity demand forecasts, carbon intensity, balancing costs, ancillary services, or transmission datasets.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=neso-energy%2Fsearch-datasets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=neso-energy%2Fsearch-datasets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "neso-energy/search-datasets"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('neso-energy/search-datasets', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("neso-energy/search-datasets", {});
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
	result, err := c.Run(ctx, "neso-energy/search-datasets", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/neso-energy/search-datasets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `tag` | string |  | Optional tag filter (e.g. Forecast, Demand, National).  |
| `limit` | number |  | Maximum datasets to return (default 20, max 100).  |
| `query` | string |  | Optional search keywords (e.g. demand, carbon intensity, balancing, wind).  |
| `offset` | number |  | Zero-based pagination offset (default 0).  |
| `organization` | string |  | Optional NESO organization/category slug from list_organizations (e.g. demand, ancillary-services, balancing).  |

## Details

This API searches and returns metadata for open energy datasets published by the UK National Energy System Operator (NESO). It accepts optional search terms, tags, organization filters, and pagination parameters to narrow results. When called without parameters, it returns the standard list of available datasets ordered by the default catalog index.

### Use cases

- Locate datasets containing Great Britain electricity demand forecasts and historical transmission records.
- Identify open data collections relating to ancillary services and balancing platform operations.
- Find generation forecast series such as medium-term wind output at the national or BMU level.
- Look up dataset identifiers and names required to fetch detailed metadata or datastore resources.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/neso-energy/search-datasets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum datasets to return (default 20, max 100). |
| `offset` | number | No | Zero-based pagination offset (default 0). |
| `organization` | string | No | Optional NESO organization/category slug from list_organizations (e.g. demand, ancillary-services, balancing). |
| `query` | string | No | Optional search keywords (e.g. demand, carbon intensity, balancing, wind). |
| `tag` | string | No | Optional tag filter (e.g. Forecast, Demand, National). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "item_count": 20,
  "items": [
    {
      "id": "769ec53a-9940-4df3-a867-6fa62d483097",
      "metadata_created": "2025-09-29T14:03:32.861910",
      "metadata_modified": "2026-12-28T16:01:23.482499",
      "name": "obp-reserve-availability-utilisation-price",
      "notes": "NESO publishes non-BM Reserve Availability MW and Utilisation Price data declared by Service Providers to Open Balancing Platform (OBP) system. This informat...",
      "num_resources": 1,
      "organization": "Ancillary services",
      "tags": [
        "Ancillary"
      ],
      "title": "Open Balancing Platform (OBP) - Non-BM Reserve Availability MW and Utilisation Price",
      "url": "https://www.neso.energy/data-portal/obp-reserve-availability-utilisation-price"
    }
  ],
  "limit": 20,
  "offset": 0,
  "source_url": "https://api.neso.energy/api/3/action/package_search?rows=20&start=0",
  "total": 131
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | The total number of datasets matching the search criteria across the entire catalog. |
| `item_count` | The number of dataset records returned in the current response page. |
| `limit` | The maximum number of dataset records requested for the response. |
| `offset` | The zero-based pagination index indicating where this batch of records starts. |
| `items[].id` | The unique UUID assigned to the dataset package. |
| `items[].name` | The URL-friendly slug identifier for the dataset, used in direct API lookups. |
| `items[].title` | The human-readable display title of the dataset. |
| `items[].notes` | A text description explaining the scope, source, and contents of the dataset. |
| `items[].organization` | The name of the NESO functional category or publishing group associated with the dataset. |
| `items[].num_resources` | The total count of accessible data files or resource tables contained within the dataset. |

### Notes

- Results can be paginated using `limit` (up to 100, defaulting to 20) and a zero-based `offset`.
- Filtering by organization slug requires valid category identifiers, which can be discovered using [neso-energy/list-organizations](list-organizations.md).
- The dataset slug from `items[].name` or ID from `items[].id` can be used to retrieve full resource listings via [neso-energy/get-dataset](get-dataset.md).
- Data comes from National Energy System Operator and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/neso-energy/search-datasets.json`](../../../catalog/models/neso-energy/search-datasets.json) · Store page: https://www.sandbase.ai/model/neso-energy/search-datasets
