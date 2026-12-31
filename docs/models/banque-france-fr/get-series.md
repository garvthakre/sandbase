# Banque de France Series Observations API: pricing, parameters and code examples

`banque-france-fr/get-series` · data API · Banque de France · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/banque-de-france.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=banque-france-fr%2Fget-series#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Looking up a known Webstat series key returned by search_series, such as France 10-year Government Bond yields (FM.M.FR.EUR.FR2.BB.FR10YT_RR.YLD) or the euro short-term rate (ESTR.B.EU000A2X2A25.WT).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=banque-france-fr%2Fget-series#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=banque-france-fr%2Fget-series#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "banque-france-fr/get-series", "series_id": "FM.M.FR.EUR.FR2.BB.FR10YT_RR.YLD"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('banque-france-fr/get-series', {'series_id': 'FM.M.FR.EUR.FR2.BB.FR10YT_RR.YLD'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("banque-france-fr/get-series", {
  "series_id": "FM.M.FR.EUR.FR2.BB.FR10YT_RR.YLD"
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
	result, err := c.Run(ctx, "banque-france-fr/get-series", sandbase.Params{
		"series_id": "FM.M.FR.EUR.FR2.BB.FR10YT_RR.YLD",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/banque-france-fr/get-series` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `series_id` | string | yes | Exact Webstat SDMX series_key (e.g. FM.M.FR.EUR.FR2.BB.FR10YT_RR.YLD), its dataset_id form (fm-m-fr-eur-fr2-bb-fr10yt_rr-yld), or a webstat.banque-france.fr catalogue URL. ECB EST keys are accepted as Webstat ESTR. Use…  |

## Details

This API retrieves metadata, taxonomy paths, date coverage ranges, and the two most recent observation values for a single Banque de France Webstat time series. It requires a series identifier provided as an exact SDMX key, a dataset slug, or a Webstat catalogue URL.

### Use cases

- Looking up current and prior values for sovereign yields, such as the France 10-year Government Bond.
- Checking the euro short-term rate (€STR) using its standard reference key.
- Validating the reporting frequency and available historical date ranges before scheduling automated data pulls.
- Populating dashboard labels and taxonomy paths with official English or French indicator metadata.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/banque-france-fr/get-series" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"series_id": "FM.M.FR.EUR.FR2.BB.FR10YT_RR.YLD"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `series_id` | string | Yes | Exact Webstat SDMX series_key (e.g. FM.M.FR.EUR.FR2.BB.FR10YT_RR.YLD), its dataset_id form (fm-m-fr-eur-fr2-bb-fr10yt_rr-yld), or a webstat.banque-france.fr catalogue URL. ECB EST keys are accepted as Webstat ESTR. Use search_series to find keys. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "dataset_description_en": "Data on rates and conditions in the financial market.",
  "dataset_description_fr": "Données sur les taux et les conditions du marché financier",
  "dataset_group": "FM",
  "dataset_id": "fm-m-fr-eur-fr2-bb-fr10yt_rr-yld",
  "dataset_title_en": "Financial Market Data",
  "dataset_title_fr": "Marché financier, taux",
  "dataset_uid": "da_q1is0m",
  "decimals": 4,
  "first_period_date": "1986-01-31T00:00:00+00:00",
  "frequency": "M",
  "last_period_date": "2026-11-30T00:00:00+00:00",
  "latest_value": 4.8177,
  "path_en": "Rates and prices/Market interest rates",
  "path_fr": "Taux et cours/Taux d'intérêt de marché",
  "previous_value": 4.9016,
  "publication_status": "up_to_date",
  "publisher": "Banque de France",
  "ref_area": "FR",
  "series_key": "FM.M.FR.EUR.FR2.BB.FR10YT_RR.YLD",
  "series_url": "https://webstat.banque-france.fr/fr/catalogue/FM/FM.M.FR.EUR.FR2.BB.FR10YT_RR.YLD",
  "source_url": "https://webstat.banque-france.fr/api/explore/v2.1/catalog/datasets/fm-m-fr-eur-fr2-bb-fr10yt_rr-yld",
  "title_en": "France - 10 year Government Bond",
  "title_fr": "Taux de l'emprunt phare à 10 ans - France",
  "title_long_en": "France - 10 year Government Bond",
  "title_long_fr": "Taux de l'emprunt phare à 10 ans - France",
  "unit": "PC",
  "unit_multiplier": 0,
  "updated_at": "2026-12-03T10:01:23+00:00"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `series_key` | The exact SDMX series identifier string composed of dataset, frequency, and dimension codes. |
| `latest_value` | The numeric observation value recorded for the most recent period. |
| `previous_value` | The numeric observation value recorded for the period immediately prior to the latest period. |
| `first_period_date` | ISO 8601 timestamp representing the start date of the series' historical coverage. |
| `last_period_date` | ISO 8601 timestamp representing the end date or most recent observation period. |
| `frequency` | Single-letter frequency code of the series, such as 'M' for monthly or 'B' for business daily. |
| `unit` | Unit code representing the measurement standard of the values, such as 'PC' for percentage. |
| `publication_status` | Status string indicating the reporting state of the series, such as 'up_to_date'. |
| `title_en` | The official English name of the series. |
| `updated_at` | ISO 8601 timestamp indicating when the series was last updated. |

### Notes

- The series_id input accepts standard Webstat SDMX keys, lowercase hyphenated dataset IDs, or full webstat.banque-france.fr catalogue URLs.
- If you do not have the exact series key, find it using [banque-france-fr/search-series](search-series.md).
- ECB EST keys are automatically mapped to Webstat ESTR keys, but note that Webstat does not carry current Euribor data.
- Data comes from Banque de France and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/banque-france-fr/get-series.json`](../../../catalog/models/banque-france-fr/get-series.json) · Store page: https://www.sandbase.ai/model/banque-france-fr/get-series
