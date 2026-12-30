# Medicaid open data: SDUD and NADAC Prices History API: pricing, parameters and code examples

`data-medicaid/prices-history` · data API · Medicaid open data: SDUD and NADAC · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/medicaid-open-data-sdud-and-nadac.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-medicaid%2Fprices-history#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use with an NDC from `search` or from FDA's NDC directory for "how has the acquisition cost of Eliquis 5 mg changed since 2020".

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-medicaid%2Fprices-history#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-medicaid%2Fprices-history#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-medicaid/prices-history", "ndc": "00003089421"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-medicaid/prices-history', {'ndc': '00003089421'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-medicaid/prices-history", {
  "ndc": "00003089421"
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
	result, err := c.Run(ctx, "data-medicaid/prices-history", sandbase.Params{
		"ndc": "00003089421",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-medicaid/prices-history` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `to` | string |  | Keep only rates that took effect on or before this date (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `ndc` | string | yes | The NDC: 11 digits (`00003089421`) or hyphenated 5-4-2, 4-4-2, 5-3-2 or 5-4-1 (`0003-0894-21`). A bare 10-digit NDC is ambiguous and rejected. Pattern: ^[0-9]+(-[0-9]+-[0-9]+)?$.  |
| `from` | string |  | Keep only rates still in force on or after this date (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This endpoint returns the historical National Average Drug Acquisition Cost (NADAC) rates for a single National Drug Code (NDC) since November 2013, ordered from newest to oldest. It requires an NDC formatted as 11 digits or standard hyphenated segments, and accepts optional date boundaries to filter the effective period. The response summarizes net price changes over time and lists each rate alongside its publication timeframe.

### Use cases

- Track how the acquisition cost of a specific drug product has fluctuated across multiple years.
- Calculate the net percentage price change between a drug's earliest and latest recorded acquisition rates.
- Determine the exact NADAC unit rate that was active on a specific historical date.
- Verify whether an NDC remains active and present in the most recent weekly NADAC publication.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-medicaid/prices-history" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ndc": "00003089421"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `from` | string | No | Keep only rates still in force on or after this date (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `ndc` | string | Yes | The NDC: 11 digits (`00003089421`) or hyphenated 5-4-2, 4-4-2, 5-3-2 or 5-4-1 (`0003-0894-21`). A bare 10-digit NDC is ambiguous and rejected. Pattern: ^[0-9]+(-[0-9]+-[0-9]+)?$. |
| `to` | string | No | Keep only rates that took effect on or before this date (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "change": {
    "from_effective_date": "2013-08-30",
    "from_nadac_per_unit": 4.30924,
    "percent": 28.12,
    "to_effective_date": "2026-12-23",
    "to_nadac_per_unit": 5.52095
  },
  "classification": "B",
  "classification_label": "brand",
  "description": "ELIQUIS 5 MG TABLET",
  "from": null,
  "in_latest_file": true,
  "last_published": "2026-12-23",
  "license": {
    "attribution": "Source: Centers for Medicare & Medicaid Services (CMS), National Average Drug Acquisition Cost (NADAC), data.medicaid.gov. Use does not imply CMS endorsement.",
    "name": "Public domain (U.S. Government work)",
    "url": "https://www.usa.gov/publicdomain/label/1.0/"
  },
  "ndc": "00003089421",
  "ndc_5_4_2": "00003-0894-21",
  "observed_at_ms": 1798476270481,
  "otc": false,
  "pricing_unit": "EA",
  "rates": [
    {
      "classification": "B",
      "effective_date": "2026-12-23",
      "first_published": "2026-12-23",
      "last_published": "2026-12-23",
      "nadac_per_unit": 5.52095
    }
  ],
  "source_updated_at": "2026-12-23",
  "source_url": "https://data.medicaid.gov/dataset/fbb83258-11c7-47f5-8b18-5f8e79f7e704",
  "to": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `change.percent` | Percentage change in NADAC per unit between the oldest and newest rate in the selected range. |
| `change.from_nadac_per_unit` | Unit price in USD for the oldest recorded rate in the evaluated period. |
| `description` | Standard product description, including drug name, strength, and dosage form. |
| `in_latest_file` | Boolean flag indicating whether the NDC was listed in the most recent weekly file. |
| `pricing_unit` | Billing unit for the rate, such as "EA" (each) or "ML" (milliliters). |
| `rates[].effective_date` | Date formatted as YYYY-MM-DD when this rate officially took effect. |
| `rates[].nadac_per_unit` | National Average Drug Acquisition Cost per unit in USD. |
| `rates[].first_published` | Date formatted as YYYY-MM-DD of the first weekly file publication that listed this rate. |
| `rates[].last_published` | Date formatted as YYYY-MM-DD of the final weekly file publication that included this rate. |

### Notes

- The `ndc` parameter accepts an 11-digit string or hyphenated 5-4-2, 4-4-2, 5-3-2, or 5-4-1 formats; unhyphenated 10-digit NDCs are rejected.
- The optional `from` and `to` parameters require YYYY-MM-DD strings to filter rates in force during that timeframe.
- If an NDC has never appeared in a weekly file or has no active rates within the selected date range, the endpoint returns a `not_found` response.
- To look up NDCs by drug name before querying rate histories, use [data-medicaid/prices-search](prices-search.md).
- Data comes from Medicaid open data: SDUD and NADAC and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-medicaid/prices-history.json`](../../../catalog/models/data-medicaid/prices-history.json) · Store page: https://www.sandbase.ai/model/data-medicaid/prices-history
