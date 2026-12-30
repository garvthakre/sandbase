# European Medicines Agency Orphan Designations API: pricing, parameters and code examples

`ema-europa-eu/orphan-designations` · data API · European Medicines Agency · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/european-medicines-agency.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ema-europa-eu%2Forphan-designations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search EU orphan designations: EU/3 designation number, active substance, the rare condition (intended use), status and designation or refusal date, with the authorised medicine that carries it, if any.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ema-europa-eu%2Forphan-designations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ema-europa-eu%2Forphan-designations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ema-europa-eu/orphan-designations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ema-europa-eu/orphan-designations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ema-europa-eu/orphan-designations", {});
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
	result, err := c.Run(ctx, "ema-europa-eu/orphan-designations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ema-europa-eu/orphan-designations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | EMA orphan designation page URL, e.g. https://www.ema.europa.eu/en/medicines/human/orphan-designations/eu-3-18-2068. Adds sponsor and prevalence. No match is not_found.  |
| `limit` | number |  | Limit.  |
| `query` | string |  | Words that must all appear, case-insensitive, in the active substance, intended use (condition), medicine name or designation number, e.g. amyotrophic lateral sclerosis.  |
| `cursor` | string |  | next_cursor from a previous page with the same filters. Pattern: ^[0-9]{1,6}$.  |
| `status` | string |  | Positive means currently designated.  |
| `designated_to` | string |  | Designation or refusal on or before this date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `designated_from` | string |  | Designation or refusal on or after this date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `ema_product_number` | string |  | Only designations linked to this authorised medicine, e.g. EMEA/H/C/004938. Pattern: ^EMEA/[HV]/C/[0-9]{6}$.  |
| `eu_designation_number` | string |  | Exact EU designation number, e.g. EU/3/18/2068. Adds sponsor and prevalence. No match is not_found. Pattern: ^EU/3/[0-9]{2}/[0-9]{1,5}$.  |

## Details

This API retrieves European Union orphan drug designations published by the European Medicines Agency (EMA), including designation numbers, active substances, target conditions, and decision dates. Users can query the dataset using filters such as text search keywords, designation dates, status, or specific medicine identifiers. Direct lookups by designation number or EMA URL return additional details like the sponsor and estimated condition prevalence.

### Use cases

- Track newly granted EU orphan medicinal product designations for specific therapeutic areas.
- Check whether an active substance or rare condition has an active positive orphan status in the EU.
- Map orphan designations to approved commercial medicines using the EMA product number.
- Monitor decision dates and status changes for pipeline orphan designations over specific time periods.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ema-europa-eu/orphan-designations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | next_cursor from a previous page with the same filters. Pattern: ^[0-9]{1,6}$. |
| `designated_from` | string | No | Designation or refusal on or after this date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `designated_to` | string | No | Designation or refusal on or before this date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `ema_product_number` | string | No | Only designations linked to this authorised medicine, e.g. EMEA/H/C/004938. Pattern: ^EMEA/[HV]/C/[0-9]{6}$. |
| `eu_designation_number` | string | No | Exact EU designation number, e.g. EU/3/18/2068. Adds sponsor and prevalence. No match is not_found. Pattern: ^EU/3/[0-9]{2}/[0-9]{1,5}$. |
| `limit` | number | No | Limit. |
| `query` | string | No | Words that must all appear, case-insensitive, in the active substance, intended use (condition), medicine name or designation number, e.g. amyotrophic lateral sclerosis. |
| `status` | string | No | Positive means currently designated. |
| `url` | string | No | EMA orphan designation page URL, e.g. https://www.ema.europa.eu/en/medicines/human/orphan-designations/eu-3-18-2068. Adds sponsor and prevalence. No match is not_found. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "license": {
    "attribution": "Source: European Medicines Agency (EMA), https://www.ema.europa.eu. Reproduced under EMA's legal notice, which requires EMA to be acknowledged as the source:...",
    "name": "EMA legal notice",
    "url": "https://www.ema.europa.eu/en/about-us/about-website/legal-notice"
  },
  "next_cursor": "10",
  "observed_at_ms": 1798473310703,
  "records": [
    {
      "active_substance": "[4'-(Methylamido)-2,2':6',2''-terpyridine-kappa3N,N',N''][2,2'-bipyridine-kappa2N,N'][6-benzoyl-2-(3-(methylsulfanyl)propyl)-5-phenyl-1,7-dihydro-4H-pyrrolo[...",
      "decision_date": "2026-12-08",
      "ema_product_numbers": [],
      "eu_designation_number": "EU/3/26/3325",
      "first_published": "2026-12-18",
      "intended_use": "Treatment of uveal melanoma",
      "last_updated": null,
      "medicine_names": [],
      "source_url": "https://www.ema.europa.eu/en/medicines/human/orphan-designations/eu-3-26-3325",
      "status": "Positive"
    }
  ],
  "source_updated_at": "2026-12-28T06:02:05Z",
  "source_url": "https://www.ema.europa.eu/en/documents/report/medicines-output-orphan_designations-json-report_en.json",
  "total_matching": 3371
}
```

### Response fields

| Field | Meaning |
|---|---|
| `license.attribution` | The mandatory legal attribution text acknowledging the European Medicines Agency as the data source. |
| `next_cursor` | Pagination cursor string to pass into the cursor parameter to retrieve the next page of results. |
| `total_matching` | The total count of orphan designation records matching the applied search filters. |
| `records[].eu_designation_number` | The official EU orphan designation identifier formatted as EU/3/YY/NNNN. |
| `records[].active_substance` | The scientific or chemical name of the active substance granted orphan designation. |
| `records[].intended_use` | The rare disease or medical condition targeted by the designation. |
| `records[].status` | The current status of the designation, such as Positive for active designations. |
| `records[].decision_date` | The date the designation or refusal decision was formally issued, formatted as YYYY-MM-DD. |
| `records[].ema_product_numbers` | An array of linked EMA product identifiers (format EMEA/H/C/XXXXXX) if the designation is attached to an authorised medicine. |
| `records[].source_url` | The direct web URL to the orphan designation overview page on the EMA website. |

### Notes

- Pagination is cursor-based; provide the next_cursor value as the cursor parameter with identical filters to retrieve subsequent pages.
- Date parameters designated_from and designated_to require ISO YYYY-MM-DD format strings.
- Querying with eu_designation_number or url performs an exact lookup that augments the record with the sponsor name and prevalence estimate, returning not_found if unmatched.
- Designations linked to authorized products can be cross-referenced with authorized drug summaries using the [ema-europa-eu/medicines](medicines.md) API.
- Data comes from European Medicines Agency and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ema-europa-eu/orphan-designations.json`](../../../catalog/models/ema-europa-eu/orphan-designations.json) · Store page: https://www.sandbase.ai/model/ema-europa-eu/orphan-designations
