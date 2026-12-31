# TenderNed Planned Procurement Details API: pricing, parameters and code examples

`tenderned-nl/get-planned-procurement` · data API · TenderNed · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tenderned.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tenderned-nl%2Fget-planned-procurement#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pass `id` from a list_planned_procurements row.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tenderned-nl%2Fget-planned-procurement#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tenderned-nl%2Fget-planned-procurement#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tenderned-nl/get-planned-procurement", "id": 62}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tenderned-nl/get-planned-procurement', {'id': 62})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tenderned-nl/get-planned-procurement", {
  "id": 62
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
	result, err := c.Run(ctx, "tenderned-nl/get-planned-procurement", sandbase.Params{
		"id": 62,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tenderned-nl/get-planned-procurement` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | number | yes | TenderKalender id.  |

## Details

This API returns the complete details of a single planned public procurement listed on TenderNed's TenderKalender. It requires a numeric procurement identifier passed in the request body. The response provides project descriptions, scheduling estimates, contracting authorities, and procurement classifications.

### Use cases

- Retrieve the full scope and project description for a scheduled municipal or national tender.
- Verify whether a contracting authority plans to hold a market consultation prior to tender release.
- Track the projected calendar quarter and year for upcoming contract opportunities.
- Map scheduled projects to internal vendor capabilities using CPV and NUTS classification codes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tenderned-nl/get-planned-procurement" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": 62}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | number | Yes | TenderKalender id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country": "NL",
  "language": "nl",
  "observed_at_ms": 1798476631656,
  "procurement": {
    "award_criteria": {
      "code": "EMVI",
      "label": "Beste prijs-kwaliteit verhouding"
    },
    "category": null,
    "chance": {
      "code": "H",
      "label": "Hoog"
    },
    "contract_nature": {
      "code": "OOP",
      "label": "Overheidsopdracht"
    },
    "contract_type": {
      "code": "W",
      "label": "Werken"
    },
    "contracting_authority": "Gemeente Vlissingen",
    "cpv_codes": [
      {
        "code": "45220000-5",
        "label": "Civieltechnische en bouwwerkzaamheden",
        "main": true
      }
    ],
    "currency": null,
    "description": "De wijk Westerzicht gaat de komende jaren volledig op de schop. De kabels en leidingen worden door de nutsbedrijven vervangen, de gemeente gaat de riolering,...",
    "duration_period": {
      "code": "GEN",
      "label": "Geen"
    },
    "duration_unit": null,
    "duration_value": null,
    "end_date": null,
    "id": 62,
    "last_modified": "2026-05-06T10:04:22.44832",
    "market_consultation_first": true,
    "nuts_codes": [
      {
        "code": "NL342",
        "label": "Overig Zeeland"
      }
    ],
    "organisation_role": null,
    "procedure": {
      "code": "OHP",
      "label": "Onderhandse procedure"
    },
    "quarter": {
      "code": "Q2",
      "label": "Tweede kwartaal"
    },
    "scope": {
      "code": "NL",
      "label": "Nationaal"
    },
    "source_url": "https://www.tenderned.nl/tenderkalender/62",
    "start_date": null,
    "title": "Herinrichting Westerzicht Fase 1",
    "value": null,
    "value_kind": null,
    "value_max": null,
    "value_min": null,
    "year": 2026
  },
  "time_zone": "Europe/Amsterdam"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `procurement.id` | Unique numeric identifier for the TenderKalender planned procurement record. |
| `procurement.title` | Official project title of the planned procurement. |
| `procurement.contracting_authority` | Name of the government body or organization organizing the procurement. |
| `procurement.description` | Full text summary explaining the scope, requirements, and context of the planned work. |
| `procurement.cpv_codes[].code` | Common Procurement Vocabulary code indicating the product or service category. |
| `procurement.nuts_codes[].code` | Nomenclature of Territorial Units for Statistics regional code where the contract will be executed. |
| `procurement.quarter.code` | Estimated calendar quarter code for tender publication, such as Q1, Q2, Q3, or Q4. |
| `procurement.year` | Estimated calendar year for tender publication. |
| `procurement.market_consultation_first` | Boolean indicating whether the authority conducts a market consultation before the formal tender. |
| `procurement.last_modified` | ISO 8601 timestamp showing when the planned procurement was last updated on TenderNed. |

### Notes

- Procurement identifiers can be retrieved from [tenderned-nl/list-planned-procurements](list-planned-procurements.md).
- Passing an invalid or nonexistent `id` returns a not found response.
- Tentative attributes such as `value`, `start_date`, and `end_date` will return `null` if not yet specified by the contracting authority.
- Data comes from TenderNed and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tenderned-nl/get-planned-procurement.json`](../../../catalog/models/tenderned-nl/get-planned-procurement.json) · Store page: https://www.sandbase.ai/model/tenderned-nl/get-planned-procurement
