# IEA Data API: pricing, parameters and code examples

`iea/data` · data API · IEA · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/iea.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=iea%2Fdata#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Observations from one free IEA dataset for the given countries (ISO3 or IEA names, required, up to 50), optionally filtered by products, flows (balance flows or price sectors), indicators (data-browser indicators such…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=iea%2Fdata#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=iea%2Fdata#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "iea/data", "countries": ["FRA"], "dataset_id": "world-energy-balances-highlights"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('iea/data', {'countries': ['FRA'], 'dataset_id': 'world-energy-balances-highlights'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("iea/data", {
  "countries": [
    "FRA"
  ],
  "dataset_id": "world-energy-balances-highlights"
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
	result, err := c.Run(ctx, "iea/data", sandbase.Params{
		"countries": []any{"FRA"},
		"dataset_id": "world-energy-balances-highlights",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/iea/data` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `flows` | array |  | Stats flow codes (TES, TFC, INDPROD, IMPORTS, EXPORTS, TOTIND, TOTTRANS, RESIDENT, ...; CO2: CO2FUEL, ELECHEAT, TOTTRANS, TOTIND, RESIDENT, ...) or price sectors (RESID, IND, TRANS, COMM, ELGEN). Not for MES.  |
| `cursor` | string |  | next_cursor from the previous page of the same query; maximum offset 200000.  |
| `year_to` | number |  | Year to.  |
| `products` | array |  | Stats product codes (TOTAL, COAL, NATGAS, ELECTR, MTOTOIL, COMRENEW, GEOTHERM, HEAT, TOTPRODS; CO2: COAL, OIL, GAS, OTHER, TOTAL), MES product names (Wind, Solar, Nuclear, Hydro, Coal, Natural gas, Net electricity…  |
| `countries` | array | yes | Required in practice: ISO3 codes (FRA), ISO2, IEA names (France, People's Republic of China), stats codes (FRANCE, WORLD, OECDTOT, CHINAREG) or aggregate short names (EU27, OECD, IEA, World).  |
| `frequency` | string |  | Must match the dataset (annual highlights: A; monthly electricity statistics and monthly oil prices: M).  |
| `page_size` | number |  | Page size.  |
| `year_from` | number |  | Year from.  |
| `dataset_id` | string | yes | Pattern: ^[a-z0-9-]+$.  |
| `indicators` | array |  | Data-browser indicators per dataset (see `dataset`.indicators): TESbySource, TFCbySource, TFCbySector, ElecGenByFuel, ElecConsBySector, CO2BySector, CO2Intensity; prices: PRICE, PRICE CONVERTED, HEATHOUSE, COOKING,…  |

## Details

This endpoint returns statistical energy observations from free International Energy Agency (IEA) datasets. Requests require a valid dataset identifier and at least one country or territory, with optional filters for energy flows, products, indicators, and year ranges. Results include formatted measurement values, units of measure, and standardized country identifiers.

### Use cases

- Retrieving historical energy balance trends for specific fuels across selected countries.
- Comparing national energy production and consumption flows between reporting years.
- Tracking CO2 emissions or electricity generation metrics over time using indicator filters.
- Extracting country-level energy supply statistics for macroeconomic modeling and reporting.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/iea/data" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"countries": ["FRA"], "dataset_id": "world-energy-balances-highlights"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `countries` | array<string> | Yes | Required in practice: ISO3 codes (FRA), ISO2, IEA names (France, People's Republic of China), stats codes (FRANCE, WORLD, OECDTOT, CHINAREG) or aggregate short names (EU27, OECD, IEA, World). |
| `cursor` | string | No | next_cursor from the previous page of the same query; maximum offset 200000. |
| `dataset_id` | string | Yes | Pattern: ^[a-z0-9-]+$. |
| `flows` | array<string> | No | Stats flow codes (TES, TFC, INDPROD, IMPORTS, EXPORTS, TOTIND, TOTTRANS, RESIDENT, ...; CO2: CO2FUEL, ELECHEAT, TOTTRANS, TOTIND, RESIDENT, ...) or price sectors (RESID, IND, TRANS, COMM, ELGEN). Not for MES. |
| `frequency` | string | No | Must match the dataset (annual highlights: A; monthly electricity statistics and monthly oil prices: M). |
| `indicators` | array<string> | No | Data-browser indicators per dataset (see `dataset`.indicators): TESbySource, TFCbySource, TFCbySector, ElecGenByFuel, ElecConsBySector, CO2BySector, CO2Intensity; prices: PRICE, PRICE CONVERTED, HEATHOUSE, COOKING, SHOWER, CARS, PRICEMONTHLY. Cannot be combined with products/flows for stats datasets. |
| `page_size` | number | No | Page size. |
| `products` | array<string> | No | Stats product codes (TOTAL, COAL, NATGAS, ELECTR, MTOTOIL, COMRENEW, GEOTHERM, HEAT, TOTPRODS; CO2: COAL, OIL, GAS, OTHER, TOTAL), MES product names (Wind, Solar, Nuclear, Hydro, Coal, Natural gas, Net electricity production, ...) or price product codes (ELECTR, NATGAS, GASOLINE, DIESEL, LPG, KEROSENE, RESFUEL, COAL). |
| `year_from` | number | No | Year from. |
| `year_to` | number | No | Year to. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "complete": true,
  "count": 20,
  "dataset_id": "world-energy-balances-highlights",
  "next_cursor": "o20.43a0969d80a3e470",
  "observed_at_ms": 1798478756389,
  "query": {
    "countries": [
      "FRANCE"
    ],
    "dataset_id": "world-energy-balances-highlights",
    "flows": null,
    "frequency": "A",
    "indicators": null,
    "page_size": 20,
    "products": null,
    "year_from": null,
    "year_to": null
  },
  "records": [
    {
      "country": {
        "iea_name": "France",
        "is_aggregate": false,
        "iso3": "FRA",
        "stats_code": "FRANCE"
      },
      "dataset_id": "world-energy-balances-highlights",
      "flag": null,
      "flow": "INDPROD",
      "flow_label": "Indigenous production",
      "frequency": "A",
      "indicator": null,
      "indicator_label": null,
      "observed_at_ms": 1798478756297,
      "period": "1990",
      "product": "COAL",
      "product_label": "Coal and coal products",
      "record_id": "world-energy-balances-highlights|FRANCE|INDPROD|COAL||1990",
      "scale": null,
      "source_codes": {
        "country": "FRA",
        "flow": "INDPROD",
        "flowLabel": "Indigenous production",
        "flowOrder": 1,
        "product": "COAL",
        "productLabel": "Coal and coal products",
        "productOrder": 1,
        "short": "FRANCE",
        "units": "TJ",
        "value": 346078,
        "year": "1990"
      },
      "source_updated_at": null,
      "source_url": "https://www.iea.org/data-and-statistics/data-product/world-energy-balances-highlights",
      "unit": "TJ",
      "unit_source": "api.iea.org row field `units`",
      "value": "346078",
      "vintage": null
    }
  ],
  "retrieved_at": "2026-12-28T17:25:56Z",
  "schema_version": "1.0.0",
  "source_updated_at": null,
  "source_url": [
    "https://api.iea.org/stats?series=BALANCES&countries=FRANCE"
  ],
  "total_records": 6468,
  "vintage": null,
  "warnings": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of observation records returned in the current page. |
| `next_cursor` | Opaque pagination token to provide in subsequent requests to retrieve the next set of results. |
| `total_records` | The total number of records matching the query criteria across all pages. |
| `records[].country.iso3` | Three-letter ISO 3166-1 alpha-3 country code corresponding to the observation. |
| `records[].flow` | Standard IEA balance flow or sector code, such as INDPROD for indigenous production. |
| `records[].product` | Standard IEA energy product code indicating the fuel type, such as COAL or NATGAS. |
| `records[].period` | Reporting time period for the observation, formatted as a year string for annual datasets. |
| `records[].value` | Observed metric value formatted as a decimal string, or null if no data is available. |
| `records[].unit` | Unit of measurement associated with the observation value, such as TJ (terajoules). |

### Notes

- The countries parameter accepts up to 50 ISO3 codes, ISO2 codes, or IEA country names; reference values can be discovered using [iea/countries](countries.md).
- Pagination uses cursor-based navigation with next_cursor up to an offset limit of 200,000 records.
- Indicators cannot be combined with flow and product filters in statistical datasets; available indicators and structure can be checked via [iea/dataset](dataset.md).
- Only free, Creative Commons datasets are accessible; non-free dataset IDs return a license_restricted error.
- Data comes from IEA and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/iea/data.json`](../../../catalog/models/iea/data.json) · Store page: https://www.sandbase.ai/model/iea/data
