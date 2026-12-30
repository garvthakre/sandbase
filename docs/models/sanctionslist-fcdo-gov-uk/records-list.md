# UK Sanctions List full list file Records List API: pricing, parameters and code examples

`sanctionslist-fcdo-gov-uk/records-list` · data API · UK Sanctions List full list file · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/uk-sanctions-list-full-list-file.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sanctionslist-fcdo-gov-uk%2Frecords-list#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Full-list collection into a downstream table; one page at a time, never pages in parallel (the host's AWS WAF rate rule is about 10 requests per 10 minutes per exit IP).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sanctionslist-fcdo-gov-uk%2Frecords-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sanctionslist-fcdo-gov-uk%2Frecords-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sanctionslist-fcdo-gov-uk/records-list"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sanctionslist-fcdo-gov-uk/records-list', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sanctionslist-fcdo-gov-uk/records-list", {});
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
	result, err := c.Run(ctx, "sanctionslist-fcdo-gov-uk/records-list", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sanctionslist-fcdo-gov-uk/records-list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cursor` | string |  | next_cursor from the previous page; carries the pinned publication id, the offset and a fingerprint of the filters.  |
| `regime` | string |  | Case-insensitive substring of RegimeName, e.g. Russia, Afghanistan, Global Human Rights.  |
| `page_size` | number |  | Records per page (default 100).  |
| `entity_type` | string |  | Individual -> person, Entity -> organization, Ship -> vessel.  |
| `designation_source` | string |  | Records designated by the UK or by the UN; records marked UK\|UN match either.  |

## Details

This API retrieves paginated records from the official UK Sanctions List. It allows filtering entries by regime, entity type, and designation source (UK or UN). Requests support cursor-based pagination pinned to a specific publication file.

### Use cases

- Ingesting the complete current UK Sanctions List into a local compliance database.
- Extracting all sanctioned individuals or entities tied to a specific regime such as Russia or Afghanistan.
- Filtering designated organizations subject specifically to UN or UK asset freezes.
- Auditing aliases, identification numbers, and physical addresses associated with sanctioned targets.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sanctionslist-fcdo-gov-uk/records-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | next_cursor from the previous page; carries the pinned publication id, the offset and a fingerprint of the filters. |
| `designation_source` | string | No | Records designated by the UK or by the UN; records marked UK/UN match either. |
| `entity_type` | string | No | Individual -> person, Entity -> organization, Ship -> vessel. |
| `page_size` | number | No | Records per page (default 100). |
| `regime` | string | No | Case-insensitive substring of RegimeName, e.g. Russia, Afghanistan, Global Human Rights. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "date_generated": "23/12/2026",
  "next_cursor": "v1:85fdfa6ad903658679c3b660289ae4d0:100:a773606ee9deb64a",
  "observed_at_ms": 1798473378989,
  "offset": 0,
  "page_size": 100,
  "publication_id": "85fdfa6ad903658679c3b660289ae4d0",
  "records": [
    {
      "addresses": [
        {
          "country": "Afghanistan",
          "full": "Ansari Market, 2nd Floor, Nimroz Province, Afghanistan",
          "lines": [
            "Ansari Market, 2nd Floor"
          ],
          "postal_code": null
        }
      ],
      "birth_dates": [],
      "birth_places": [],
      "date_designated": "29/06/2012",
      "designation_source": "UN",
      "designation_sources": [
        "UN"
      ],
      "email_addresses": [
        "helmand_exchange_msp@yahoo.com"
      ],
      "entity_type": "organization",
      "entity_type_source": "Entity",
      "genders": [],
      "identifiers": [
        {
          "issuing_country": null,
          "notes": "legacy OFSI Consolidated List Group ID",
          "scheme": "ofsi_group_id",
          "value": "12703"
        }
      ],
      "last_updated": "2026-08-04",
      "last_updated_source": "04/08/2026",
      "legal_basis": [
        "The Afghanistan (Sanctions) (EU Exit) Regulations 2020"
      ],
      "listed_on": "2012-06-29",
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
          "name": "HAJI KHAIRULLAH HAJI SATTAR MONEY EXCHANGE",
          "name_type_source": "Primary Name",
          "parts": {
            "name1": null,
            "name2": null,
            "name3": null,
            "name4": null,
            "name5": null,
            "name6": "HAJI KHAIRULLAH HAJI SATTAR MONEY EXCHANGE"
          },
          "script": "Latin",
          "type": "primary"
        }
      ],
      "nationalities": [],
      "ofsi_group_id": "12703",
      "organization": {
        "business_registration_numbers": [],
        "parent_companies": [],
        "subsidiaries": [],
        "types": []
      },
      "other_information": "Afghan Money Service Provider License Number: 044. Haji Khairullah Haji Sattar Money Exchange was used by Taliban leadership to transfer money to Taliban com...",
      "phone_numbers": [
        "-103495"
      ],
      "positions": [],
      "primary_name": "HAJI KHAIRULLAH HAJI SATTAR MONEY EXCHANGE",
      "programs": [
        "The Afghanistan (Sanctions) (EU Exit) Regulations 2020"
      ],
      "publication_id": "85fdfa6ad903658679c3b660289ae4d0",
      "regime_name": "The Afghanistan (Sanctions) (EU Exit) Regulations 2020",
      "remarks": "Afghan Money Service Provider License Number: 044. Haji Khairullah Haji Sattar Money Exchange was used by Taliban leadership to transfer money to Taliban com...",
      "retrieved_at": "2026-12-28T15:56:18Z",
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
        "TravelBan": false,
        "TrustServicesSanctions": false
      },
      "source_record_id": "uksl:AFG0001",
      "source_url": "https://sanctionslist.fcdo.gov.uk/docs/UK-Sanctions-List.xml",
      "titles": [],
      "uk_statement_of_reasons": null,
      "un_reference": "TAe.010",
      "unique_id": "AFG0001",
      "vessel": null,
      "websites": []
    }
  ],
  "retrieved_at": "2026-12-28T15:56:18Z",
  "returned": 100,
  "source_url": "https://sanctionslist.fcdo.gov.uk/docs/UK-Sanctions-List.xml",
  "total_matches": 6478,
  "total_records": 6478
}
```

### Response fields

| Field | Meaning |
|---|---|
| `publication_id` | The unique hash or ETag identifier representing the specific version of the published sanctions file. |
| `next_cursor` | Opaque pagination string containing the publication ID, offset, and filter fingerprint to supply in the next request. |
| `records[].unique_id` | The primary alphanumeric reference code assigned to the designated entity by the UK sanctions authority. |
| `records[].primary_name` | The official primary legal or individual name of the designated target. |
| `records[].entity_type` | The normalized classification of the target, mapped to values such as 'person', 'organization', or 'vessel'. |
| `records[].designation_source` | The designating authority for the sanction, such as 'UK' or 'UN'. |
| `records[].measures[]` | List of normalized sanctions measures applied to the target, such as 'asset_freeze'. |
| `records[].names[].type` | Categorization of the name entry, indicating whether it is 'primary' or an 'alias'. |
| `records[].addresses[].full` | Complete formatted street address, city, and country string for the entity. |
| `records[].identifiers[].scheme` | The registration or reference scheme for the identifier, such as 'ofsi_group_id' or 'un_reference'. |

### Notes

- Requests must be made sequentially one page at a time rather than in parallel to stay within the host rate limit of roughly 10 requests per 10 minutes per exit IP.
- If the underlying sanctions file updates during pagination, subsequent page calls using an older cursor will return an `invalid_input` error with code `publication_changed`, requiring a restart from the first page.
- To track incremental updates instead of reading the entire list, use [sanctionslist-fcdo-gov-uk/records-changes](records-changes.md), or check current source availability using [sanctionslist-fcdo-gov-uk/source-status](source-status.md).
- Data comes from UK Sanctions List full list file and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sanctionslist-fcdo-gov-uk/records-list.json`](../../../catalog/models/sanctionslist-fcdo-gov-uk/records-list.json) · Store page: https://www.sandbase.ai/model/sanctionslist-fcdo-gov-uk/records-list
