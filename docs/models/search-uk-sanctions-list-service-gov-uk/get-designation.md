# UK Sanctions List Search Designation Details API: pricing, parameters and code examples

`search-uk-sanctions-list-service-gov-uk/get-designation` · data API · UK Sanctions List Search · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/uk-sanctions-list-search.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=search-uk-sanctions-list-service-gov-uk%2Fget-designation#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_designations, with hits[].document_key; or with a Unique ID or a pasted designation URL (https://search-uk-sanctions-list.service.gov.uk/designations/RUS3064/Entity).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=search-uk-sanctions-list-service-gov-uk%2Fget-designation#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=search-uk-sanctions-list-service-gov-uk%2Fget-designation#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "search-uk-sanctions-list-service-gov-uk/get-designation", "document_key": "RUS3064"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('search-uk-sanctions-list-service-gov-uk/get-designation', {'document_key': 'RUS3064'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("search-uk-sanctions-list-service-gov-uk/get-designation", {
  "document_key": "RUS3064"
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
	result, err := c.Run(ctx, "search-uk-sanctions-list-service-gov-uk/get-designation", sandbase.Params{
		"document_key": "RUS3064",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/search-uk-sanctions-list-service-gov-uk/get-designation` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `document_key` | string | yes | The designation's Unique ID: three letters and four digits (RUS3064, AFG0012, INU0380), case-insensitive; or its page URL on search-uk-sanctions-list.service.gov.uk.  |

## Details

This API retrieves a single record from the UK Sanctions List using its Unique ID or public designation URL. It returns details including imposed sanctions, statement of reasons, regime names, associated addresses, aliases with non-Latin scripts, and entity or individual specifics. The endpoint requires a valid designation document key or page URL.

### Use cases

- Retrieve the full UK statement of reasons and specific measures for a sanctioned entity found via search.
- Verify whether specific sanctions such as asset freezes or transport prohibitions apply to a designated party.
- Extract all official names and Cyrillic or other non-Latin script variations for entity resolution and KYC screening.
- Download official SDF report documents directly via the returned document URL.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/search-uk-sanctions-list-service-gov-uk/get-designation" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"document_key": "RUS3064"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `document_key` | string | Yes | The designation's Unique ID: three letters and four digits (RUS3064, AFG0012, INU0380), case-insensitive; or its page URL on search-uk-sanctions-list.service.gov.uk. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "addresses": [
    {
      "address_line1": "26/1, Sofiyskaya Embankment",
      "address_line2": null,
      "address_line3": null,
      "address_line4": null,
      "address_line5": null,
      "address_line6": "Moscow",
      "country": "Russia",
      "email_address": null,
      "phone_number": "+7 (499) 517-88-99",
      "postal_code": "115035",
      "website": "https://rosneft.com/"
    }
  ],
  "alternative_uk_statement_of_reasons": null,
  "date_designated": "2025-10-15",
  "designation_source": "UK",
  "document_key": "RUS3064",
  "document_url": "https://search-uk-sanctions-list.service.gov.uk/api/report/sdf/RUS3064",
  "email_address": null,
  "entities": [],
  "entity_type": "Entity",
  "individuals": [],
  "last_updated": "2025-10-15",
  "names": [
    {
      "alias_strength": null,
      "full_name": "PJSC Rosneft Oil Company",
      "name1": null,
      "name2": null,
      "name3": null,
      "name4": null,
      "name5": null,
      "name6": "PJSC Rosneft Oil Company",
      "name_non_latin_script": "ПАО НК РОСНЕФТЬ",
      "name_type": "Primary Name",
      "non_latin_script_language": "Russian",
      "non_latin_script_type": "Cyrillic",
      "titles": null
    }
  ],
  "observed_at_ms": 1798473574551,
  "ofsi_group_id": "17169",
  "other_information": "Transport sanctions: Where transport sanctions apply, a ship owned, controlled, chartered or operated by a designated person is prohibited from entering a po...",
  "phone_number": null,
  "reason_for_publishing_alternative_statement_of_reasons": null,
  "regime": "The Russia (Sanctions) (EU Exit) Regulations 2019",
  "sanctions_imposed": {
    "alternative_sanctions": "Transport sanctions: see \"Other information\"",
    "measures": [
      {
        "applies": false,
        "measure": "ArmsEmbargo"
      }
    ],
    "summary": "Asset freeze, Director Disqualification Sanction, Transport sanctions: see \"Other information\", Trust Services Sanctions"
  },
  "ships": [],
  "uk_statement_of_reasons": "PJSC Rosneft Oil Company (hereafter ROSNEFT) is an involved person under the Russia (Sanctions) (EU Exit) Regulations 2019 based on the following grounds: 1)...",
  "un_reference_number": null,
  "url": "https://search-uk-sanctions-list.service.gov.uk/designations/RUS3064/Entity",
  "website": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `document_key` | The unique identifier assigned to the designation, consisting of three letters and four digits (e.g., RUS3064). |
| `regime` | The legal sanctions regime or regulation under which the designation was made. |
| `date_designated` | The date when the designation first took effect, formatted as YYYY-MM-DD. |
| `uk_statement_of_reasons` | The official text explaining the grounds and justification for the UK government's designation. |
| `sanctions_imposed.summary` | A comma-separated text summary of all active sanctions measures applied to the subject. |
| `sanctions_imposed.measures[].applies` | A boolean indicating whether the specific sanction measure (e.g., AssetFreeze) is actively enforced. |
| `names[].name_non_latin_script` | The name or alias rendered in its original non-Latin script, such as Cyrillic. |
| `addresses[].country` | The country associated with the designated subject's registered or known address. |
| `document_url` | The direct URL to download the designation's machine-readable report file. |

### Notes

- The `document_key` parameter accepts case-insensitive IDs (e.g., RUS3064) as well as full designation URLs from search-uk-sanctions-list.service.gov.uk.
- You can look up document keys matching specific names or criteria using [search-uk-sanctions-list-service-gov-uk/search-designations](search-designations.md).
- Depending on the `entity_type` (Entity, Individual, or Ship), corresponding sub-arrays like `entities`, `individuals`, or `ships` may be empty if not applicable.
- Data comes from UK Sanctions List Search and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/search-uk-sanctions-list-service-gov-uk/get-designation.json`](../../../catalog/models/search-uk-sanctions-list-service-gov-uk/get-designation.json) · Store page: https://www.sandbase.ai/model/search-uk-sanctions-list-service-gov-uk/get-designation
