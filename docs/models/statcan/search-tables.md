# Statistics Canada Table Search API: pricing, parameters and code examples

`statcan/search-tables` · data API · Statistics Canada · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/statistics-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=statcan%2Fsearch-tables#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find the table for a topic (CPI, population estimates, labour force, farm cash receipts) or to resolve a table number; then call table_metadata for its dimensions or table_data for values.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=statcan%2Fsearch-tables#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=statcan%2Fsearch-tables#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "statcan/search-tables", "query": "consumer price index monthly"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('statcan/search-tables', {'query': 'consumer price index monthly'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("statcan/search-tables", {
  "query": "consumer price index monthly"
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
	result, err := c.Run(ctx, "statcan/search-tables", sandbase.Params{
		"query": "consumer price index monthly",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/statcan/search-tables` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `query` | string | yes | Words to find in the table title (all must match, any order), or a table / CANSIM id.  |
| `offset` | number |  | Rows to skip; the previous page's next_offset.  |
| `frequency` | string |  | Only tables published at this frequency.  |
| `include_archived` | boolean |  | Also return archived tables that are no longer updated.  |

## Details

The Statistics Canada Search Tables API searches and filters the full catalog of Statistics Canada data tables. It accepts a search query matching English or French titles, table IDs, or legacy CANSIM identifiers, with optional filters for publication frequency and archived status. Responses return matched table identifiers, publication dates, titles, and release metadata.

### Use cases

- Find the `product_id` for key indicators like the Consumer Price Index, unemployment rate, or GDP.
- Resolve legacy CANSIM identifiers or dotted table IDs into canonical product IDs for downstream queries.
- Filter active or archived tables by specific reporting frequencies such as monthly or annual releases.
- Identify available table date ranges and recent release timestamps before requesting full data sets.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/statcan/search-tables" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "consumer price index monthly"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `frequency` | string | No | Only tables published at this frequency. |
| `include_archived` | boolean | No | Also return archived tables that are no longer updated. |
| `limit` | number | No | Limit. |
| `offset` | number | No | Rows to skip; the previous page's next_offset. |
| `query` | string | Yes | Words to find in the table title (all must match, any order), or a table / CANSIM id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Source: Statistics Canada. Reproduced and distributed on an \"as is\" basis under the Statistics Canada Open Licence.",
  "count": 2,
  "frequency": null,
  "include_archived": false,
  "limit": 20,
  "next_offset": null,
  "observed_at_ms": 1797197045261,
  "offset": 0,
  "query": "consumer price index monthly",
  "source_url": "https://www150.statcan.gc.ca/t1/wds/rest/getAllCubesListLite",
  "tables": [
    {
      "archived": false,
      "cansim_id": "326-0022",
      "end_date": "2026-10-01",
      "frequency": "Monthly",
      "product_id": 18100006,
      "release_time": "2026-11-16T13:30:00Z",
      "start_date": "1992-01-01",
      "subject_codes": [
        "18"
      ],
      "survey_codes": [
        "2301"
      ],
      "table_id": "18-10-0006-01",
      "title_en": "Consumer Price Index, monthly, seasonally adjusted",
      "title_fr": "Indice des prix à la consommation, mensuel, désaisonnalisé",
      "url": "https://www150.statcan.gc.ca/t1/tbl1/en/tv.action?pid=1810000601"
    }
  ],
  "total_matches": 2,
  "total_tables": 8277
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_matches` | The total number of tables matching the query and filter criteria. |
| `total_tables` | The total number of active and archived tables available in the full catalog. |
| `next_offset` | The offset value to pass into the next page request, or null if no further pages exist. |
| `tables[].product_id` | The numeric identifier used to request data or dimensions in downstream table endpoints. |
| `tables[].table_id` | The formatted publication table identifier, such as '18-10-0004-01'. |
| `tables[].cansim_id` | The legacy CANSIM table identifier associated with the product, if applicable. |
| `tables[].frequency` | The publication cadence of the table, such as 'Monthly' or 'Annual'. |
| `tables[].start_date` | The earliest date of available data in the table, formatted as YYYY-MM-DD. |
| `tables[].release_time` | The timestamp of the most recent table release, formatted as an ISO 8601 UTC string. |
| `tables[].url` | The direct web URL to view the interactive table on the Statistics Canada website. |

### Notes

- All words in the `query` string must appear in either the English or French table title, or match an exact table or CANSIM identifier.
- Archived tables are omitted by default unless `include_archived` is explicitly set to true.
- Pagination is controlled using `limit` and `offset`, returning an empty list with `total_matches` set to 0 when no records match.
- Use the returned `product_id` to query table dimensions via [statcan/table-metadata](table-metadata.md) or retrieve records using [statcan/table-data](table-data.md).
- Data comes from Statistics Canada and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/statcan/search-tables.json`](../../../catalog/models/statcan/search-tables.json) · Store page: https://www.sandbase.ai/model/statcan/search-tables
