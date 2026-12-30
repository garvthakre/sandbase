# Destatis GENESIS-Online Table Data API: pricing, parameters and code examples

`destatis-de/table-data` · data API · Destatis GENESIS-Online · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/destatis-genesis-online.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=destatis-de%2Ftable-data#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pull statistical data cells, variable definitions, and quality status symbols by table code with optional dimension filters and pagination offsets.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=destatis-de%2Ftable-data#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=destatis-de%2Ftable-data#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "destatis-de/table-data", "table_code": "61111-0011"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('destatis-de/table-data', {'table_code': '61111-0011'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("destatis-de/table-data", {
  "table_code": "61111-0011"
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
	result, err := c.Run(ctx, "destatis-de/table-data", sandbase.Params{
		"table_code": "61111-0011",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/destatis-de/table-data` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum cells to return.  |
| `offset` | number |  | Skip this many matching cells (row-major cube order: last variable in `dimension_order` varies fastest).  |
| `filters` | object |  | Value codes to keep, per variable code of the table (including `content`), e.g. {"DLAND": ["09", "11"], "JAHR": ["2025", "2026"]}. Unknown variables or value codes are invalid_input.  |
| `table_code` | string | yes | GENESIS table code {statistic}-{nnnn}, e.g. 61111-0011. Pattern: ^[0-9]{5}-[0-9]{4}$.  |
| `omit_missing` | boolean |  | Drop cells whose value is replaced by a sign (not yet available, none, unknown, ...).  |

## Details

Returns data cells and metadata for a specific GENESIS-Online table. Each response includes the requested statistical values, dimensional breakdowns, variable definitions, and quality-status symbols. It requires a valid table code and accepts optional dimension filters and pagination offsets.

### Use cases

- Fetching monthly regional consumer price index figures by German state and year.
- Reading national inflation metrics alongside monthly and annual rate changes.
- Mapping raw numeric data cells to their corresponding variable names and dimension labels.
- Inspecting statistical quality status codes to determine whether values are estimated, final, or suppressed.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/destatis-de/table-data" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"table_code": "61111-0011"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `filters` | object | No | Value codes to keep, per variable code of the table (including `content`), e.g. {"DLAND": ["09", "11"], "JAHR": ["2025", "2026"]}. Unknown variables or value codes are invalid_input. |
| `limit` | number | No | Maximum cells to return. |
| `offset` | number | No | Skip this many matching cells (row-major cube order: last variable in `dimension_order` varies fastest). |
| `omit_missing` | boolean | No | Drop cells whose value is replaced by a sign (not yet available, none, unknown, ...). |
| `table_code` | string | Yes | GENESIS table code {statistic}-{nnnn}, e.g. 61111-0011. Pattern: ^[0-9]{5}-[0-9]{4}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "cells": [
    {
      "content": "PREIS1$QMU",
      "dims": {
        "DLAND": "08",
        "JAHR": "1995",
        "MONAT": "MONAT01"
      },
      "statistic": "61111",
      "status": "e",
      "value": 69.9
    }
  ],
  "contents": [
    {
      "code": "PREIS1",
      "functions": [
        {
          "code": "QMU",
          "label": {
            "de": "2020=100",
            "en": "2020=100"
          }
        }
      ],
      "label": {
        "de": "Verbraucherpreisindex",
        "en": "Consumer price index"
      }
    }
  ],
  "count": 500,
  "dimension_order": [
    "statistic"
  ],
  "filters": {},
  "next_offset": 500,
  "observed_at_ms": 1798474806980,
  "offset": 0,
  "quality_signs": [
    {
      "description": {
        "de": "nichts vorhanden, genau Null oder ggf. zur Sicherstellung der statistischen Geheimhaltung auf Null geändert",
        "en": "no figures, numerical value exactly zero or, if necessary, changed to zero to ensure statistical confidentiality"
      },
      "replaces_value": true,
      "sign": "-"
    }
  ],
  "statistics": [
    {
      "code": "61111",
      "name": {
        "de": "Verbraucherpreisindex für Deutschland",
        "en": "Consumer price index for Germany"
      }
    }
  ],
  "table": {
    "code": "61111-0011",
    "copyright": {
      "de": "© Statistisches Bundesamt (Destatis), 2026",
      "en": "© Federal Statistical Office, Wiesbaden 2026"
    },
    "label": {
      "de": "Verbraucherpreisindex: Bundesländer, Monate",
      "en": "Consumer price index: Länder, months"
    },
    "last_change": "2026-12-10T07:00:35.378Z",
    "note": {
      "de": "Dezember 2024: \nAufgrund des Umstiegs auf den Erhebungskatalog 2025 mit\nerheblichen klassifikationsbedingten Strukturveränderungen\nsind die Werte für Dezembe...",
      "en": "December 2024: \nDue to the changeover to the 2025 survey catalog with \nsignificant classification-related structural changes, \nthe results for December 2024 ..."
    },
    "url": "https://genesis.destatis.de/datenbank/online/statistic/61111/table/61111-0011"
  },
  "total_cells": 6144,
  "variables": [
    {
      "code": "MONAT",
      "label": {
        "de": "Monate",
        "en": "Months"
      },
      "type": "TIME_CLASSIFYING",
      "values": [
        {
          "code": "MONAT01",
          "label": {
            "de": "Januar",
            "en": "January"
          }
        }
      ]
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `cells[].value` | The numeric value recorded for the specific data cell, which may be null or omitted depending on status. |
| `cells[].status` | Quality sign flag associated with the cell, defined in the quality_signs array. |
| `cells[].dims` | Map of dimension variable codes to their active value codes for this data point. |
| `cells[].content` | Identifier combining the measure code and its active calculation function (for example, PREIS1$QMU). |
| `table.last_change` | ISO 8601 timestamp representing the last modification time of the table. |
| `variables[].values[].code` | Categorical code representing a specific value within a dimension variable, such as a region or month. |
| `quality_signs[].replaces_value` | Boolean indicating whether the statistical status symbol replaces the numeric cell value entirely. |
| `total_cells` | Total number of cells contained in the entire table cube before pagination. |

### Notes

- Table codes must match the format `^[0-9]{5}-[0-9]{4}$` (for example, `61111-0011`).
- Pagination is controlled using `limit` and `offset`, where `next_offset` indicates the starting index for the subsequent page.
- Filter keys correspond to variable codes (such as `DLAND` or `JAHR`), and passing an unrecognized variable or code returns an `invalid_input` error.
- To look up tables for an overall statistical domain first, consult [destatis-de/statistic](statistic.md) or discover topics using [destatis-de/search-statistics](search-statistics.md).
- Data comes from Destatis GENESIS-Online and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/destatis-de/table-data.json`](../../../catalog/models/destatis-de/table-data.json) · Store page: https://www.sandbase.ai/model/destatis-de/table-data
