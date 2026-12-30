# UK Sanctions List full list file Records Get API: pricing, parameters and code examples

`sanctionslist-fcdo-gov-uk/records-get` · data API · UK Sanctions List full list file · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/uk-sanctions-list-full-list-file.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sanctionslist-fcdo-gov-uk%2Frecords-get#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Fetch or refresh one record whose UniqueID (source_record_id) is known.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sanctionslist-fcdo-gov-uk%2Frecords-get#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sanctionslist-fcdo-gov-uk%2Frecords-get#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sanctionslist-fcdo-gov-uk/records-get", "unique_id": "AFG0047"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sanctionslist-fcdo-gov-uk/records-get', {'unique_id': 'AFG0047'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sanctionslist-fcdo-gov-uk/records-get", {
  "unique_id": "AFG0047"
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
	result, err := c.Run(ctx, "sanctionslist-fcdo-gov-uk/records-get", sandbase.Params{
		"unique_id": "AFG0047",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sanctionslist-fcdo-gov-uk/records-get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `unique_id` | string | yes | UniqueID: three letters and four digits (AFG0001), optionally prefixed uksl:.  |

## Details

This API retrieves a single designation record from the UK Sanctions List using its UniqueID. It returns all associated entity details, including names, aliases, addresses, identifiers, and specific active sanctions indicators. The endpoint requires a valid UniqueID string in the request.

### Use cases

- Refresh a specific entity profile in an internal database when its UK Sanctions UniqueID is already stored.
- Check the specific sanctions measures and legal basis applied to a target entity.
- Inspect all known alias names, non-Latin script spellings, and passport identifiers for an individual.
- Verify whether a previously recorded sanctions entry has been removed or delisted from the active list.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sanctionslist-fcdo-gov-uk/records-get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"unique_id": "AFG0047"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `unique_id` | string | Yes | UniqueID: three letters and four digits (AFG0001), optionally prefixed uksl:. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "addresses": [
    {
      "country": "Afghanistan",
      "full": "Kabul, Afghanistan",
      "lines": [
        "Kabul"
      ],
      "postal_code": null
    }
  ],
  "birth_dates": [
    {
      "iso": "1958",
      "value": "dd/mm/1958"
    }
  ],
  "birth_places": [
    {
      "country": "Afghanistan",
      "town": "Mial area, Spin Boldak District, Kandahar Province"
    }
  ],
  "date_designated": "25/01/2001",
  "designation_source": "UN",
  "designation_sources": [
    "UN"
  ],
  "email_addresses": [],
  "entity_type": "person",
  "entity_type_source": "Individual",
  "genders": [
    "Male"
  ],
  "identifiers": [
    {
      "issuing_country": null,
      "notes": "Afghanistan diplomatic passport, issued on 4 Aug. 2024 in Kabul, Afghanistan, expires on 4 Aug. 2029 (Name in Latin script: Mohammad Eisa Sani)",
      "scheme": "passport",
      "value": "D0010402"
    }
  ],
  "last_updated": "2026-10-13",
  "last_updated_source": "13/10/2026",
  "legal_basis": [
    "The Afghanistan (Sanctions) (EU Exit) Regulations 2020"
  ],
  "listed_on": "2001-01-25",
  "measure_details": [
    {
      "code": "asset_freeze",
      "source": "AssetFreeze"
    }
  ],
  "measures": [
    "asset_freeze"
  ],
  "names": [
    {
      "alias_strength": null,
      "language": null,
      "name": "MOHAMMAD ESSA AKHUND",
      "name_type_source": "Primary Name",
      "parts": {
        "name1": "MOHAMMAD",
        "name2": "ESSA",
        "name3": null,
        "name4": null,
        "name5": null,
        "name6": "AKHUND"
      },
      "script": "Latin",
      "type": "primary"
    }
  ],
  "nationalities": [
    "Afghanistan"
  ],
  "observed_at_ms": 1798473379377,
  "ofsi_group_id": "6955",
  "organization": null,
  "other_information": "Belongs to Nurzai tribe. Height 185cm. Review pursuant to Security Council resolution 1822 (2008) was concluded on 27 Jul. 2010. Photo available for inclusio...",
  "phone_numbers": [],
  "positions": [
    "Minister of Water, Sanitation and Electricity under the Taliban regime (1996-2001)"
  ],
  "primary_name": "MOHAMMAD ESSA AKHUND",
  "programs": [
    "The Afghanistan (Sanctions) (EU Exit) Regulations 2020"
  ],
  "publication_id": "85fdfa6ad903658679c3b660289ae4d0",
  "regime_name": "The Afghanistan (Sanctions) (EU Exit) Regulations 2020",
  "remarks": "Belongs to Nurzai tribe. Height 185cm. Review pursuant to Security Council resolution 1822 (2008) was concluded on 27 Jul. 2010. Photo available for inclusio...",
  "retrieved_at": "2026-12-28T15:56:19Z",
  "sanctions_imposed": [
    "Asset freeze"
  ],
  "sanctions_imposed_indicators": {
    "ArmsEmbargo": false,
    "AssetFreeze": true,
    "CharteringOfShips": false,
    "ClosureOfRepresentativeOffices": false,
    "CrewServicingOfShipsAndAircraft": false,
    "Deflag": false,
    "DirectorDisqualificationSanction": false,
    "PreventionOfBusinessArrangements": false,
    "PreventionOfCharteringOfShips": false,
    "PreventionOfCharteringOfShipsAndAircraft": false,
    "ProhibitionOfPortEntry": false,
    "TargetedArmsEmbargo": false,
    "TechnicalAssistanceRelatedToAircraft": false,
    "TravelBan": true,
    "TrustServicesSanctions": false
  },
  "source_record_id": "uksl:AFG0047",
  "source_url": "https://sanctionslist.fcdo.gov.uk/docs/UK-Sanctions-List.xml",
  "titles": [
    "Mullah"
  ],
  "uk_statement_of_reasons": null,
  "un_reference": "TAi.060",
  "unique_id": "AFG0047",
  "vessel": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `unique_id` | The unique identifier assigned to the designation on the UK Sanctions List, formatted as three letters followed by four digits. |
| `entity_type` | The normalized category of the designated subject, such as person or entity. |
| `primary_name` | The official primary display name associated with the designation. |
| `names[]` | List of names and aliases associated with the record, detailing script, language, and parsed name components. |
| `identifiers[]` | Official identification documents and cross-reference numbers, such as passports, UN references, or OFSI group IDs. |
| `measures[]` | Array of normalized codes representing the active sanctions restrictions, such as asset_freeze or travel_ban. |
| `sanctions_imposed_indicators` | Object mapping specific sanction restriction types to boolean flags indicating whether they are actively imposed. |
| `listed_on` | The date the subject was designated on the sanctions list, formatted as an ISO 8601 date string (YYYY-MM-DD). |
| `birth_dates[]` | Reported birth dates for an individual, providing both raw input values and normalized ISO date strings. |
| `regime_name` | The specific legislative or regulatory program under which the sanctions were imposed. |

### Notes

- The unique_id parameter accepts standard values like AFG0001 or prefixed values like uksl:AFG0001, and input is case-insensitive.
- If the provided UniqueID is not found or has been delisted, the endpoint returns a not_found error status.
- To discover active identifiers across the entire dataset, use [sanctionslist-fcdo-gov-uk/records-list](records-list.md), or inspect updates via [sanctionslist-fcdo-gov-uk/records-changes](records-changes.md).
- Data comes from UK Sanctions List full list file and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sanctionslist-fcdo-gov-uk/records-get.json`](../../../catalog/models/sanctionslist-fcdo-gov-uk/records-get.json) · Store page: https://www.sandbase.ai/model/sanctionslist-fcdo-gov-uk/records-get
