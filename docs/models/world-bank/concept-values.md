# World Bank Concept Values API: pricing, parameters and code examples

`world-bank/concept-values` · data API · World Bank · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/world-bank.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=world-bank%2Fconcept-values#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get valid dimension values, including series codes and time periods, for any World Bank database using its source database ID and concept identifier.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=world-bank%2Fconcept-values#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=world-bank%2Fconcept-values#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "world-bank/concept-values", "concept": "series", "source_id": "6"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('world-bank/concept-values', {'concept': 'series', 'source_id': '6'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("world-bank/concept-values", {
  "concept": "series",
  "source_id": "6"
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
	result, err := c.Run(ctx, "world-bank/concept-values", sandbase.Params{
		"concept": "series",
		"source_id": "6",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/world-bank/concept-values` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number; pass `next_page` from the previous output to continue.  |
| `concept` | string | yes | Concept id from `source_concepts`, case-insensitive: country, series, time, counterpart-area. Pattern: ^[A-Za-z-]{2,32}$.  |
| `per_page` | number |  | Rows per page (upstream `per_page`).  |
| `source_id` | string | yes | World Bank database (source) id as a string, exactly as the API returns it: 2 = World Development Indicators, 6 = International Debt Statistics, 15 = Global Economic Monitor, 40 = Population estimates and projections.…  |

## Details

The World Bank Concept Values API returns a paginated list of valid dimension values, such as series codes, time periods, or counterpart areas, available within a specific World Bank database. It requires a database identifier and a concept identifier discovered from the database dimensions. This enables callers to look up valid parameter codes before constructing granular data queries.

### Use cases

- List all available indicator series codes within the International Debt Statistics database.
- Retrieve valid creditor or counterpart-area codes for filtering bilateral debt records.
- Inspect the available time periods supported by a specific World Bank data source.
- Populate dropdown selectors with valid dimension values when configuring source queries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/world-bank/concept-values" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"concept": "series", "source_id": "6"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `concept` | string | Yes | Concept id from `source_concepts`, case-insensitive: country, series, time, counterpart-area. Pattern: ^[A-Za-z-]{2,32}$. |
| `page` | number | No | 1-based page number; pass `next_page` from the previous output to continue. |
| `per_page` | number | No | Rows per page (upstream `per_page`). |
| `source_id` | string | Yes | World Bank database (source) id as a string, exactly as the API returns it: 2 = World Development Indicators, 6 = International Debt Statistics, 15 = Global Economic Monitor, 40 = Population estimates and projections. Pattern: ^[0-9]{1,5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "concept": "series",
  "next_page": 2,
  "observed_at_ms": 1797263088131,
  "page": 1,
  "pages": 12,
  "per_page": 50,
  "records": [
    {
      "id": "BM.GSR.TOTL.CD",
      "name": "Imports of goods, services and primary income (current US$)"
    }
  ],
  "source_id": "6",
  "source_name": "International Debt Statistics",
  "source_url": "https://api.worldbank.org/v2/sources/6/series?format=json&per_page=50&page=1",
  "total": 578,
  "warnings": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `concept` | The dimension identifier being queried, such as 'series', 'country', 'time', or 'counterpart-area'. |
| `source_id` | The numeric identifier string of the World Bank source database. |
| `source_name` | The plain-text title of the World Bank source database. |
| `records[].id` | The unique code representing the dimension entry, used as a filter value in queries. |
| `records[].name` | The descriptive title or label corresponding to the dimension entry. |
| `page` | The current 1-based page number returned in the response. |
| `next_page` | The 1-based page number to request for the next set of records, or null if on the last page. |
| `total` | The total count of dimension values available across all pages for the concept. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the upstream response was retrieved. |

### Notes

- Identify valid `concept` values for a given `source_id` using [world-bank/source-concepts](source-concepts.md).
- Pagination is 1-based; pass the value of `next_page` to `page` and configure `per_page` to retrieve subsequent records.
- Use the returned `records[].id` values to build query parameters when fetching metrics via [world-bank/source-data](source-data.md).
- Data comes from World Bank and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/world-bank/concept-values.json`](../../../catalog/models/world-bank/concept-values.json) · Store page: https://www.sandbase.ai/model/world-bank/concept-values
