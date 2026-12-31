# Szukaj w Archiwach Reference Code Lookup API: pricing, parameters and code examples

`szukajwarchiwach-gov-pl/find-by-reference` · data API · Szukaj w Archiwach · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/szukaj-w-archiwach.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=szukajwarchiwach-gov-pl%2Ffind-by-reference#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Turning a citation such as 39/1/0/4/18512 or 11/739/0 into the unit_id or fonds_id that unit, fonds and list_units take.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=szukajwarchiwach-gov-pl%2Ffind-by-reference#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=szukajwarchiwach-gov-pl%2Ffind-by-reference#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "szukajwarchiwach-gov-pl/find-by-reference", "reference": "39/1/0/4/18512"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('szukajwarchiwach-gov-pl/find-by-reference', {'reference': '39/1/0/4/18512'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("szukajwarchiwach-gov-pl/find-by-reference", {
  "reference": "39/1/0/4/18512"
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
	result, err := c.Run(ctx, "szukajwarchiwach-gov-pl/find-by-reference", sandbase.Params{
		"reference": "39/1/0/4/18512",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/szukajwarchiwach-gov-pl/find-by-reference` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `reference` | string | yes | Complete, as the archives report it: archive/fonds/subfonds for a fonds (11/739/0), then series and unit (39/1/0/4/18512). A series left blank is a dash: 38/425/0/-/6.  |

## Details

This API resolves a complete Polish archival reference signature (sygnatura) into its exact record entity. It returns metadata including titles, dates, holding archive, description, scan count, and internal entity IDs for matching fonds, series, units, or objects. The only required input is the full reference string.

### Use cases

- Convert citation references from academic literature directly into internal unit or fonds IDs.
- Verify whether a specific archival signature exists in the central registry before running deeper queries.
- Retrieve the scan count and preview thumbnail for an archival unit using its physical signature.
- Obtain the primary `unit_id` needed to request full unit metadata via the unit API.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/szukajwarchiwach-gov-pl/find-by-reference" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"reference": "39/1/0/4/18512"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `reference` | string | Yes | Complete, as the archives report it: archive/fonds/subfonds for a fonds (11/739/0), then series and unit (39/1/0/4/18512). A series left blank is a dash: 38/425/0/-/6. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "matches": [
    {
      "act_type": null,
      "archive": "Archiwum Państwowe w Łodzi",
      "dates": "1912",
      "denomination": null,
      "description": "Plany instalacji nowych obiektów. Obecnie ul. Targowa 18",
      "description_cut": false,
      "fonds_id": null,
      "index_terms": [
        "Łódź ul. Targowa 18"
      ],
      "kind": "unit",
      "object_id": null,
      "reference": "39/1/0/4/18512",
      "scan_count": 15,
      "series_id": null,
      "thumbnail_url": "https://photos.szukajwarchiwach.gov.pl/99d62fede8f43f1b613b1d16c31eeb129474ee9733c2a1a397843b26cb03b5da_mid",
      "title": "[Projekty budowy nowych obiektów na nieruchomości gazowni miejskiej pod numerem 34 przy ulicy Targowej w mieście Łodzi]",
      "unit_id": 10118645,
      "url": "https://www.szukajwarchiwach.gov.pl/jednostka/-/jednostka/10118645"
    }
  ],
  "observed_at_ms": 1798473275783,
  "reference": "39/1/0/4/18512"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `matches` | List of archival records matching the supplied reference string. |
| `matches[].kind` | The classification level of the archival record, such as "unit", "fonds", or "series". |
| `matches[].reference` | The complete archival signature as cataloged by the holding institution. |
| `matches[].archive` | Name of the state archive institution holding the physical material. |
| `matches[].title` | Official title or description of the archival record. |
| `matches[].dates` | Creation year or date span associated with the record as a string. |
| `matches[].scan_count` | Number of digitized document images available for the record. |
| `matches[].unit_id` | Internal integer identifier for the unit, populated when the matched entity is a unit. |
| `matches[].thumbnail_url` | URL pointing to an image preview scan of the item, or null if unindexed. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the lookup was performed. |

### Notes

- References must be exact and fully qualified (e.g., `archive/fonds/subfonds` or `archive/fonds/subfonds/series/unit`); omitted series must be represented by a dash (`-`).
- Fuzzy matching and partial strings are not supported; use [szukajwarchiwach-gov-pl/list-units](list-units.md) with `reference_contains` to search by partial references.
- Returned internal IDs can be passed directly to [szukajwarchiwach-gov-pl/unit](unit.md) or [szukajwarchiwach-gov-pl/fonds](fonds.md) for detailed item payloads.
- Data comes from Szukaj w Archiwach and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/szukajwarchiwach-gov-pl/find-by-reference.json`](../../../catalog/models/szukajwarchiwach-gov-pl/find-by-reference.json) · Store page: https://www.sandbase.ai/model/szukajwarchiwach-gov-pl/find-by-reference
