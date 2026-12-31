# Destatis GENESIS-Online Statistics Catalog API: pricing, parameters and code examples

`destatis-de/list-statistics` · data API · Destatis GENESIS-Online · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/destatis-genesis-online.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=destatis-de%2Flist-statistics#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discover what Destatis posts without a search term: category 61 = prices, 611 = consumer prices, 12 = population, 4 = economic sectors.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=destatis-de%2Flist-statistics#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=destatis-de%2Flist-statistics#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "destatis-de/list-statistics"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('destatis-de/list-statistics', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("destatis-de/list-statistics", {});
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
	result, err := c.Run(ctx, "destatis-de/list-statistics", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/destatis-de/list-statistics` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum statistics to return.  |
| `offset` | number |  | Skip this many matching statistics (catalogue order, ascending code).  |
| `category` | string |  | Subject category code at any depth (1 = territory/population, 6 = prices/earnings, 61 = prices, 611 = consumer prices). A statistic matches when one of its category codes equals it. Pattern: ^[0-9]{1,3}$.  |
| `region_variable` | string |  | Keep only statistics offering this regional breakdown variable, e.g. DLAND (16 Länder), KREISE (districts), DINSG (Germany). Pattern: ^[A-Za-z0-9_]{1,10}$.  |

## Details

This API retrieves entries from the Destatis GENESIS-Online statistical catalogue, returning metadata such as statistic codes, bilingual names, parent categories, variables, and available regional breakdowns. Requests accept optional filters for subject category codes and specific regional granularity variables, with pagination managed through limit and offset parameters.

### Use cases

- Browse all available federal statistics organized by top-level or sub-level subject categories without supplying search keywords.
- Filter for statistics that provide district-level data by specifying the regional breakdown variable KREISE.
- Identify the variable codes associated with a specific statistical domain prior to querying table data.
- Build an automated directory of national datasets covering broad economic sectors or population demographics.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/destatis-de/list-statistics" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Subject category code at any depth (1 = territory/population, 6 = prices/earnings, 61 = prices, 611 = consumer prices). A statistic matches when one of its category codes equals it. Pattern: ^[0-9]{1,3}$. |
| `limit` | number | No | Maximum statistics to return. |
| `offset` | number | No | Skip this many matching statistics (catalogue order, ascending code). |
| `region_variable` | string | No | Keep only statistics offering this regional breakdown variable, e.g. DLAND (16 Länder), KREISE (districts), DINSG (Germany). Pattern: ^[A-Za-z0-9_]{1,10}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": null,
  "count": 50,
  "next_offset": 50,
  "observed_at_ms": 1798474805449,
  "offset": 0,
  "region_variable": null,
  "statistics": [
    {
      "categories": [
        {
          "code": "1",
          "name": {
            "de": "Gebiet, Bevölkerung, Arbeitsmarkt, Wahlen",
            "en": "Territory, population, labour market, elections"
          }
        }
      ],
      "code": "11111",
      "name": {
        "de": "Feststellung des Gebietsstands",
        "en": "Recording of territorial status"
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
      "url": "https://genesis.destatis.de/datenbank/online/statistic/11111/details",
      "variables": [
        {
          "code": "FLC006",
          "name": {
            "de": "Gebietsfläche",
            "en": "Size of territory"
          }
        }
      ]
    }
  ],
  "total": 333
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of statistic records returned in the current response page. |
| `next_offset` | The offset integer to supply in the subsequent request to retrieve the next page of results, or null if no further results exist. |
| `total` | The total number of statistics matching the applied filters across the entire catalogue. |
| `statistics[].code` | The unique numeric identifier for the statistic, such as '11111' or '12211'. |
| `statistics[].name.en` | The English title and description of the statistic. |
| `statistics[].categories[].code` | The numeric identifier for a subject classification category at a specific hierarchical depth. |
| `statistics[].region_variables[].code` | The code representing an available regional level breakdown, such as 'DLAND' for federal states or 'KREISE' for administrative districts. |
| `statistics[].variables[].code` | The technical code for a measured variable or dimension included within the statistic, such as 'FLC006' or 'STAG'. |
| `statistics[].url` | Direct link to the detail webpage for this statistic on the GENESIS-Online portal. |

### Notes

- Category codes accept between 1 and 3 digits representing hierarchical depth, such as '1' for territory/population, '61' for prices, or '611' for consumer prices.
- Results are sorted in ascending order by statistic code and paginated using 'offset' and 'limit'.
- To inspect detailed tables and structures for a returned statistic code, use [destatis-de/statistic](statistic.md), or search titles and descriptions directly using [destatis-de/search-statistics](search-statistics.md).
- Data comes from Destatis GENESIS-Online and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/destatis-de/list-statistics.json`](../../../catalog/models/destatis-de/list-statistics.json) · Store page: https://www.sandbase.ai/model/destatis-de/list-statistics
