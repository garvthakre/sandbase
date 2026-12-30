# UK Sanctions List full list file Records Changes API: pricing, parameters and code examples

`sanctionslist-fcdo-gov-uk/records-changes` · data API · UK Sanctions List full list file · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/uk-sanctions-list-full-list-file.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sanctionslist-fcdo-gov-uk%2Frecords-changes#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Incremental refresh after a known date; pair it with a snapshot diff for delistings.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sanctionslist-fcdo-gov-uk%2Frecords-changes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sanctionslist-fcdo-gov-uk%2Frecords-changes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sanctionslist-fcdo-gov-uk/records-changes", "since": "2026-10-01"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sanctionslist-fcdo-gov-uk/records-changes', {'since': '2026-10-01'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sanctionslist-fcdo-gov-uk/records-changes", {
  "since": "2026-10-01"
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
	result, err := c.Run(ctx, "sanctionslist-fcdo-gov-uk/records-changes", sandbase.Params{
		"since": "2026-10-01",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sanctionslist-fcdo-gov-uk/records-changes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `since` | string | yes | Calendar day, inclusive, as YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `cursor` | string |  | Cursor.  |
| `page_size` | number |  | Page size.  |

## Details

This endpoint returns UK Sanctions List designations that have been added or amended on or after a specified date, along with the publisher's official change history notes. It accepts an inclusive start date formatted as YYYY-MM-DD and supports cursor-based pagination. Because delisted records are omitted from the source file without explicit removal markers, identifying removals requires comparing full snapshots.

### Use cases

- Perform incremental updates of local sanctions databases by fetching records modified since the last sync.
- Review official GOV.UK change notes to identify specific sanctions regime adjustments and amendments.
- Audit recent updates to high-risk individuals or entities subject to UK asset freezes and travel bans.
- Monitor specific identifier changes, such as newly added diplomatic passports or updated OFSI group IDs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sanctionslist-fcdo-gov-uk/records-changes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"since": "2026-10-01"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | Cursor. |
| `page_size` | number | No | Page size. |
| `since` | string | Yes | Calendar day, inclusive, as YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "change_notes": [
    {
      "note": "Made 1 variation under the Democratic Republic of the Congo sanctions regime.",
      "public_timestamp": "2026-12-23T16:32:16Z"
    }
  ],
  "date_generated": "23/12/2026",
  "govuk": {
    "api_url": "https://www.gov.uk/api/content/government/publications/the-uk-sanctions-list",
    "change_history_count": 512,
    "content_id": "0f379d0c-0a9c-4ac4-918c-5248e1facb85",
    "first_published_at": "2020-07-06T00:00:00+01:00",
    "latest_change": {
      "note": "Made 1 variation under the Democratic Republic of the Congo sanctions regime.",
      "public_timestamp": "2026-12-23T16:32:16Z"
    },
    "page_url": "https://www.gov.uk/government/publications/the-uk-sanctions-list",
    "public_updated_at": "2026-12-23T16:32:16+00:00",
    "title": "The UK Sanctions List",
    "updated_at": "2026-12-23T16:32:17+00:00"
  },
  "next_cursor": "v1:85fdfa6ad903658679c3b660289ae4d0:100:7c75ac251380c41a",
  "observed_at_ms": 1798473379023,
  "offset": 0,
  "page_size": 100,
  "publication_id": "85fdfa6ad903658679c3b660289ae4d0",
  "records": [
    {
      "addresses": [
        {
          "country": "Afghanistan",
          "full": "Darul Aman, Kabul, Afghanistan",
          "lines": [
            "Darul Aman"
          ],
          "postal_code": null
        }
      ],
      "birth_dates": [
        {
          "iso": "1968",
          "value": "dd/mm/1968"
        }
      ],
      "birth_places": [
        {
          "country": "Afghanistan",
          "town": "Zurmat District, Paktia Province"
        }
      ],
      "date_designated": "31/01/2001",
      "designation_source": "UN",
      "designation_sources": [
        "UN"
      ],
      "email_addresses": [],
      "entity_type": "person",
      "entity_type_source": "Individual",
      "genders": [],
      "identifiers": [
        {
          "issuing_country": null,
          "notes": "Afghanistan diplomatic passport number D0009720, issued on 12 Oct. 2021 issued in Kabul, Afghanistan, expires 12 Oct. 2026 (Name in Latin script: ABDUL LATIF...",
          "scheme": "passport",
          "value": "D0009720"
        }
      ],
      "last_updated": "2026-10-30",
      "last_updated_source": "30/10/2026",
      "legal_basis": [
        "The Afghanistan (Sanctions) (EU Exit) Regulations 2020"
      ],
      "listed_on": "2001-01-31",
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
          "name": "ABDUL LATIF MANSUR",
          "name_type_source": "Primary Name",
          "parts": {
            "name1": "ABDUL",
            "name2": "LATIF",
            "name3": null,
            "name4": null,
            "name5": null,
            "name6": "MANSUR"
          },
          "script": "Latin",
          "type": "primary"
        }
      ],
      "nationalities": [
        "Afghanistan"
      ],
      "ofsi_group_id": "7270",
      "organization": null,
      "other_information": "Taliban Shadow Governor for Logar Province as of late 2012. Belongs to Sahak tribe (Ghilzai). Height 170cm . Review pursuant to Security Council resolution 1...",
      "phone_numbers": [],
      "positions": [
        "Minister of Agriculture under the previous Taliban regime  (1996-2001)"
      ],
      "primary_name": "ABDUL LATIF MANSUR",
      "programs": [
        "The Afghanistan (Sanctions) (EU Exit) Regulations 2020"
      ],
      "publication_id": "85fdfa6ad903658679c3b660289ae4d0",
      "regime_name": "The Afghanistan (Sanctions) (EU Exit) Regulations 2020",
      "remarks": "Taliban Shadow Governor for Logar Province as of late 2012. Belongs to Sahak tribe (Ghilzai). Height 170cm . Review pursuant to Security Council resolution 1...",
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
        "TravelBan": true,
        "TrustServicesSanctions": false
      },
      "source_record_id": "uksl:AFG0011",
      "source_url": "https://sanctionslist.fcdo.gov.uk/docs/UK-Sanctions-List.xml",
      "titles": [
        "Maulavi"
      ],
      "uk_statement_of_reasons": null,
      "un_reference": "TAi.007",
      "unique_id": "AFG0011",
      "vessel": null,
      "websites": []
    }
  ],
  "retrieved_at": "2026-12-28T15:56:18Z",
  "returned": 100,
  "since": "2026-10-01",
  "source_url": "https://sanctionslist.fcdo.gov.uk/docs/UK-Sanctions-List.xml",
  "total_matches": 197,
  "total_records": 6478
}
```

### Response fields

| Field | Meaning |
|---|---|
| `change_notes[].note` | Text description of the amendment, revocation, or variation made under a specific sanctions regime. |
| `change_notes[].public_timestamp` | ISO 8601 UTC timestamp indicating when the GOV.UK change note was published. |
| `next_cursor` | Opaque string token used in subsequent requests to retrieve the next page of results. |
| `records[].unique_id` | Unique identifier assigned to the designated entity on the UK Sanctions List, such as AFG0011. |
| `records[].primary_name` | Primary legal or registered name of the sanctioned individual or organization. |
| `records[].last_updated` | Date the designation was last updated in the source file, formatted as YYYY-MM-DD. |
| `records[].sanctions_imposed_indicators` | Object mapping specific sanction types, such as AssetFreeze and TravelBan, to boolean status flags. |
| `records[].identifiers[].scheme` | Type or category of the identity document or reference code, such as passport or ofsi_group_id. |
| `govuk.change_history_count` | Total count of historical change log entries published on the official GOV.UK publication page. |

### Notes

- The `since` parameter requires an inclusive calendar date in `YYYY-MM-DD` format.
- Pagination is controlled using `page_size` and the ETag-pinned `cursor` string from `next_cursor`.
- Because removed entities leave no delisting flags in the source data, detect deletions by comparing against full extracts from [sanctionslist-fcdo-gov-uk/records-list](records-list.md).
- Data comes from UK Sanctions List full list file and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sanctionslist-fcdo-gov-uk/records-changes.json`](../../../catalog/models/sanctionslist-fcdo-gov-uk/records-changes.json) · Store page: https://www.sandbase.ai/model/sanctionslist-fcdo-gov-uk/records-changes
