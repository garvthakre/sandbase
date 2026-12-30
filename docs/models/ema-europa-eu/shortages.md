# European Medicines Agency Shortages API: pricing, parameters and code examples

`ema-europa-eu/shortages` · data API · European Medicines Agency · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/european-medicines-agency.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ema-europa-eu%2Fshortages#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search medicine supply shortages assessed by EMA: medicine, INN, status (Shortage ongoing, Shortage resolved, Medicine discontinued), pharmaceutical forms and strengths affected, availability of alternatives, expected…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ema-europa-eu%2Fshortages#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ema-europa-eu%2Fshortages#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ema-europa-eu/shortages"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ema-europa-eu/shortages', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ema-europa-eu/shortages", {});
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
	result, err := c.Run(ctx, "ema-europa-eu/shortages", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ema-europa-eu/shortages` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `query` | string |  | Words that must all appear, case-insensitive, in the medicine affected, INN, therapeutic area or pharmaceutical form, e.g. immunoglobulins.  |
| `cursor` | string |  | next_cursor from a previous page with the same filters. Pattern: ^[0-9]{1,6}$.  |
| `status` | string |  | Exact supply_shortage_status, case-insensitive: Shortage ongoing, Shortage resolved or Medicine discontinued.  |
| `category` | string |  | Category.  |
| `record_id` | string |  | record_id returned by this function, e.g. cerezyme. No match is not_found. Pattern: ^[a-z0-9-]{1,200}$.  |

## Details

This API returns medicine supply shortages assessed by the European Medicines Agency (EMA), including shortage status, affected strengths, alternative availability, and expected resolution. It supports filtering by keyword queries, product category, or shortage status, as well as direct lookups using a specific record ID. Results reflect EU-level assessments rather than exhaustive national-level shortages.

### Use cases

- Track active drug supply disruptions across the EU by filtering for ongoing shortages.
- Verify if alternative treatments exist for a specific medicine experiencing supply constraints.
- Monitor resolution timelines and publication updates for critical pharmaceutical products.
- Cross-reference supply disruptions against broader drug details using the [ema-europa-eu/medicines](medicines.md) API.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ema-europa-eu/shortages" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Category. |
| `cursor` | string | No | next_cursor from a previous page with the same filters. Pattern: ^[0-9]{1,6}$. |
| `limit` | number | No | Limit. |
| `query` | string | No | Words that must all appear, case-insensitive, in the medicine affected, INN, therapeutic area or pharmaceutical form, e.g. immunoglobulins. |
| `record_id` | string | No | record_id returned by this function, e.g. cerezyme. No match is not_found. Pattern: ^[a-z0-9-]{1,200}$. |
| `status` | string | No | Exact supply_shortage_status, case-insensitive: Shortage ongoing, Shortage resolved or Medicine discontinued. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Source: European Medicines Agency (EMA), https://www.ema.europa.eu. Reproduced under EMA's legal notice, which requires EMA to be acknowledged as the source:...",
  "data_timestamp": "2026-12-28T06:05:13Z",
  "dataset_records": 87,
  "next_cursor": "10",
  "observed_at_ms": 1798473310441,
  "records": [
    {
      "data": {
        "availability_of_alternatives": "Yes",
        "category": "Human",
        "expected_resolution": "",
        "expected_resolution_date": "",
        "first_published_date": "11/05/2023",
        "international_non_proprietary_name_inn_or_common_name": "paclitaxel",
        "last_updated_date": "18/12/2023",
        "medicine_affected": "Abraxane",
        "pharmaceutical_forms_affected": "Powder for dispersion for injection",
        "shortage_url": "https://www.ema.europa.eu/en/medicines/human/shortages/abraxane",
        "start_of_shortage_date": "",
        "strengths_affected": "5 mg/ml",
        "supply_shortage_status": "Shortage resolved",
        "therapeutic_area_mesh": "Breast Neoplasms;Pancreatic Neoplasms;Carcinoma, Non-Small-Cell Lung"
      },
      "medicine_affected": "Abraxane",
      "record_id": "abraxane",
      "shortage_url": "https://www.ema.europa.eu/en/medicines/human/shortages/abraxane"
    }
  ],
  "source_url": "https://www.ema.europa.eu/en/documents/report/shortages-output-json-report_en.json",
  "total_matching": 87
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].record_id` | The unique slug identifier for the shortage record, suitable for exact record lookup. |
| `records[].medicine_affected` | The commercial name or general product grouping of the medicine facing a shortage. |
| `records[].data.international_non_proprietary_name_inn_or_common_name` | The active substance or INN names, with multiple ingredients separated by semicolons. |
| `records[].data.supply_shortage_status` | Current shortage status, such as 'Shortage ongoing', 'Shortage resolved', or 'Medicine discontinued'. |
| `records[].data.availability_of_alternatives` | Indicates whether alternative treatments or formulations are available ('Yes' or 'No'). |
| `records[].data.pharmaceutical_forms_affected` | The dosage forms impacted by the supply shortage, such as injections or powder solutions. |
| `records[].data.strengths_affected` | Specific drug dosages and strengths impacted by the supply issue, separated by semicolons. |
| `records[].data.expected_resolution` | Free-text description or estimated timeframe for when the supply shortage is expected to resolve. |
| `records[].data.last_updated_date` | The date the shortage notice was last modified by the EMA, formatted as DD/MM/YYYY. |
| `next_cursor` | Opaque pagination cursor string to pass into the next request to retrieve the subsequent page of results. |

### Notes

- Paginate through result sets by passing the returned `next_cursor` value into the `cursor` query parameter on subsequent calls.
- The `status` filter requires an exact match from three supported values: 'Shortage ongoing', 'Shortage resolved', or 'Medicine discontinued'.
- Dates in the `data` object follow the 'DD/MM/YYYY' format, and several fields like `expected_resolution_date` or `start_of_shortage_date` may be empty strings when unrecorded.
- You can retrieve detailed product authorizations and regulatory assessments by cross-referencing names with [ema-europa-eu/medicines](medicines.md).
- Data comes from European Medicines Agency and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ema-europa-eu/shortages.json`](../../../catalog/models/ema-europa-eu/shortages.json) · Store page: https://www.sandbase.ai/model/ema-europa-eu/shortages
