# European Union Official Portal Search Datasets API: pricing, parameters and code examples

`europa-eu/search-datasets` · data API · European Union Official Portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/european-union-official-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=europa-eu%2Fsearch-datasets#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding European open government datasets across energy, climate, finance, transport, and public procurement.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=europa-eu%2Fsearch-datasets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=europa-eu%2Fsearch-datasets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "europa-eu/search-datasets"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('europa-eu/search-datasets', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("europa-eu/search-datasets", {});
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
	result, err := c.Run(ctx, "europa-eu/search-datasets", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/europa-eu/search-datasets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Zero-based page index (default 0).  |
| `limit` | number |  | Maximum datasets to return (default 10).  |
| `query` | string |  | Keyword query (e.g. energy, transport, budget).  |

## Details

This API searches open datasets indexed across European Union institutions and national member-state portals via data.europa.eu. It accepts optional keyword queries, page limits, and page offset numbers to filter dataset records. The response includes an array of matching dataset summaries along with total result counts and catalog metadata.

### Use cases

- Discover public procurement or budget datasets published by EU member states.
- Locate cross-border environmental and climate monitoring data for regional research.
- Automate the retrieval of national transport and vehicle telemetry records.
- Search for housing market and real estate pricing statistics across European municipal catalogs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/europa-eu/search-datasets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum datasets to return (default 10). |
| `page` | number | No | Zero-based page index (default 0). |
| `query` | string | No | Keyword query (e.g. energy, transport, budget). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "items": [
    {
      "catalog_id": "dane-gov-pl",
      "country": "pl",
      "description": "<p>Zestawienie dostępnych lokali w inwestycji Dolina Marzeń w Krzyszkowicach. Dane zawierają kod lokalu, budynek, typ, powierzchnię, cenę brutto, cenę m² bru...",
      "distributions_count": 192,
      "id": "https-dane-gov-pl-pl-dataset-5320-ceny-lokali-dolina-marzen-w-krzyszkowicach",
      "modified": "2026-03-18T12:16:47.273927+00:00",
      "portal_url": "https://data.europa.eu/data/datasets/https-dane-gov-pl-pl-dataset-5320-ceny-lokali-dolina-marzen-w-krzyszkowicach",
      "publisher": "PIĄTKA HOME Spółka z ograniczoną odpowiedzialnością",
      "title": "Ceny lokali – Dolina Marzeń w Krzyszkowicach"
    }
  ],
  "source_url": "https://data.europa.eu/api/hub/search/search?filter=dataset&limit=10&page=0",
  "total": 1892889
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of dataset items returned in the current response page. |
| `total` | The total number of datasets matching the search criteria across all catalogs. |
| `source_url` | The upstream query URL used to retrieve the search results. |
| `items[].id` | The unique dataset identifier, which can be passed to [europa-eu/get-dataset](get-dataset.md) for complete metadata. |
| `items[].title` | The primary title of the dataset as provided by the publishing catalog. |
| `items[].description` | A text summary of the dataset content, which may contain HTML markup. |
| `items[].catalog_id` | The identifier of the contributing catalog or national portal (for example, 'dane-gov-pl'). |
| `items[].country` | The two-letter ISO country code associated with the publishing source (for example, 'pl'). |
| `items[].distributions_count` | The number of downloadable files, APIs, or data distributions attached to the dataset. |
| `items[].modified` | The timestamp indicating when the dataset metadata was last updated, formatted in ISO 8601 with UTC offset. |

### Notes

- Pagination uses zero-based indexing via the 'page' parameter, alongside 'limit' to control the number of records returned per page (defaults to 10).
- The dataset identifier in 'items[].id' can be used with [europa-eu/get-dataset](get-dataset.md) to inspect individual file distributions and access endpoints.
- Dataset titles and descriptions reflect the original submission language of the publishing national or institutional catalog.
- Data comes from European Union Official Portal and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/europa-eu/search-datasets.json`](../../../catalog/models/europa-eu/search-datasets.json) · Store page: https://www.sandbase.ai/model/europa-eu/search-datasets
