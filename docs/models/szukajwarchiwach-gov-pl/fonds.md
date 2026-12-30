# Szukaj w Archiwach Fonds API: pricing, parameters and code examples

`szukajwarchiwach-gov-pl/fonds` · data API · Szukaj w Archiwach · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/szukaj-w-archiwach.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=szukajwarchiwach-gov-pl%2Ffonds#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Understanding a collection before going through it, and getting its series ids.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=szukajwarchiwach-gov-pl%2Ffonds#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=szukajwarchiwach-gov-pl%2Ffonds#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "szukajwarchiwach-gov-pl/fonds", "fonds_id": 95482}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('szukajwarchiwach-gov-pl/fonds', {'fonds_id': 95482})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("szukajwarchiwach-gov-pl/fonds", {
  "fonds_id": 95482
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
	result, err := c.Run(ctx, "szukajwarchiwach-gov-pl/fonds", sandbase.Params{
		"fonds_id": 95482,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/szukajwarchiwach-gov-pl/fonds` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A fonds page on szukajwarchiwach.gov.pl, e.g. https://www.szukajwarchiwach.gov.pl/zespol/-/zespol/95482. Give url or fonds_id, not both.  |
| `fonds_id` | number |  | The number in the fonds page's address, e.g. 95482; not the archival reference.  |

## Details

This API retrieves detailed metadata for a single archival fonds (zespół) from Szukaj w Archiwach. It returns administrative data, content summaries, creator history, language information, access conditions, unit and scan counts, and the list of component series. Requests require either a numerical `fonds_id` or a valid page `url`.

### Use cases

- Evaluating the scope, date range, and contents of an archival fonds before requesting records.
- Extracting series IDs to browse sub-series or query units in subsequent requests.
- Checking total scan counts and access conditions to determine digitization availability.
- Reviewing the creator's administrative history and former names to verify provenance.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/szukajwarchiwach-gov-pl/fonds" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"fonds_id": 95482}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `fonds_id` | number | No | The number in the fonds page's address, e.g. 95482; not the archival reference. |
| `url` | string | No | A fonds page on szukajwarchiwach.gov.pl, e.g. https://www.szukajwarchiwach.gov.pl/zespol/-/zespol/95482. Give url or fonds_id, not both. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "access": "Udostępniany w całości",
  "archive": {
    "name": "Archiwum Państwowe w Kaliszu",
    "url": "https://www.szukajwarchiwach.gov.pl/web/archiwum-panstwowe-w-kaliszu"
  },
  "classification": "urzędy stanu cywilnego i akta metrykalne",
  "content": "Akta urodzeń (1826-1923, za lata 1809-1858 tylko skorowidz), akta małżeństw (1826-1923), akta zgonów (1826-1923).",
  "creator": null,
  "date_span": "1809-1923",
  "dates": "1809-1923.",
  "fonds_id": 95482,
  "foreign_name": null,
  "former_name": "Akta stanu cywilnego Parafii Ewangelicko-Augsburskiej Prażuchy, Urząd Stanu Cywilnego Prażuchy - parafia ewangelicko-augsburska, Księgi metrykalne parafii ew...",
  "history": "Obowiązek urzędowej rejestracji urodzeń, małżeństw i zgonów na ziemiach polskich wprowadził w XVI w. kościół katolicki, a po nim w XVII w. kościół ewangelick...",
  "languages": [
    "rosyjski"
  ],
  "listed_unit_count": 103,
  "name": "Akta stanu cywilnego Parafii Ewangelicko-Augsburskiej w Prażuchach",
  "observed_at_ms": 1798476610235,
  "reference": "11/739/0",
  "scan_count": 9133,
  "series": [
    {
      "dates": "1809 - 1916",
      "name": "Akta urodzeń, małżeństw, zgonów",
      "number": "1",
      "scan_count": 9133,
      "series_id": 481829,
      "url": "https://www.szukajwarchiwach.gov.pl/seria?p_p_id=Seria&p_p_lifecycle=0&_Seria_nameofjsp=jednostki&_Seria_id_serii=481829"
    }
  ],
  "url": "https://www.szukajwarchiwach.gov.pl/zespol/-/zespol/95482"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `fonds_id` | The unique numerical identifier for the fonds within the platform database. |
| `reference` | The official archival reference code assigned to the collection, such as '11/739/0'. |
| `name` | The primary official title of the archival collection. |
| `archive.name` | The name of the physical state archive or institution holding the collection. |
| `date_span` | The earliest and latest recorded years covered by records in the fonds, formatted as a year range. |
| `content` | A narrative summary describing the types of records and document types contained in the collection. |
| `languages[]` | The languages used in the documents within the fonds, such as Polish, German, or Russian. |
| `listed_unit_count` | The total number of cataloged archival units belonging to the fonds. |
| `scan_count` | The total number of digital image scans available for items in the fonds. |
| `series[].series_id` | The unique numerical identifier for a constituent series inside the collection. |

### Notes

- Provide either `fonds_id` or `url` in the request, but not both.
- The `fonds_id` is the internal portal ID from the URL path, distinct from the archival `reference` code.
- Requests for unknown or nonexistent IDs return a `not_found` error.
- To retrieve individual items belonging to the collection, query [szukajwarchiwach-gov-pl/list-units](list-units.md) using the collection's identifiers.
- Data comes from Szukaj w Archiwach and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/szukajwarchiwach-gov-pl/fonds.json`](../../../catalog/models/szukajwarchiwach-gov-pl/fonds.json) · Store page: https://www.sandbase.ai/model/szukajwarchiwach-gov-pl/fonds
