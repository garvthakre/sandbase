# Szukaj w Archiwach Unit API: pricing, parameters and code examples

`szukajwarchiwach-gov-pl/unit` · data API · Szukaj w Archiwach · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/szukaj-w-archiwach.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=szukajwarchiwach-gov-pl%2Funit#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Getting the scan list and image links of a file or register, or its full metadata.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=szukajwarchiwach-gov-pl%2Funit#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=szukajwarchiwach-gov-pl%2Funit#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "szukajwarchiwach-gov-pl/unit", "unit_id": 10118645}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('szukajwarchiwach-gov-pl/unit', {'unit_id': 10118645})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("szukajwarchiwach-gov-pl/unit", {
  "unit_id": 10118645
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
	result, err := c.Run(ctx, "szukajwarchiwach-gov-pl/unit", sandbase.Params{
		"unit_id": 10118645,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/szukajwarchiwach-gov-pl/unit` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A unit or object page on szukajwarchiwach.gov.pl, e.g. https://www.szukajwarchiwach.gov.pl/jednostka/-/jednostka/10118645. Give url or unit_id, not both.  |
| `page` | number |  | Page of scans, from 1. A page past the end is an error.  |
| `unit_id` | number |  | The number in the unit page's address, e.g. 10118645; not the archival reference.  |
| `object_id` | number |  | With unit_id: also read this object of the unit.  |
| `page_size` | number |  | Scans per page, default 200.  |

## Details

This API retrieves complete archival metadata and scan image links for a single archival unit (jednostka) from Szukaj w Archiwach. It requires either the numeric unit ID or the unit's direct page URL, with optional parameters for pagination and specific object details. Responses include reference codes, dates, hosting archive information, index terms, and image URLs in three resolutions.

### Use cases

- Retrieve the full list of digitized document scans and image download links for an archival unit.
- Inspect archival metadata including physical condition, page counts, creation dates, and original languages.
- Fetch detailed descriptions of discrete objects and plans cataloged within a larger archival folder.
- Verify copyright statements and usage rights before publishing or reusing archival scan images.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/szukajwarchiwach-gov-pl/unit" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"unit_id": 10118645}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `object_id` | number | No | With unit_id: also read this object of the unit. |
| `page` | number | No | Page of scans, from 1. A page past the end is an error. |
| `page_size` | number | No | Scans per page, default 200. |
| `unit_id` | number | No | The number in the unit page's address, e.g. 10118645; not the archival reference. |
| `url` | string | No | A unit or object page on szukajwarchiwach.gov.pl, e.g. https://www.szukajwarchiwach.gov.pl/jednostka/-/jednostka/10118645. Give url or unit_id, not both. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "archive": {
    "name": "Archiwum Państwowe w Łodzi",
    "url": "https://www.szukajwarchiwach.gov.pl/web/archiwum-panstwowe-w-lodzi"
  },
  "dates": "1912 - 1912",
  "description": "Plany instalacji nowych obiektów. Obecnie ul. Targowa 18",
  "details": [
    {
      "label": "Data/Okres powstania",
      "value": "1912"
    }
  ],
  "fonds": {
    "fonds_id": 24406,
    "name": "Rząd Gubernialny Piotrkowski",
    "url": "https://www.szukajwarchiwach.gov.pl/zespol/-/zespol/24406"
  },
  "former_reference": null,
  "index_terms": [
    "Łódź ul. Targowa 18"
  ],
  "languages": [
    "rosyjski"
  ],
  "next_page": null,
  "object": null,
  "objects": [
    {
      "dates": "1912",
      "object_id": 586396,
      "reference": "39/1/0/4/18512/1",
      "title": "Ispolnitel’nyj plan˝ nadstrojki vodonapornoj bašni na Gazovom˝ zavodě po ul[ice] Torgovoj v˝ gor[ode] Lodzi",
      "url": "https://www.szukajwarchiwach.gov.pl/jednostka/-/jednostka/10118645/obiekty/586396"
    }
  ],
  "observed_at_ms": 1798476618214,
  "page": 1,
  "page_size": 200,
  "reference": "39/1/0/4/18512",
  "rights": {
    "label": null,
    "statement": null
  },
  "scans": [
    {
      "image_url": "https://photos.szukajwarchiwach.gov.pl/dbcafeb3552d95d4fe813cb0aa28bfc7dc96d6985ab7cd1e04ff53b52cf9b515_max",
      "number": 1,
      "preview_url": "https://photos.szukajwarchiwach.gov.pl/dbcafeb3552d95d4fe813cb0aa28bfc7dc96d6985ab7cd1e04ff53b52cf9b515_mid",
      "scan_id": 48690852,
      "thumbnail_url": "https://photos.szukajwarchiwach.gov.pl/dbcafeb3552d95d4fe813cb0aa28bfc7dc96d6985ab7cd1e04ff53b52cf9b515_min"
    }
  ],
  "title": "[Projekty budowy nowych obiektów na nieruchomości gazowni miejskiej pod numerem 34 przy ulicy Targowej w mieście Łodzi]",
  "total_count": 15,
  "unit_id": 10118645,
  "unit_type": "Dokumentacja techniczna",
  "url": "https://www.szukajwarchiwach.gov.pl/jednostka/-/jednostka/10118645",
  "user_tags": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `unit_id` | The numeric internal identifier for the archival unit on the platform. |
| `reference` | The official archival reference code identifying the unit within the archive hierarchy. |
| `title` | The title or catalog name describing the archival unit. |
| `archive.name` | The official name of the state archive or institution holding the physical records. |
| `fonds.fonds_id` | The numeric identifier of the archival collection (fonds) containing this unit. |
| `details[].label` | The descriptor name for an archival attribute, such as physical state, page count, or creation period. |
| `details[].value` | The recorded text value corresponding to the archival attribute label. |
| `objects[].object_id` | The unique numeric identifier for an individual item or sub-record cataloged inside the unit. |
| `scans[].image_url` | Direct URL to the full-size image file of the archival scan. |
| `scans[].number` | The 1-based sequential position of the scan within the unit. |

### Notes

- Provide either `unit_id` or `url`, but do not pass both in the same request.
- Scans are paginated via `page` and `page_size` (up to 200 per page); requesting a `page` number beyond the total scans returns an error.
- Supplying an `object_id` alongside `unit_id` populates the top-level `object` key with that sub-item's specific description.
- To discover unit IDs from archival reference codes or broader series, use [szukajwarchiwach-gov-pl/find-by-reference](find-by-reference.md) or [szukajwarchiwach-gov-pl/list-units](list-units.md).
- Data comes from Szukaj w Archiwach and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/szukajwarchiwach-gov-pl/unit.json`](../../../catalog/models/szukajwarchiwach-gov-pl/unit.json) · Store page: https://www.sandbase.ai/model/szukajwarchiwach-gov-pl/unit
