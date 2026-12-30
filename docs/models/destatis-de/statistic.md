# Destatis GENESIS-Online Statistic API: pricing, parameters and code examples

`destatis-de/statistic` · data API · Destatis GENESIS-Online · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/destatis-genesis-online.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=destatis-de%2Fstatistic#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get metadata, bilingual names, table counts, and associated data tables by EVAS statistic code, with optional methodological descriptions.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=destatis-de%2Fstatistic#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=destatis-de%2Fstatistic#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "destatis-de/statistic", "statistic_code": "22311"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('destatis-de/statistic', {'statistic_code': '22311'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("destatis-de/statistic", {
  "statistic_code": "22311"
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
	result, err := c.Run(ctx, "destatis-de/statistic", sandbase.Params{
		"statistic_code": "22311",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/destatis-de/statistic` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `statistic_code` | string | yes | 5-digit EVAS statistic code, e.g. 61111 (consumer price index). Pattern: ^[0-9]{5}$.  |
| `include_description` | boolean |  | Include the statistic's long description (quality report) in German and English.  |

## Details

This API retrieves metadata for a single Destatis GENESIS-Online statistic, including its bilingual name, table count, and all associated data tables. It requires a 5-digit EVAS statistic code and accepts an optional flag to include full methodological descriptions.

### Use cases

- Find specific table codes under a known statistic code to prepare data download queries.
- Check the available dimension variables and regional breakdowns before requesting table contents.
- Retrieve the official German and English titles for a statistic and its child tables.
- Inspect the methodology and quality report for an EVAS statistic by requesting its long description.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/destatis-de/statistic" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"statistic_code": "22311"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_description` | boolean | No | Include the statistic's long description (quality report) in German and English. |
| `statistic_code` | string | Yes | 5-digit EVAS statistic code, e.g. 61111 (consumer price index). Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "code": "22311",
  "name": {
    "de": "Wohngeld zum 31.12.",
    "en": "Housing allowance on 31 December"
  },
  "observed_at_ms": 1798474803865,
  "table_count": 10,
  "tables": [
    {
      "code": "22311-0001",
      "name": {
        "de": "Haushalte mit Wohngeld, Anteil an den Privathaushalten:\nDeutschland, Stichtag, Wohngeldart",
        "en": "Households receiving housing allowance, share in households:\nGermany, reference date, type of housing allowance"
      },
      "region_variables": [
        {
          "code": "DINSG",
          "name": {
            "de": "Deutschland insgesamt",
            "en": "Germany"
          }
        }
      ],
      "url": "https://genesis.destatis.de/datenbank/online/statistic/22311/table/22311-0001",
      "variables": [
        {
          "code": "WHGAT3",
          "name": {
            "de": "Wohngeldart",
            "en": "Type of housing allowance"
          }
        }
      ]
    }
  ],
  "url": "https://genesis.destatis.de/datenbank/online/statistic/22311/details"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `code` | The 5-digit EVAS statistic code matching the requested query. |
| `name.de` | The German title of the statistic. |
| `name.en` | The English title of the statistic. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the metadata was captured. |
| `table_count` | The total number of tables published under this statistic. |
| `tables[].code` | The identifier of the individual data table, formatted as the statistic code followed by a 4-digit suffix. |
| `tables[].region_variables[].code` | Code identifying the geographic coverage or regional breakdown level used in the table, such as DINSG for Germany overall. |
| `tables[].variables[].code` | Variable code representing a metric or classification dimension present in the table. |
| `url` | Direct URL to the statistic's details page on the GENESIS-Online portal. |

### Notes

- The `statistic_code` parameter must match the 5-digit regex pattern `^[0-9]{5}$`; you can discover valid codes using [destatis-de/search-statistics](search-statistics.md) or [destatis-de/list-statistics](list-statistics.md).
- Once you identify a table code from `tables[].code`, pass it to [destatis-de/table-data](table-data.md) to fetch the actual values.
- Setting `include_description` to `true` significantly increases the response payload size to return full German and English quality reports.
- Data comes from Destatis GENESIS-Online and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/destatis-de/statistic.json`](../../../catalog/models/destatis-de/statistic.json) · Store page: https://www.sandbase.ai/model/destatis-de/statistic
