# UN Security Council Consolidated Name Screening API: pricing, parameters and code examples

`scsanctions-un/search` · data API · UN Security Council Consolidated · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/un-security-council-consolidated.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=scsanctions-un%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Screen a name against the UN Security Council Consolidated List and get reference numbers for records_get.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=scsanctions-un%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=scsanctions-un%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "scsanctions-un/search", "q": "Zidane"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('scsanctions-un/search', {'q': 'Zidane'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("scsanctions-un/search", {
  "q": "Zidane"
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
	result, err := c.Run(ctx, "scsanctions-un/search", sandbase.Params{
		"q": "Zidane",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/scsanctions-un/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string | yes | Name or name fragment (at least two characters), or a reference number / DATAID.  |
| `lang` | string |  | Language edition of the list: en (default), fr, ar, ru, sp (Spanish), ch (Chinese). The router's own codes; es and zh are not accepted upstream. Reference numbers and DATAIDs are the same in every edition, the…  |
| `limit` | number |  | Limit.  |
| `regime` | string |  | Regime filter: a UN_LIST_TYPE value (Al-Qaida, Taliban, DPRK, Iraq, DRC, Iran, Libya, Somalia, CAR, Sudan, GB, Yemen, Haiti, SouthSudan) or its scsanctions.un.org slug (al-qaida, dprk, southsudan ...),…  |
| `entity_type` | string |  | Record type filter: person (the file's INDIVIDUALS) or organization (ENTITIES).  |

## Details

This API searches the UN Security Council Consolidated Sanctions List for individuals and entities matching a query string. It accepts a search term—such as a name fragment, UN reference number, or DATAID—along with optional filters for language, entity type, and sanctions regime. Responses include match counts and structured records detailing names, aliases, applied measures, and dates.

### Use cases

- Screen individuals and organizations against UN sanctions lists using partial names or aliases.
- Look up specific sanctioned entities directly by their UN reference number or numeric DATAID.
- Find sanctions entries in native scripts by querying Arabic, Russian, or Chinese language editions.
- Retrieve reference IDs to fetch detailed records in [scsanctions-un/records-get](records-get.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/scsanctions-un/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"q": "Zidane"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `entity_type` | string | No | Record type filter: person (the file's INDIVIDUALS) or organization (ENTITIES). |
| `lang` | string | No | Language edition of the list: en (default), fr, ar, ru, sp (Spanish), ch (Chinese). The router's own codes; es and zh are not accepted upstream. Reference numbers and DATAIDs are the same in every edition, the publication id is not. |
| `limit` | number | No | Limit. |
| `q` | string | Yes | Name or name fragment (at least two characters), or a reference number / DATAID. |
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
  "limit": 20,
  "observed_at_ms": 1798473476520,
  "publication_id": "sha256:8cc9ddd24f36509e69840870cb15b6e6aeea407b5ca3eeae42f1e829bff3d606",
  "published_at": "2026-12-27T00:00:07.723Z",
  "q": "Zidane",
  "records": [
    {
      "addresses": [],
      "birth_dates": [
        {
          "date": "1963-04-11",
          "type": "EXACT"
        }
      ],
      "birth_places": [
        {
          "country": "Egypt",
          "state_province": "Monufia Governate"
        }
      ],
      "dataid": "113219",
      "derived": [
        "measures"
      ],
      "designations": [],
      "entity_type": "person",
      "identifiers": [],
      "interpol_link": "https://www.interpol.int/en/How-we-work/Notices/View-UN-Notices-Individuals#2012-312380",
      "last_reviewed": [
        "2010-06-15"
      ],
      "last_updated": [
        "2010-12-16"
      ],
      "legal_basis": [
        "S/RES/1267 (1999)"
      ],
      "list_type": "UN List",
      "listed_on": "2001-01-25",
      "measures": [
        "asset_freeze"
      ],
      "names": [
        {
          "name": "MOHAMMED SALAHALDIN ABD EL HALIM ZIDANE",
          "script": "Latn",
          "type": "primary"
        }
      ],
      "nationalities": [
        "Egypt"
      ],
      "primary_name": "MOHAMMED SALAHALDIN ABD EL HALIM ZIDANE",
      "programs": [
        "Al-Qaida"
      ],
      "publication_id": "sha256:8cc9ddd24f36509e69840870cb15b6e6aeea407b5ca3eeae42f1e829bff3d606",
      "regime": {
        "committee": "ISIL (Da'esh) and Al-Qaida Sanctions Committee (1267/1989/2253)",
        "name": "Al-Qaida",
        "slug": "al-qaida"
      },
      "remarks": "Responsible for Usama bin Laden’s (deceased) security. Hair: Dark. Eyes: Dark. Photo available for inclusion in the INTERPOL-UN Security Council Special Noti...",
      "retrieved_at": "2026-12-28T15:57:56Z",
      "source_record_id": "un:QDi.001",
      "source_url": "https://scsanctions.un.org/resources/xml/en/consolidated.xml",
      "titles": [],
      "un_reference": "QDi.001",
      "version_num": "1"
    }
  ],
  "regime": null,
  "retrieved_at": "2026-12-28T15:57:56Z",
  "total": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total count of records in the list matching the search query and active filters. |
| `records[].dataid` | Unique numeric identifier assigned to the entry by the UN Security Council. |
| `records[].un_reference` | Official UN reference code for the sanctioned individual or entity (such as QDi.001). |
| `records[].entity_type` | Type of record, designated as either person or organization. |
| `records[].primary_name` | The primary Latin-script name on file for the record. |
| `records[].names[].name` | Name string representing a primary entry or known alias, in Latin or native script. |
| `records[].names[].script` | Four-letter ISO 15924 code for the writing system used in the name string (such as Latn or Arab). |
| `records[].measures[]` | Sanction measures imposed on the target, such as asset_freeze, travel_ban, or arms_embargo. |
| `records[].birth_dates[].date` | Reported birth date for an individual, formatted as YYYY-MM-DD. |
| `records[].regime.slug` | URL-safe identifier for the UN sanctions committee or regime overseeing the designation. |

### Notes

- The query parameter `q` requires at least two characters for substring name searches, or an exact match for a UN reference number or DATAID.
- Supported `lang` values are `en` (default), `fr`, `ar`, `ru`, `sp`, and `ch`; standard ISO codes `es` and `zh` are rejected.
- The `limit` parameter controls the number of results returned (default is 20, maximum is 100); searches with zero matches return a successful response with `total` set to 0 and an empty `records` array.
- Results from this API do not constitute a formal compliance determination.
- Data comes from UN Security Council Consolidated and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/scsanctions-un/search.json`](../../../catalog/models/scsanctions-un/search.json) · Store page: https://www.sandbase.ai/model/scsanctions-un/search
