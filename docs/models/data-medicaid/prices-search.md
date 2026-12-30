# Medicaid open data: SDUD and NADAC Prices Search API: pricing, parameters and code examples

`data-medicaid/prices-search` · data API · Medicaid open data: SDUD and NADAC · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/medicaid-open-data-sdud-and-nadac.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-medicaid%2Fprices-search#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here for a price question about a drug: "what does a pharmacy salary for Eliquis 5 mg" or "which atorvastatin NDCs changed price this month".

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-medicaid%2Fprices-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-medicaid%2Fprices-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-medicaid/prices-search", "query": "eliquis 5 mg"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-medicaid/prices-search', {'query': 'eliquis 5 mg'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-medicaid/prices-search", {
  "query": "eliquis 5 mg"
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
	result, err := c.Run(ctx, "data-medicaid/prices-search", sandbase.Params{
		"query": "eliquis 5 mg",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-medicaid/prices-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `ndc` | string |  | One NDC: 11 digits (`00003089421`) or hyphenated 5-4-2, 4-4-2, 5-3-2 or 5-4-1 (`0003-0894-21`). A bare 10-digit NDC is ambiguous and rejected. Pattern: ^[0-9]+(-[0-9]+-[0-9]+)?$.  |
| `limit` | number |  | Results per page.  |
| `query` | string |  | Drug name, optionally with strength and form, matched word by word against the NADAC description: `eliquis`, `eliquis 5 mg`, `atorvastatin 10mg tablet`. A strength matches as written after a space, so `10 mg` does not…  |
| `offset` | number |  | `next_offset` from the previous page; repeat the same input with it.  |
| `effective_to` | string |  | List rates that took effect on or before this date (YYYY-MM-DD) instead of reading the newest file. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `effective_from` | string |  | List rates that took effect on or after this date (YYYY-MM-DD) instead of reading the newest file. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API returns National Average Drug Acquisition Cost (NADAC) per-unit pricing records for pharmaceuticals. It accepts a text search query for drug name, strength, and form, or an exact National Drug Code (NDC). Omitting date filters returns the latest weekly pricing file, while adding effective date bounds searches historical rate changes.

### Use cases

- Look up the current benchmark pharmacy acquisition cost for a specific brand or generic medication.
- Retrieve all active package NDCs and unit prices matching a drug name, strength, and dosage form.
- Find NDC rate updates that took effect within a specific calendar date range.
- Verify the official pricing unit and over-the-counter status for a targeted drug package.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-medicaid/prices-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "eliquis 5 mg"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `effective_from` | string | No | List rates that took effect on or after this date (YYYY-MM-DD) instead of reading the newest file. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `effective_to` | string | No | List rates that took effect on or before this date (YYYY-MM-DD) instead of reading the newest file. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `limit` | number | No | Results per page. |
| `ndc` | string | No | One NDC: 11 digits (`00003089421`) or hyphenated 5-4-2, 4-4-2, 5-3-2 or 5-4-1 (`0003-0894-21`). A bare 10-digit NDC is ambiguous and rejected. Pattern: ^[0-9]+(-[0-9]+-[0-9]+)?$. |
| `offset` | number | No | `next_offset` from the previous page; repeat the same input with it. |
| `query` | string | No | Drug name, optionally with strength and form, matched word by word against the NADAC description: `eliquis`, `eliquis 5 mg`, `atorvastatin 10mg tablet`. A strength matches as written after a space, so `10 mg` does not match `110 MG`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "effective_from": null,
  "effective_to": null,
  "license": {
    "attribution": "Source: Centers for Medicare & Medicaid Services (CMS), National Average Drug Acquisition Cost (NADAC), data.medicaid.gov. Use does not imply CMS endorsement.",
    "name": "Public domain (U.S. Government work)",
    "url": "https://www.usa.gov/publicdomain/label/1.0/"
  },
  "limit": 25,
  "mode": "latest_file",
  "ndc": null,
  "next_offset": null,
  "observed_at_ms": 1798478806526,
  "offset": 0,
  "query": "eliquis 5 mg",
  "results": [
    {
      "classification": "B",
      "classification_label": "brand",
      "description": "ELIQUIS 5 MG TABLET",
      "effective_date": "2026-12-23",
      "explanation": [
        "Calculated from the most recently completed pharmacy survey"
      ],
      "explanation_codes": [
        1
      ],
      "generic_effective_date": null,
      "generic_nadac_per_unit": null,
      "in_latest_file": true,
      "last_published": "2026-12-23",
      "nadac_per_unit": 5.52095,
      "ndc": "00003089421",
      "ndc_5_4_2": "00003-0894-21",
      "otc": false,
      "pricing_unit": "EA",
      "source_url": "https://data.medicaid.gov/dataset/fbb83258-11c7-47f5-8b18-5f8e79f7e704"
    }
  ],
  "source_updated_at": "2026-12-23",
  "source_url": "https://data.medicaid.gov/dataset/fbb83258-11c7-47f5-8b18-5f8e79f7e704",
  "total_count": 4
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].ndc` | The unhyphenated 11-digit National Drug Code identifier for the drug package. |
| `results[].ndc_5_4_2` | The National Drug Code formatted with hyphens in the standard 5-4-2 layout. |
| `results[].description` | The drug description, including brand or generic name, strength, and dosage form. |
| `results[].nadac_per_unit` | The calculated national average drug acquisition cost per pricing unit in US dollars. |
| `results[].pricing_unit` | The unit of measurement used for the unit price, such as EA for each. |
| `results[].effective_date` | The date in YYYY-MM-DD format when this specific NADAC rate took effect. |
| `results[].classification_label` | The drug classification indicator, such as brand or generic. |
| `results[].otc` | A boolean indicating true if the drug is sold over-the-counter or false if prescription only. |
| `total_count` | The total number of records matching the query and date filters across all pages. |

### Notes

- NDC inputs must be either an 11-digit numeric string or hyphenated into 5-4-2, 4-4-2, 5-3-2, or 5-4-1 segments; 10-digit unhyphenated NDCs are rejected.
- Paginate through matching records by supplying the returned `next_offset` value into the `offset` parameter of your next request.
- Omitting `effective_from` and `effective_to` limits results to the latest published weekly file, whereas providing either date returns chronological rate adjustments across past files.
- To view full historical price revisions for an NDC since 2013, use [data-medicaid/prices-history](prices-history.md).
- Data comes from Medicaid open data: SDUD and NADAC and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-medicaid/prices-search.json`](../../../catalog/models/data-medicaid/prices-search.json) · Store page: https://www.sandbase.ai/model/data-medicaid/prices-search
