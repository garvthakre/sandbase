# IEA Datasets API: pricing, parameters and code examples

`iea/datasets` · data API · IEA · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/iea.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=iea%2Fdatasets#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Catalog of IEA datasets: every free CC BY 4.0 dataset served by api.iea.org (energy balances, electricity and heat, oil, gas, CO2 from fuel combustion, monthly electricity statistics, energy prices, monthly oil prices)…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=iea%2Fdatasets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=iea%2Fdatasets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "iea/datasets"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('iea/datasets', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("iea/datasets", {});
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
	result, err := c.Run(ctx, "iea/datasets", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/iea/datasets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Case-insensitive substring over dataset_id, title and description.  |
| `cursor` | string |  | next_cursor from the previous page; null or omitted for the first page.  |
| `license` | string |  | cc_by: retrievable CC BY 4.0 datasets; paid: commercial and non-CC account-gated products (refused by `data`); any: both.  |
| `page_size` | number |  | Page size.  |

## Details

This API returns a catalog of International Energy Agency (IEA) datasets, covering open CC BY 4.0 data series as well as commercial and account-restricted products. Requests accept optional parameters for license type, keyword search across titles and descriptions, page size, and a pagination cursor.

### Use cases

- Discovering dataset identifiers to query energy data via other IEA endpoints.
- Searching the catalog for specific energy topics such as electricity generation, oil, or CO2 emissions.
- Verifying license types to identify which datasets are freely accessible under CC BY 4.0.
- Inspecting metadata including country coverage counts, reporting frequencies, and default measurement units.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/iea/datasets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | next_cursor from the previous page; null or omitted for the first page. |
| `license` | string | No | cc_by: retrievable CC BY 4.0 datasets; paid: commercial and non-CC account-gated products (refused by `data`); any: both. |
| `page_size` | number | No | Page size. |
| `query` | string | No | Case-insensitive substring over dataset_id, title and description. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "complete": true,
  "count": 20,
  "next_cursor": null,
  "observed_at_ms": 1798476193347,
  "records": [
    {
      "access": "api",
      "api_endpoint": "https://api.iea.org/stats?series=BALANCES",
      "attribution": "IEA (2026), <dataset title>, IEA, Paris, <source_url>, Licence: CC BY 4.0",
      "cadence": "Annual; highlights refreshed once a year around the World Energy Balances release (July/August) with a preliminary latest year.",
      "coverage": {
        "countries": 165,
        "year_max": null,
        "year_min": null
      },
      "dataset_id": "world-energy-balances-highlights",
      "description": "Free highlights of the IEA World Energy Balances: indigenous production, imports, exports, total energy supply, transformation and total final consumption by...",
      "download_url": "https://www.iea.org/data-and-statistics/data-product/world-energy-balances-highlights",
      "frequency": "A",
      "indicators": [
        "TESbySource"
      ],
      "last_updated": null,
      "license": {
        "spdx": "CC-BY-4.0",
        "url": "https://www.iea.org/terms/creative-commons-cc-licenses"
      },
      "source_updated_at": null,
      "source_url": "https://www.iea.org/data-and-statistics/data-product/world-energy-balances-highlights",
      "title": "World Energy Balances Highlights",
      "unit": "TJ"
    }
  ],
  "retrieved_at": "2026-12-28T16:43:13Z",
  "schema_version": "1.0.0",
  "source_updated_at": null,
  "source_url": "https://www.iea.org/data-and-statistics/data-sets?filter=free",
  "vintage": null,
  "warnings": [
    "`last_updated` is null in the static catalog; call `dataset` for a live probe."
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].dataset_id` | Unique slug identifier for the dataset. |
| `records[].title` | Display title of the dataset or statistical series. |
| `records[].access` | Access classification for the dataset, such as api. |
| `records[].license.spdx` | SPDX license identifier for the dataset, such as CC-BY-4.0. |
| `records[].frequency` | Reporting frequency code for the series, such as A for annual. |
| `records[].unit` | Standard unit of measurement used in the dataset, such as TJ or GWh. |
| `records[].coverage.countries` | Total number of countries included in the dataset. |
| `records[].indicators` | List of indicator codes available within the dataset. |
| `next_cursor` | Cursor string for fetching the next page of results, or null on the final page. |

### Notes

- Filter records using the license parameter set to cc_by for open datasets, paid for restricted products, or any for both.
- The last_updated field is null in this catalog; use [iea/dataset](dataset.md) to check live timestamps for a specific dataset.
- To extract raw time series for datasets marked as CC BY 4.0, pass the dataset_id to [iea/data](data.md).
- Data comes from IEA and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/iea/datasets.json`](../../../catalog/models/iea/datasets.json) · Store page: https://www.sandbase.ai/model/iea/datasets
