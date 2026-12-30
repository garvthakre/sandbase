# UN Security Council Consolidated Records Get API: pricing, parameters and code examples

`scsanctions-un/records-get` · data API · UN Security Council Consolidated · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/un-security-council-consolidated.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=scsanctions-un%2Frecords-get#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look up one UN-listed party by its UN reference number (the key shared with EU, UK and Japan records of UN-derived listings) or DATAID.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=scsanctions-un%2Frecords-get#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=scsanctions-un%2Frecords-get#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "scsanctions-un/records-get", "reference_number": "QDi.001"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('scsanctions-un/records-get', {'reference_number': 'QDi.001'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("scsanctions-un/records-get", {
  "reference_number": "QDi.001"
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
	result, err := c.Run(ctx, "scsanctions-un/records-get", sandbase.Params{
		"reference_number": "QDi.001",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/scsanctions-un/records-get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lang` | string |  | Language edition of the list: en (default), fr, ar, ru, sp (Spanish), ch (Chinese). The router's own codes; es and zh are not accepted upstream. Reference numbers and DATAIDs are the same in every edition, the…  |
| `dataid` | string |  | Numeric DATAID, e.g. 113219. Pattern: ^[0-9]+$.  |
| `reference_number` | string |  | Permanent reference number, e.g. QDi.001 (prefix = regime, i = individual, e = entity).  |

## Details

This API retrieves a single sanctioned individual or entity record from the current UN Security Council Consolidated List. Requests require either a permanent UN reference number (such as `QDi.001`) or a numeric `dataid`. The response includes the full sanctions record alongside publication metadata that identifies the source list snapshot.

### Use cases

- Fetch sanctions details for an individual or entity using a UN permanent reference number shared across EU, UK, or Japanese sanctions lists.
- Retrieve the full sanctions profile and aliases of an entry using its internal numeric DATAID.
- Inspect the imposed sanctions measures, legal bases, and committee regimes associated with a specific listing.
- Verify whether a specific UN listing exists in a translated language edition of the consolidated list.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/scsanctions-un/records-get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"reference_number": "QDi.001"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dataid` | string | No | Numeric DATAID, e.g. 113219. Pattern: ^[0-9]+$. |
| `lang` | string | No | Language edition of the list: en (default), fr, ar, ru, sp (Spanish), ch (Chinese). The router's own codes; es and zh are not accepted upstream. Reference numbers and DATAIDs are the same in every edition, the publication id is not. |
| `reference_number` | string | No | Permanent reference number, e.g. QDi.001 (prefix = regime, i = individual, e = entity). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "content_md5": "SyHmCC57RP7TSYysoqc1mQ==",
  "etag": "0x8DF63ACABC8DD58",
  "file_size": 2186710,
  "file_url": "https://scsanctions.un.org/resources/xml/en/consolidated.xml",
  "lang": "en",
  "last_modified": "Sun, 27 Dec 2026 00:02:17 GMT",
  "observed_at_ms": 1798476753302,
  "publication_id": "sha256:8cc9ddd24f36509e69840870cb15b6e6aeea407b5ca3eeae42f1e829bff3d606",
  "published_at": "2026-12-27T00:00:07.723Z",
  "record": {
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
    "retrieved_at": "2026-12-28T16:52:33Z",
    "source_record_id": "un:QDi.001",
    "source_url": "https://scsanctions.un.org/resources/xml/en/consolidated.xml",
    "titles": [],
    "un_reference": "QDi.001",
    "version_num": "1"
  },
  "retrieved_at": "2026-12-28T16:52:33Z"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `publication_id` | SHA-256 hash identifying the specific publication snapshot of the UN Consolidated List from which the record was extracted. |
| `record.dataid` | Internal numeric identifier assigned to the record by the UN Security Council. |
| `record.un_reference` | Permanent UN reference number indicating the regime and subject type (e.g., 'i' for individual, 'e' for entity). |
| `record.entity_type` | Category of the listed party, such as 'person' or 'entity'. |
| `record.measures[]` | Specific sanctions measures applied to the entry, such as 'asset_freeze', 'travel_ban', or 'arms_embargo'. |
| `record.names[].name` | Full name or alias string for the listed party. |
| `record.names[].script` | Four-letter ISO 15924 script code for the name, such as 'Latn' or 'Arab'. |
| `record.birth_dates[].date` | Date of birth recorded for the individual in YYYY-MM-DD format. |
| `record.legal_basis[]` | UN Security Council resolutions providing the legal authority for the listing. |
| `record.regime.committee` | Full name of the UN Sanctions Committee responsible for managing the sanctions regime. |

### Notes

- You must provide exactly one lookup key: either `reference_number` (case-insensitive) or `dataid`.
- The `lang` parameter accepts router codes `en` (default), `fr`, `ar`, `ru`, `sp` (Spanish), and `ch` (Chinese); standard codes like `es` and `zh` are not supported.
- If the requested identifier does not exist in the current list snapshot, the API returns a not found response.
- To search for records by name or query parameters rather than exact IDs, use [scsanctions-un/search](search.md) or browse entries with [scsanctions-un/records-list](records-list.md).
- Data comes from UN Security Council Consolidated and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/scsanctions-un/records-get.json`](../../../catalog/models/scsanctions-un/records-get.json) · Store page: https://www.sandbase.ai/model/scsanctions-un/records-get
