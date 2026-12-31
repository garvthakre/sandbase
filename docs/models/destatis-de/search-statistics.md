# Destatis GENESIS-Online Statistics Search API: pricing, parameters and code examples

`destatis-de/search-statistics` · data API · Destatis GENESIS-Online · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/destatis-genesis-online.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=destatis-de%2Fsearch-statistics#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here with a topic (Verbraucherpreisindex, consumer price, Miete, Bevölkerung) to find statistic codes and table codes; then call statistic (tables of one statistic) or table_data (cells of one table).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=destatis-de%2Fsearch-statistics#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=destatis-de%2Fsearch-statistics#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "destatis-de/search-statistics", "query": "Verbraucherpreisindex"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('destatis-de/search-statistics', {'query': 'Verbraucherpreisindex'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("destatis-de/search-statistics", {
  "query": "Verbraucherpreisindex"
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
	result, err := c.Run(ctx, "destatis-de/search-statistics", sandbase.Params{
		"query": "Verbraucherpreisindex",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/destatis-de/search-statistics` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Search term(s). GENESIS matches whole words in the language given; German terms find more.  |
| `language` | string |  | Language of the search index to query (labels are always returned in both).  |
| `operator` | string |  | How several words combine.  |
| `region_variable` | string |  | Keep only statistics offering this regional breakdown variable, e.g. DLAND (16 Länder), KREISE (districts), DINSG (Germany). Pattern: ^[A-Za-z0-9_]{1,10}$.  |

## Details

This endpoint performs a full-text search across the Destatis GENESIS-Online catalog using a search query and optional regional or linguistic filters. It returns matched statistic codes, table codes, and variable codes, along with fully resolved metadata including subject categories and regional breakdowns for each matched statistic. Use this endpoint to identify relevant statistic and table identifiers before querying specific data tables.

### Use cases

- Locate the official statistic codes and table identifiers associated with consumer price indices or inflation.
- Filter economic statistics to only those that offer breakdown data by German federal state (Länder).
- Discover variable and classification codes associated with housing and rental price statistics.
- Retrieve the direct Destatis catalog URLs and bilingual titles for demographic and population datasets.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/destatis-de/search-statistics" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Verbraucherpreisindex"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `language` | string | No | Language of the search index to query (labels are always returned in both). |
| `operator` | string | No | How several words combine. |
| `query` | string | Yes | Search term(s). GENESIS matches whole words in the language given; German terms find more. |
| `region_variable` | string | No | Keep only statistics offering this regional breakdown variable, e.g. DLAND (16 Länder), KREISE (districts), DINSG (Germany). Pattern: ^[A-Za-z0-9_]{1,10}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 2,
  "language": "de",
  "observed_at_ms": 1798474806259,
  "operator": "AND",
  "query": "Verbraucherpreisindex",
  "statistics": [
    {
      "categories": [
        {
          "code": "6",
          "name": {
            "de": "Preise, Verdienste, Einkommen und Verbrauch",
            "en": "Prices, earnings, income, consumption expenditure"
          }
        }
      ],
      "code": "61111",
      "name": {
        "de": "Verbraucherpreisindex für Deutschland",
        "en": "Consumer price index for Germany"
      },
      "region_variables": [
        {
          "code": "DLAND",
          "name": {
            "de": "Bundesländer",
            "en": "Länder"
          }
        }
      ],
      "url": "https://genesis.destatis.de/datenbank/online/statistic/61111/details",
      "variables": [
        {
          "code": "PREIS1",
          "name": {
            "de": "Verbraucherpreisindex",
            "en": "Consumer price index"
          }
        }
      ]
    }
  ],
  "table_codes": [
    "61111-0020"
  ],
  "terms": [
    "verbraucherpreisindex"
  ],
  "unresolved_statistic_codes": [],
  "url": "https://genesis.destatis.de/datenbank/online/search?searchTerm=Verbraucherpreisindex&language=de",
  "variable_codes": [
    "PREIS3"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of statistics returned in the search results. |
| `statistics[].code` | The unique numerical identifier for the statistic (e.g., '61111'). |
| `statistics[].name.de` | The official German title of the statistic. |
| `statistics[].name.en` | The official English title of the statistic. |
| `statistics[].categories[].code` | The classification code for the subject area hierarchy. |
| `statistics[].region_variables[].code` | The identifier for the available regional breakdown, such as DLAND for federal states or DINSG for national level. |
| `statistics[].variables[].code` | The code representing a measurement or classification variable within the statistic (e.g., PREIS1). |
| `table_codes[]` | A list of unique table identifier strings that match the search query across the database. |
| `variable_codes[]` | A list of all individual variable code strings matching the search query. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the search result was generated. |

### Notes

- The search index matches whole words in the specified language, and querying in German typically yields more results than English.
- Use the returned table codes with [destatis-de/table-data](table-data.md) to fetch actual cell values, or inspect a specific statistic code using [destatis-de/statistic](statistic.md).
- Setting `region_variable` restricts results to statistics that include specific regional aggregation levels, such as `DLAND` (16 Länder) or `KREISE` (districts).
- Data comes from Destatis GENESIS-Online and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/destatis-de/search-statistics.json`](../../../catalog/models/destatis-de/search-statistics.json) · Store page: https://www.sandbase.ai/model/destatis-de/search-statistics
