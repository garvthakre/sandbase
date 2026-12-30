# Szukaj w Archiwach Search Civil Registers API: pricing, parameters and code examples

`szukajwarchiwach-gov-pl/search-civil-registers` · data API · Szukaj w Archiwach · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/szukaj-w-archiwach.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=szukajwarchiwach-gov-pl%2Fsearch-civil-registers#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Finding where the birth, marriage and death records of a town or parish are kept and whether they are scanned.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=szukajwarchiwach-gov-pl%2Fsearch-civil-registers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=szukajwarchiwach-gov-pl%2Fsearch-civil-registers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "szukajwarchiwach-gov-pl/search-civil-registers", "place": "Prażuchy"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('szukajwarchiwach-gov-pl/search-civil-registers', {'place': 'Prażuchy'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("szukajwarchiwach-gov-pl/search-civil-registers", {
  "place": "Prażuchy"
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
	result, err := c.Run(ctx, "szukajwarchiwach-gov-pl/search-civil-registers", sandbase.Params{
		"place": "Prażuchy",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/szukajwarchiwach-gov-pl/search-civil-registers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Starts at 1. A page past the end is an error.  |
| `place` | string |  | Polish name of the town or village; matches names that begin with it, so Warszaw also finds Warszawice.  |
| `parish` | string |  | Words from the dedication of the parish, e.g. św. Jana.  |
| `page_size` | number |  | Rows per page, default 50.  |
| `voivodeship` | string |  | Voivodeship of 1975 to 1998 the place lay in, or the country for places abroad.  |
| `denomination` | string |  | The site's own word, e.g. mojżeszowe (Jewish), rzymskokatolickie (Roman Catholic), urząd stanu cywilnego (civil registry office).  |
| `fonds_reference` | string |  | Fonds holding the registers, three numbers, e.g. 11/739/0.  |

## Details

This API searches PRADZIAD, the Polish State Archives' catalog of historical civil and parish vital registers (births, marriages, and deaths). It accepts filters such as location, denomination, parish name, or archival reference and returns surviving register collections, their date ranges, and online scan counts. It indexes record collections and fonds, not the individual persons named within them.

### Use cases

- Locate surviving birth, marriage, and death registers for a specific town or village.
- Check whether digitized scans are available online for a parish collection before retrieving individual records.
- Identify the archival fonds ID holding vital records for a given religious denomination in a historical voivodeship.
- Filter civil and parish records by archival reference code to verify repository holdings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/szukajwarchiwach-gov-pl/search-civil-registers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"place": "Prażuchy"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `denomination` | string | No | The site's own word, e.g. mojżeszowe (Jewish), rzymskokatolickie (Roman Catholic), urząd stanu cywilnego (civil registry office). |
| `fonds_reference` | string | No | Fonds holding the registers, three numbers, e.g. 11/739/0. |
| `page` | number | No | Starts at 1. A page past the end is an error. |
| `page_size` | number | No | Rows per page, default 50. |
| `parish` | string | No | Words from the dedication of the parish, e.g. św. Jana. |
| `place` | string | No | Polish name of the town or village; matches names that begin with it, so Warszaw also finds Warszawice. |
| `voivodeship` | string | No | Voivodeship of 1975 to 1998 the place lay in, or the country for places abroad. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "next_page": null,
  "observed_at_ms": 1798476618100,
  "page": 1,
  "page_size": 50,
  "registers": [
    {
      "dates": "1809-1923",
      "denomination": "ewangelicko-augsburskie",
      "fonds_id": 95482,
      "fonds_reference": "11/739/0",
      "parish": null,
      "place": "Prażuchy",
      "scan_count": 9133,
      "url": "https://www.szukajwarchiwach.gov.pl/zespol/-/zespol/95482",
      "voivodeship": "kaliskie"
    }
  ],
  "total_count": 2
}
```

### Response fields

| Field | Meaning |
|---|---|
| `page` | The current page number of results, starting at 1. |
| `page_size` | The maximum number of register entries returned per page. |
| `total_count` | The total number of register entries matching the search parameters. |
| `registers[].fonds_id` | The integer identifier for the archival collection (fonds) containing the register. |
| `registers[].fonds_reference` | The three-part archival reference code of the fonds, formatted as repository/fonds/series. |
| `registers[].place` | The Polish name of the town, village, or locality where the records originated. |
| `registers[].denomination` | The religious denomination or record-keeping authority, such as 'ewangelicko-augsburskie' or 'rzymskokatolickie'. |
| `registers[].dates` | The date span covered by the surviving records, or null if unrecorded. |
| `registers[].scan_count` | The total number of digital image scans available online for the fonds. |
| `registers[].url` | The web URL to the fonds page on szukajwarchiwach.gov.pl. |

### Notes

- The `place` parameter performs prefix matching against Polish locality names (for example, 'Warszaw' also matches 'Warszawice').
- The `voivodeship` parameter corresponds to Poland's 1975–1998 administrative divisions or the country name for foreign locations.
- Requesting a `page` number beyond the available results causes an error.
- Once you have a `fonds_id`, use [szukajwarchiwach-gov-pl/list-units](list-units.md) to browse specific year volumes, followed by [szukajwarchiwach-gov-pl/unit](unit.md) to access individual scans.
- Data comes from Szukaj w Archiwach and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/szukajwarchiwach-gov-pl/search-civil-registers.json`](../../../catalog/models/szukajwarchiwach-gov-pl/search-civil-registers.json) · Store page: https://www.sandbase.ai/model/szukajwarchiwach-gov-pl/search-civil-registers
