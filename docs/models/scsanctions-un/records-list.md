# UN Security Council Consolidated Records List API: pricing, parameters and code examples

`scsanctions-un/records-list` · data API · UN Security Council Consolidated · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/un-security-council-consolidated.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=scsanctions-un%2Frecords-list#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Collect the whole UN consolidated list, or all records of one regime / type, as a snapshot tied to one publication.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=scsanctions-un%2Frecords-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=scsanctions-un%2Frecords-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "scsanctions-un/records-list"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('scsanctions-un/records-list', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("scsanctions-un/records-list", {});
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
	result, err := c.Run(ctx, "scsanctions-un/records-list", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/scsanctions-un/records-list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lang` | string |  | Language edition of the list: en (default), fr, ar, ru, sp (Spanish), ch (Chinese). The router's own codes; es and zh are not accepted upstream. Reference numbers and DATAIDs are the same in every edition, the…  |
| `regime` | string |  | Regime filter: a UN_LIST_TYPE value (Al-Qaida, Taliban, DPRK, Iraq, DRC, Iran, Libya, Somalia, CAR, Sudan, GB, Yemen, Haiti, SouthSudan) or its scsanctions.un.org slug (al-qaida, dprk, southsudan ...),…  |
| `page_size` | number |  | Records per page (default 100, max 200).  |
| `entity_type` | string |  | Record type filter: person (the file's INDIVIDUALS) or organization (ENTITIES).  |
| `continuation` | string |  | The cursor returned in meta.page.next_cursor of the previous page.  |

## Details

This API retrieves the full United Nations Security Council Consolidated Sanctions List for a chosen language edition, returned in published file order (individuals followed by entities). Requests can be filtered by sanctions regime and entity type, or paginated across multiple pages using continuation tokens tied to a specific list publication. If no filters are provided, the API defaults to the complete English edition.

### Use cases

- Exporting the complete UN consolidated sanctions list snapshot for offline compliance screening systems.
- Synchronizing sanctions data for a specific regime, such as DPRK or DRC, into a local database.
- Extracting only sanctioned organizations or individuals across all active UN sanctions committees.
- Tracking official changes across published list editions using publication identifiers and checksums.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/scsanctions-un/records-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | The cursor returned in meta.page.next_cursor of the previous page. |
| `entity_type` | string | No | Record type filter: person (the file's INDIVIDUALS) or organization (ENTITIES). |
| `lang` | string | No | Language edition of the list: en (default), fr, ar, ru, sp (Spanish), ch (Chinese). The router's own codes; es and zh are not accepted upstream. Reference numbers and DATAIDs are the same in every edition, the publication id is not. |
| `page_size` | number | No | Records per page (default 100, max 200). |
| `regime` | string | No | Regime filter: a UN_LIST_TYPE value (Al-Qaida, Taliban, DPRK, Iraq, DRC, Iran, Libya, Somalia, CAR, Sudan, GB, Yemen, Haiti, SouthSudan) or its scsanctions.un.org slug (al-qaida, dprk, southsudan ...), case-insensitive. Unknown values are invalid_input. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "content_md5": "SyHmCC57RP7TSYysoqc1mQ==",
  "entity_type": null,
  "etag": "0x8DF63ACABC8DD58",
  "file_size": 2186710,
  "file_url": "https://scsanctions.un.org/resources/xml/en/consolidated.xml",
  "lang": "en",
  "last_modified": "Sun, 27 Dec 2026 00:02:17 GMT",
  "observed_at_ms": 1798473476385,
  "offset": 0,
  "page_size": 100,
  "publication_id": "sha256:8cc9ddd24f36509e69840870cb15b6e6aeea407b5ca3eeae42f1e829bff3d606",
  "published_at": "2026-12-27T00:00:07.723Z",
  "records": [
    {
      "addresses": [
        {
          "country": "Rwanda",
          "note": "as of early 2016"
        }
      ],
      "birth_dates": [
        {
          "type": "EXACT",
          "year": "1971"
        }
      ],
      "birth_places": [],
      "dataid": "6907993",
      "derived": [
        "measures"
      ],
      "designations": [],
      "entity_type": "person",
      "gender": "Male",
      "identifiers": [],
      "interpol_link": "https://www.interpol.int/en/How-we-work/Notices/View-UN-Notices-Individuals#2013-16027",
      "last_reviewed": [],
      "last_updated": [
        "2016-10-13"
      ],
      "legal_basis": [
        "S/RES/1533 (2004)"
      ],
      "list_type": "UN List",
      "listed_on": "2012-12-31",
      "measures": [
        "asset_freeze"
      ],
      "names": [
        {
          "name": "ERIC BADEGE",
          "script": "Latn",
          "type": "primary"
        }
      ],
      "nationalities": [
        "Democratic Republic of the Congo"
      ],
      "primary_name": "ERIC BADEGE",
      "programs": [
        "DRC"
      ],
      "publication_id": "sha256:8cc9ddd24f36509e69840870cb15b6e6aeea407b5ca3eeae42f1e829bff3d606",
      "regime": {
        "committee": "1533 Sanctions Committee",
        "name": "DRC",
        "slug": "drc"
      },
      "remarks": "He fled to Rwanda in March 2013 and is still living there as of early 2016. INTERPOL-UN Security Council Special Notice:https://www.interpol.int/en/How-we-wo...",
      "retrieved_at": "2026-12-28T15:57:56Z",
      "source_record_id": "un:CDi.001",
      "source_url": "https://scsanctions.un.org/resources/xml/en/consolidated.xml",
      "titles": [],
      "un_reference": "CDi.001",
      "version_num": "1"
    }
  ],
  "regime": null,
  "retrieved_at": "2026-12-28T15:57:56Z",
  "total": 1008
}
```

### Response fields

| Field | Meaning |
|---|---|
| `publication_id` | The SHA-256 hash identifying the canonical publication release of the consolidated sanctions file. |
| `records[].source_record_id` | The primary identifier combining the prefix 'un:' with the UN permanent reference number (e.g., 'un:CDi.001'). |
| `records[].primary_name` | The primary full name of the listed person or organization. |
| `records[].entity_type` | The classification of the listed entry, returning either 'person' or 'organization'. |
| `records[].measures[]` | The specific sanctions measures imposed on the entry, such as 'asset_freeze' or 'travel_ban'. |
| `records[].regime.slug` | The URL-safe, lower-case identifier for the sanctions regime (e.g., 'drc'). |
| `records[].listed_on` | The date when the entity was originally added to the sanctions list, formatted as YYYY-MM-DD. |
| `records[].addresses[].country` | The country component of an address associated with the listed entry. |
| `total` | The total number of records matching the requested query filters across the full list. |

### Notes

- Pagination is state-locked: each continuation cursor pins the `publication_id`, and if a new list is published mid-pagination, the request fails with a `publication_changed` error requiring a restart from page one.
- Language selection accepts router-specific codes (`en`, `fr`, `ar`, `ru`, `sp`, `ch`), rejecting common ISO variants like `es` or `zh`.
- Filtering by a valid regime that has no entries matching the selected `entity_type` returns a 200 response with an empty `records` array and a `total` of 0.
- To check upstream file update timestamps and ETags before pulling records, use [scsanctions-un/source-status](source-status.md), or look up specific individual entries with [scsanctions-un/records-get](records-get.md).
- Data comes from UN Security Council Consolidated and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/scsanctions-un/records-list.json`](../../../catalog/models/scsanctions-un/records-list.json) · Store page: https://www.sandbase.ai/model/scsanctions-un/records-list
