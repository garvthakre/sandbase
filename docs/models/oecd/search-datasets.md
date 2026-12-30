# OECD data and publications Search Datasets API: pricing, parameters and code examples

`oecd/search-datasets` · data API · OECD data and publications · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/oecd-data-and-publications.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=oecd%2Fsearch-datasets#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

First step for any OECD statistics question: find the dataset (crude steel capacity, bilateral trade by HS code, economic outlook, ...) before asking for its structure or observations.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=oecd%2Fsearch-datasets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=oecd%2Fsearch-datasets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "oecd/search-datasets"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('oecd/search-datasets', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("oecd/search-datasets", {});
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
	result, err := c.Run(ctx, "oecd/search-datasets", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/oecd/search-datasets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Free-text search, for example `steel` or `bilateral trade HS`. Optional when `topic` is given.  |
| `start` | number |  | Offset of the first dataset; use `next_start` from the previous page.  |
| `topic` | string |  | Topic facet value from a previous result's `topic_facets[].value` or `datasets[].topics[].value`, for example `0\|Economy#ECO#`.  |
| `language` | string |  | Catalogue language.  |
| `page_size` | number |  | Datasets per page (1-50).  |

## Details

Searches the OECD Data Explorer catalogue of SDMX dataflows by keyword and topic facet. It returns dataset metadata including agency identifiers, dataflow IDs, versions, dimension names, and update timestamps. An empty request body browses the full catalog from the beginning.

### Use cases

- Find dataflow identifiers for specific topics like bilateral trade or steel capacity before querying observations.
- Browse available datasets across economic, tax, and regional policy domains using topic facets.
- Identify the structural dimensions of an OECD dataset before fetching its code lists.
- Track recently updated or indexed dataflows to refresh local statistical caches.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/oecd/search-datasets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `language` | string | No | Catalogue language. |
| `page_size` | number | No | Datasets per page (1-50). |
| `query` | string | No | Free-text search, for example `steel` or `bilateral trade HS`. Optional when `topic` is given. |
| `start` | number | No | Offset of the first dataset; use `next_start` from the previous page. |
| `topic` | string | No | Topic facet value from a previous result's `topic_facets[].value` or `datasets[].topics[].value`, for example `0/Economy#ECO#`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "datasets": [
    {
      "agency_id": "OECD.STI.PIE",
      "data_explorer_url": "https://data-explorer.oecd.org/vis?df[ds]=dsDisseminateFinalDMZ&df[id]=DSD_TIVA_IMGRVA@DF_IMGRVA&df[ag]=OECD.STI.PIE&df[vs]=1.2",
      "dataflow_id": "DSD_TIVA_IMGRVA@DF_IMGRVA",
      "datasource_id": "dsDisseminateFinalDMZ",
      "description": "The origin of value added in gross imports is derived from the OECD’s Inter-Country Input-Output (ICIO) database . The four dimensions link the • imports of ...",
      "dimensions": [
        "Importing area"
      ],
      "indexed_at": "2026-11-16T14:36:34.006Z",
      "last_updated": "2026-11-16T02:11:22.000Z",
      "name": "Trade in Value Added (TiVA) 2026 edition: Origin of value added in gross imports",
      "score": 8.500151,
      "topics": [
        {
          "code": "STI_IND",
          "count": null,
          "level": 1,
          "name": "Industry dynamics and globalisation",
          "path": "Industry, business and entrepreneurship > Industry dynamics and globalisation",
          "value": "1|Industry, business and entrepreneurship#STI#|Industry dynamics and globalisation#STI_IND#"
        }
      ],
      "version": "1.2"
    }
  ],
  "language": "en",
  "next_start": "20",
  "observed_at_ms": 1798475038832,
  "query": "",
  "returned": 20,
  "source_url": "https://dotstat-search.oecd.org/api/search?tenant=oecd",
  "start": 0,
  "topic": null,
  "topic_facets": [
    {
      "code": "ECO",
      "count": 309,
      "level": 0,
      "name": "Economy",
      "path": "Economy",
      "value": "0|Economy#ECO#"
    }
  ],
  "total": 1384
}
```

### Response fields

| Field | Meaning |
|---|---|
| `datasets[].agency_id` | Identifier of the OECD agency or directorate responsible for maintaining the dataflow. |
| `datasets[].dataflow_id` | SDMX dataflow identifier required as input for downstream data queries. |
| `datasets[].version` | Version string of the dataflow definition, such as '1.2'. |
| `datasets[].dimensions[]` | Name of a structural dimension in the dataset, such as 'Reference area' or 'Measure'. |
| `datasets[].last_updated` | UTC timestamp in ISO 8601 format indicating when the dataset was last updated. |
| `datasets[].topics[].value` | Full hierarchical topic facet string that can be passed into the 'topic' request parameter. |
| `topic_facets[].count` | Number of available datasets categorized under this topic facet. |
| `next_start` | String representation of the offset value to supply in 'start' for the next page of results. |
| `total` | Total number of datasets matching the search query or topic filter. |

### Notes

- Pass 'dataflow_id', 'agency_id', and 'version' into [oecd/get-dataset](get-dataset.md) or [oecd/get-observations](get-observations.md) to retrieve structure definitions and raw data points.
- Paginate by setting 'start' to the integer value returned in 'next_start', adjusting 'page_size' up to a maximum of 50.
- Filter by topic by copying exact facet values from 'topic_facets[].value' or 'datasets[].topics[].value', such as '0|Economy#ECO#'.
- Data comes from OECD data and publications and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/oecd/search-datasets.json`](../../../catalog/models/oecd/search-datasets.json) · Store page: https://www.sandbase.ai/model/oecd/search-datasets
