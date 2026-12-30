# IMF Data Weo API: pricing, parameters and code examples

`data-imf/weo` · data API · IMF Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/imf-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-imf%2Fweo#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

World Economic Outlook observations for one edition (`latest` is the current unversioned WEO; a month such as 2026-10, 2026-04, 2025-10, `April 2025` or `October 2026` selects that vintage), given WEO subject codes…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-imf%2Fweo#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-imf%2Fweo#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-imf/weo", "country_codes": ["USA"], "edition": "latest", "subject_codes": ["NGDP_RPCH"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-imf/weo', {'country_codes': ['USA'], 'edition': 'latest', 'subject_codes': ['NGDP_RPCH']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-imf/weo", {
  "country_codes": [
    "USA"
  ],
  "edition": "latest",
  "subject_codes": [
    "NGDP_RPCH"
  ]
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
	result, err := c.Run(ctx, "data-imf/weo", sandbase.Params{
		"country_codes": []any{"USA"},
		"edition": "latest",
		"subject_codes": []any{"NGDP_RPCH"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-imf/weo` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cursor` | string |  | Cursor.  |
| `edition` | string | yes | Edition. `latest` or `current` is the unversioned WEO. A published month is YYYY-MM (MM 01, 04, 07 or 10), YYYY/MM, or a name such as April 2025 or October 2026. 2026-04 is WEO_2026_APR_VINTAGE, 2025-10 is…  |
| `year_to` | number |  | Year to.  |
| `page_size` | number |  | Page size.  |
| `year_from` | number |  | Year from.  |
| `country_codes` | array | yes | ISO3 codes (USA, DEU) or WEO group codes (G001 World, G110 Advanced economies, G163 Euro area, G200 Emerging market and developing economies).  |
| `subject_codes` | array | yes | Subject codes.  |

## Details

This API returns macroeconomic time series observations from the International Monetary Fund's World Economic Outlook (WEO) for a designated publication edition. Requests require an edition identifier—such as 'latest' or a vintage month like '2026-10'—along with WEO subject codes and ISO3 country or group codes. Responses provide annual data values labeled with units, publication dates, and flags indicating whether each period is an actual record or an IMF estimate.

### Use cases

- Retrieve historical and projected real GDP growth rates for specific countries.
- Compare macroeconomic projections across different WEO publication vintages to track revisions.
- Extract inflation, debt, and balance of payments indicators for regional aggregates such as the Euro area or Advanced economies.
- Distinguish between verified historical figures and projected estimates in macroeconomic modeling pipelines.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-imf/weo" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"country_codes": ["USA"], "edition": "latest", "subject_codes": ["NGDP_RPCH"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country_codes` | array<string> | Yes | ISO3 codes (USA, DEU) or WEO group codes (G001 World, G110 Advanced economies, G163 Euro area, G200 Emerging market and developing economies). |
| `cursor` | string | No | Cursor. |
| `edition` | string | Yes | Edition. `latest` or `current` is the unversioned WEO. A published month is YYYY-MM (MM 01, 04, 07 or 10), YYYY/MM, or a name such as April 2025 or October 2026. 2026-04 is WEO_2026_APR_VINTAGE, 2025-10 is WEO_2025_OCT_VINTAGE, 2025-04 is IMF.RES:WEO 6.0.0. A month the IMF has not published is not_found. Pattern: ^[A-Za-z0-9][A-Za-z0-9 .:/'_-]{0,40}$. |
| `page_size` | number | No | Page size. |
| `subject_codes` | array<string> | Yes | Subject codes. |
| `year_from` | number | No | Year from. |
| `year_to` | number | No | Year to. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Source: International Monetary Fund (IMF) Data, https://data.imf.org. IMF terms of use: https://www.imf.org/external/terms.htm",
  "complete": true,
  "dataflow_id": "IMF.RES:WEO",
  "dataflow_ref": "IMF.RES,WEO",
  "dimensions": [
    "COUNTRY"
  ],
  "edition_requested": "latest",
  "next_cursor": null,
  "observed_at_ms": 1798477743855,
  "operation": "weo",
  "publication_date": "2026-10-13T02:00:00Z",
  "record_count": 52,
  "records": [
    {
      "attributes": {
        "BASE_YEAR": {
          "code": "2017",
          "name": "2017"
        },
        "CHAIN_WEIGHTED": {
          "code": "Yes, from 1980",
          "name": "Yes, from 1980"
        },
        "COUNTRY_UPDATE_DATE": {
          "code": "9/30/2026",
          "name": "9/30/2026"
        },
        "DECIMALS_DISPLAYED": {
          "code": "3",
          "name": "Three"
        },
        "HISTORICAL_DATA_SOURCE": {
          "code": "National Statistics Office",
          "name": "National Statistics Office"
        },
        "KEYWORDS": {
          "code": "Real GDP",
          "name": "Real GDP"
        },
        "KEY_INDICATOR": {
          "code": "true",
          "name": "true"
        },
        "LATEST_ACTUAL_ANNUAL_DATA": {
          "code": "2025",
          "name": "2025"
        },
        "METHODOLOGY": {
          "code": "System of National Accounts (SNA) 2008",
          "name": "System of National Accounts (SNA) 2008"
        },
        "METHODOLOGY_NOTES": {
          "code": "Real Gross Domestic Product determined by chained Fisher quantity growth rates.",
          "name": "Real Gross Domestic Product determined by chained Fisher quantity growth rates."
        },
        "NA_STO": {
          "code": "B1GQ",
          "name": "Gross domestic product (GDP)"
        },
        "OVERLAP": {
          "code": "OL",
          "name": "Overlapping Indicator"
        },
        "PRICES": {
          "code": "Q",
          "name": "Constant prices"
        },
        "PRIMARY_DOMESTIC_CURRENCY": {
          "code": "US dollar",
          "name": "US dollar"
        },
        "SCALE": {
          "code": "0",
          "name": "Units"
        },
        "SERIES_NAME": {
          "code": "Gross domestic product (GDP), Constant prices, Percent change",
          "name": "Gross domestic product (GDP), Constant prices, Percent change"
        },
        "START_END_MONTHS_OF_REPORTING_YEAR": {
          "code": "January/December",
          "name": "January/December"
        },
        "TOPIC": {
          "code": "E10_GDP",
          "name": "Gross domestic product (GDP)"
        },
        "UNIT": {
          "code": "PT",
          "name": "Percent"
        }
      },
      "counterpart_area": null,
      "dataflow_id": "IMF.RES:WEO",
      "dataflow_ref": "IMF.RES,WEO",
      "edition": "2026-10",
      "frequency": "A",
      "id": "IMF.RES,WEO|USA.NGDP_RPCH.A|1980",
      "indicator": {
        "code": "NGDP_RPCH",
        "name": "Gross domestic product (GDP), Constant prices, Percent change"
      },
      "is_estimate": false,
      "last_updated": "2026-10-13T02:00:00Z",
      "latest_actual_period": "2025",
      "license": "© International Monetary Fund Copyright. All Rights Reserved. https://www.imf.org/external/terms.htm",
      "obs_status": null,
      "observation_attributes": {},
      "period_end": "1980-12-31T23:59:59Z",
      "period_start": "1980-01-01T00:00:00Z",
      "publication_date": "2026-10-13T02:00:00Z",
      "ref_area": {
        "code": "USA",
        "iso3": "USA",
        "name": "United States"
      },
      "scale": "Units",
      "scale_code": "0",
      "sdmx_key": "USA.NGDP_RPCH.A",
      "series_key": {
        "COUNTRY": "USA",
        "FREQUENCY": "A",
        "INDICATOR": "NGDP_RPCH"
      },
      "series_last_updated": "9/30/2026",
      "source_url": "https://api.imf.org/external/sdmx/2.1/data/IMF.RES,WEO/USA.NGDP_RPCH.A",
      "suggested_citation": "International Monetary Fund. World Economic Outlook (WEO), https://data.imf.org/en/datasets/IMF.RES:WEO. Accessed on [current date].",
      "time_period": "1980",
      "unit": {
        "code": "PT",
        "name": "Percent"
      },
      "value": "-0.256666"
    }
  ],
  "resolved_key": {
    "COUNTRY": [
      "USA"
    ],
    "FREQUENCY": [
      "A"
    ],
    "INDICATOR": [
      "NGDP_RPCH"
    ]
  },
  "retrieved_at": "2026-12-28T17:09:03Z",
  "schema_version": "1.0.0",
  "sdmx_key": "USA.NGDP_RPCH.A",
  "source_updated_at": "2026-10-13T02:00:00Z",
  "source_url": "https://api.imf.org/external/sdmx/2.1/data/IMF.RES,WEO/USA.NGDP_RPCH.A",
  "total_records": 52,
  "warnings": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `edition_requested` | The edition identifier provided in the query, such as 'latest' or a specific vintage code. |
| `record_count` | The total number of observation records returned in the response payload. |
| `records[].indicator.code` | The WEO subject code for the indicator, such as 'NGDP_RPCH' for real GDP growth. |
| `records[].ref_area.code` | The ISO3 country code (e.g., 'USA') or WEO group code representing the reporting entity. |
| `records[].time_period` | The reporting year for the observation as a four-digit string. |
| `records[].value` | The observed or estimated numeric value for the period, expressed as a string. |
| `records[].unit.name` | The measurement unit of the indicator, such as 'Percent' or 'Units'. |
| `records[].is_estimate` | Boolean flag indicating whether the value is an IMF projection (true) or historical data (false). |
| `records[].latest_actual_period` | The last annual period containing reported historical data before IMF estimation begins. |

### Notes

- The 'edition' parameter accepts 'latest', 'current', ISO year-month formats (such as '2026-10'), or text descriptors like 'April 2025'.
- Economy filters in 'country_codes' support individual ISO3 codes as well as IMF group codes like 'G001' (World), 'G110' (Advanced economies), and 'G163' (Euro area).
- Pagination is handled via 'cursor' and 'page_size' parameters; when more records remain, a pagination token is returned in 'next_cursor'.
- To access broader IMF dataflows outside of the WEO series, use [data-imf/data](data.md) or browse data structures with [data-imf/dataflows](dataflows.md).
- Data comes from IMF Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-imf/weo.json`](../../../catalog/models/data-imf/weo.json) · Store page: https://www.sandbase.ai/model/data-imf/weo
