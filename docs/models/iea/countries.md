# IEA Countries API: pricing, parameters and code examples

`iea/countries` · data API · IEA · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/iea.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=iea%2Fcountries#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

IEA country name to ISO3 crosswalk (from api.iea.org/countries) with aggregates flagged: World, OECD Total/Europe/Americas/Asia Oceania, IEA Total, EU27, Africa, Asia, China including Hong Kong, Eurasia.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=iea%2Fcountries#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=iea%2Fcountries#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "iea/countries"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('iea/countries', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("iea/countries", {});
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
	result, err := c.Run(ctx, "iea/countries", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/iea/countries` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Case-insensitive substring over aliases (names, ISO codes, stats codes).  |
| `cursor` | string |  | Cursor.  |
| `page_size` | number |  | Page size.  |
| `dataset_id` | string |  | Restrict to countries covered by this dataset (MES and prices have narrower coverage). Pattern: ^[a-z0-9-]+$.  |
| `include_aggregates` | boolean |  | Include aggregates.  |

## Details

This API returns standard reference mappings between IEA country and region names, ISO codes, and internal dataset identifiers. It supports optional filters such as dataset restriction, aggregate inclusion, name search queries, and cursor-based pagination.

### Use cases

- Map IEA country names and regional aggregates to standard ISO2 and ISO3 country codes.
- Find valid country aliases and stats codes required for queries to [iea/data](data.md).
- Identify membership status for groups like OECD and IEA across national entries.
- Filter geographical entities to only those covered by specific data collections like Monthly Electricity Statistics or prices.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/iea/countries" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | Cursor. |
| `dataset_id` | string | No | Restrict to countries covered by this dataset (MES and prices have narrower coverage). Pattern: ^[a-z0-9-]+$. |
| `include_aggregates` | boolean | No | Include aggregates. |
| `page_size` | number | No | Page size. |
| `query` | string | No | Case-insensitive substring over aliases (names, ISO codes, stats codes). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "complete": true,
  "count": 20,
  "next_cursor": "o20.d47a084d0c854e0f",
  "observed_at_ms": 1798476193358,
  "records": [
    {
      "aliases": [
        "AL"
      ],
      "full_name": "Albania",
      "iea_name": "Albania",
      "is_aggregate": false,
      "is_iea_member": false,
      "is_oecd": false,
      "iso2": "AL",
      "iso3": "ALB",
      "mes_name": null,
      "prices_code": "ALBANIA",
      "regions": [
        "WEOEUR"
      ],
      "source_url": "https://api.iea.org/countries",
      "stats_code": "ALBANIA"
    }
  ],
  "retrieved_at": "2026-12-28T16:43:13Z",
  "schema_version": "1.0.0",
  "source_updated_at": null,
  "source_url": "https://api.iea.org/countries",
  "vintage": null,
  "warnings": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].iea_name` | Official country or regional aggregate name used by the International Energy Agency. |
| `records[].iso3` | Standard three-letter ISO 3166-1 alpha-3 country code, or null for certain regional aggregates. |
| `records[].iso2` | Standard two-letter ISO 3166-1 alpha-2 country code. |
| `records[].aliases[]` | Array of accepted string identifiers, acronyms, and names that map to this country record. |
| `records[].is_aggregate` | Boolean flag indicating whether the entry represents a multi-country group or region rather than an individual nation. |
| `records[].is_iea_member` | Boolean flag indicating whether the entity is a formal member country of the IEA. |
| `records[].stats_code` | Internal IEA statistics code used when querying data series. |
| `records[].regions[]` | List of geographical or political regional codes that contain this country. |
| `next_cursor` | Opaque pagination token to supply in the cursor parameter for fetching the next page of results. |
| `count` | Total number of country records returned in the current response page. |

### Notes

- Pagination is handled using the cursor parameter alongside page_size, reading the next_cursor token from the response.
- The dataset_id parameter restricts records to entities covered by that specific dataset (e.g., matching IDs from [iea/datasets](datasets.md)).
- By default, regional aggregates such as World or EU27 are excluded unless include_aggregates is set to true.
- The query parameter executes a case-insensitive substring search across all values in the aliases array.
- Data comes from IEA and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/iea/countries.json`](../../../catalog/models/iea/countries.json) · Store page: https://www.sandbase.ai/model/iea/countries
