# Banque de France Series Search API: pricing, parameters and code examples

`banque-france-fr/search-series` · data API · Banque de France · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/banque-de-france.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=banque-france-fr%2Fsearch-series#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering Webstat series IDs, SDMX series keys, latest observation values, and metadata across French and Eurosystem economic indicators.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=banque-france-fr%2Fsearch-series#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=banque-france-fr%2Fsearch-series#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "banque-france-fr/search-series"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('banque-france-fr/search-series', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("banque-france-fr/search-series", {});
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
	result, err := c.Run(ctx, "banque-france-fr/search-series", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/banque-france-fr/search-series` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum series to return (default 20).  |
| `query` | string |  | Optional full-text search query across series titles, descriptions, and themes (e.g. inflation, government bond, USD).  |
| `offset` | number |  | Pagination offset (default 0).  |
| `ref_area` | string |  | Optional reference area code (e.g. FR for France, U2 for Euro area, DE for Germany).  |
| `frequency` | string |  | Optional observation frequency: D (daily), W (weekly), M (monthly), Q (quarterly), H (semi-annual), A (annual).  |
| `dataset_group` | string |  | Optional Webstat dataset family code (e.g. FM, ICP, HICP, EXR, BSI, MIR, BPM6, CFT, DIREN).  |

## Details

This API searches the Banque de France Webstat statistical catalog containing tens of thousands of macroeconomic, monetary, banking, and financial indicators. It accepts optional full-text queries and filters for dataset family, observation frequency, and reference area code. Each result returns metadata, SDMX series keys, observation coverage dates, and recent observation values.

### Use cases

- Discover SDMX series keys for specific economic indicators such as inflation or exchange rates.
- Filter available French and European datasets by observation frequency such as monthly or quarterly.
- Retrieve the latest recorded observation values and publication statuses for regional economic surveys.
- Locate specific dataset groups such as financial national accounts or consumer price indexes before pulling full historical time series.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/banque-france-fr/search-series" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dataset_group` | string | No | Optional Webstat dataset family code (e.g. FM, ICP, HICP, EXR, BSI, MIR, BPM6, CFT, DIREN). |
| `frequency` | string | No | Optional observation frequency: D (daily), W (weekly), M (monthly), Q (quarterly), H (semi-annual), A (annual). |
| `limit` | number | No | Maximum series to return (default 20). |
| `offset` | number | No | Pagination offset (default 0). |
| `query` | string | No | Optional full-text search query across series titles, descriptions, and themes (e.g. inflation, government bond, USD). |
| `ref_area` | string | No | Optional reference area code (e.g. FR for France, U2 for Euro area, DE for Germany). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "dataset_group": "ICP",
      "dataset_id": "icp-a-gr-n-095200-4-inw",
      "dataset_title_en": "Indexes of Consumer Price",
      "dataset_title_fr": "Inflation",
      "first_period_date": "1996-12-31T00:00:00+00:00",
      "frequency": "A",
      "last_period_date": "2025-12-31T00:00:00+00:00",
      "latest_value": null,
      "previous_value": 1.5,
      "publication_status": "up_to_date",
      "publisher": "Eurostat",
      "ref_area": "GR",
      "series_key": "ICP.A.GR.N.095200.4.INW",
      "series_url": "https://webstat.banque-france.fr/fr/catalogue/ICP/ICP.A.GR.N.095200.4.INW",
      "title_en": "Greece, Weight in general price index newspapers and periodicals",
      "title_fr": "Grèce, Poids des journaux et périodiques dans l'indice général des prix",
      "unit": "PURE_NUMB",
      "updated_at": "2025-12-19T15:02:59+00:00"
    }
  ],
  "source_url": "https://webstat.banque-france.fr/api/explore/v2.1/catalog/datasets?limit=20&offset=0",
  "total": 43661
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].dataset_group` | The code for the dataset family or category, such as ICP, CONJ2, or CNF. |
| `items[].series_key` | The standard SDMX identifier for the time series. |
| `items[].frequency` | The reporting frequency of the series, such as A for annual, Q for quarterly, or M for monthly. |
| `items[].ref_area` | The country or regional code for the observation area, such as FR for France or GR for Greece. |
| `items[].first_period_date` | The start date of the time series as an ISO 8601 timestamp. |
| `items[].last_period_date` | The end date or latest coverage date of the time series as an ISO 8601 timestamp. |
| `items[].latest_value` | The most recent numeric observation value, or null if not available. |
| `items[].previous_value` | The observation value immediately preceding the latest value. |
| `items[].series_url` | The web URL to view the series catalog entry directly on the Banque de France Webstat portal. |
| `total` | The total number of series matching the search and filter criteria. |

### Notes

- Pagination is handled using 'limit' (defaults to 20) and 'offset' (defaults to 0).
- Frequencies must be provided as single-letter codes: D (daily), W (weekly), M (monthly), Q (quarterly), H (semi-annual), or A (annual).
- Once you obtain a series identifier, use [banque-france-fr/get-series](get-series.md) to retrieve its complete historical observations.
- Data comes from Banque de France and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/banque-france-fr/search-series.json`](../../../catalog/models/banque-france-fr/search-series.json) · Store page: https://www.sandbase.ai/model/banque-france-fr/search-series
