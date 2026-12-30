# Statistics Poland Search Variables API: pricing, parameters and code examples

`stat-gov-pl/search-variables` · data API · Statistics Poland · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/statistics-poland.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=stat-gov-pl%2Fsearch-variables#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Search the Statistics Poland Local Data Bank for statistical variables by keyword. Get matching variable IDs, names, units, and subject codes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=stat-gov-pl%2Fsearch-variables#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=stat-gov-pl%2Fsearch-variables#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "stat-gov-pl/search-variables", "query": "unemployment"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('stat-gov-pl/search-variables', {'query': 'unemployment'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("stat-gov-pl/search-variables", {
  "query": "unemployment"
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
	result, err := c.Run(ctx, "stat-gov-pl/search-variables", sandbase.Params{
		"query": "unemployment",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/stat-gov-pl/search-variables` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lang` | string |  | Response language: 'en' (default) or 'pl'.  |
| `page` | number |  | Zero-based page index (default 0).  |
| `limit` | number |  | Page size (default 15).  |
| `query` | string | yes | Keyword to search variable names (e.g. 'population').  |

## Details

This API searches the Statistics Poland Local Data Bank (BDL) for statistical variables matching a provided keyword. It requires a text query and accepts optional language selection and pagination parameters. Responses return matching variables with their numeric identifiers, descriptive names, measurement units, and subject codes.

### Use cases

- Find variable IDs for specific unemployment or labor metrics before retrieving time-series data.
- Discover available demographic and population variables in the Local Data Bank.
- Check the unit of measurement and aggregation level for specific economic indicators.
- Build a search autocomplete interface for exploring Polish national statistics.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/stat-gov-pl/search-variables" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"limit": 10, "query": "unemployment"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `lang` | string | No | Response language: 'en' (default) or 'pl'. |
| `limit` | number | No | Page size (default 15). |
| `page` | number | No | Zero-based page index (default 0). |
| `query` | string | Yes | Keyword to search variable names (e.g. 'population'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "lang": "en",
  "page": 0,
  "query": "unemployment",
  "total_records": 458,
  "variables": [
    {
      "id": 3298,
      "level": 5,
      "measure_unit": "person",
      "name": "total - persons entitled to unemployment benefit",
      "subject_id": "P1364"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `lang` | Language code of the returned variable names and metadata, such as 'en' or 'pl'. |
| `page` | Zero-based index of the current results page. |
| `query` | Search keyword submitted in the request. |
| `total_records` | Total number of variables matching the search term across all pages. |
| `variables[]` | Array of statistical variables matching the search query. |
| `variables[].id` | Unique numeric identifier for the variable, used to query data endpoints. |
| `variables[].level` | Numeric code indicating the territorial or aggregation level of the variable. |
| `variables[].measure_unit` | Unit of measurement associated with the variable values, such as 'person'. |
| `variables[].name` | Descriptive title of the variable in the requested language. |
| `variables[].subject_id` | Identifier of the thematic subject category the variable belongs to. |

### Notes

- Pagination is zero-based via the 'page' parameter and defaults to a 'limit' of 15 records per request.
- The 'lang' parameter determines whether labels are returned in English ('en') or Polish ('pl').
- Pass the returned 'variables[].id' values to [stat-gov-pl/get-variable-data](get-variable-data.md) to fetch statistical observations.
- Data comes from Statistics Poland and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/stat-gov-pl/search-variables.json`](../../../catalog/models/stat-gov-pl/search-variables.json) · Store page: https://www.sandbase.ai/model/stat-gov-pl/search-variables
