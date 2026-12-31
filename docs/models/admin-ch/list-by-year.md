# Fedlex Legislation by Year API: pricing, parameters and code examples

`admin-ch/list-by-year` · data API · Fedlex · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fedlex.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=admin-ch%2Flist-by-year#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

List Swiss federal acts and ordinances enacted in a target year. Retrieve titles, official identifiers, force status, and publication links by language.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=admin-ch%2Flist-by-year#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=admin-ch%2Flist-by-year#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "admin-ch/list-by-year", "year": 1848}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('admin-ch/list-by-year', {'year': 1848})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("admin-ch/list-by-year", {
  "year": 1848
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
	result, err := c.Run(ctx, "admin-ch/list-by-year", sandbase.Params{
		"year": 1848,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/admin-ch/list-by-year` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number | yes | Document year (e.g. 2024).  |
| `limit` | number |  | Maximum items per page (default 20, max 100).  |
| `offset` | number |  | Zero-based result offset (default 0).  |
| `language` | string |  | Title language code: de (default), fr, it, en, or rm.  |
| `continuation` | string |  | Opaque offset cursor from a previous page.  |

## Details

The Fedlex List by Year API returns consolidated Swiss federal acts and ordinances enacted in a specified calendar year, ordered newest document date first. It requires a target document year and accepts optional parameters for language selection, page limits, and pagination offsets. Results include titles, official identifiers, force status, and links to Fedlex publication pages.

### Use cases

- Retrieve all Swiss federal statutes and ordinances enacted during a specific historical or current year.
- Monitor legislative output changes over time in a preferred official language such as German, French, or English.
- Collect Swiss Systematic Compilation (SR) numbers and ELI identifiers for bulk legislative indexing.
- Determine which legal acts passed in a given year remain currently in force versus repealed.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/admin-ch/list-by-year" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"year": 1848}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque offset cursor from a previous page. |
| `language` | string | No | Title language code: de (default), fr, it, en, or rm. |
| `limit` | number | No | Maximum items per page (default 20, max 100). |
| `offset` | number | No | Zero-based result offset (default 0). |
| `year` | number | Yes | Document year (e.g. 2024). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": null,
  "items": [
    {
      "date_document": "1848-11-15",
      "date_entry_in_force": "1848-11-15",
      "eli_path": "eli/cc/I/45_45_47",
      "eli_uri": "https://fedlex.data.admin.ch/eli/cc/I/45_45_47",
      "fedlex_url": "https://www.fedlex.admin.ch/eli/cc/I/45_45_47/de",
      "in_force": false,
      "sr_number": "170.31",
      "title": "Dekret der Bundesversammlung vom 15. November 1848 betreffend den von den obersten Behörden zu leistenden Amtseid",
      "title_short": null
    }
  ],
  "language": "de",
  "limit": 20,
  "offset": 0,
  "source_url": "https://fedlex.data.admin.ch/sparqlendpoint",
  "year": 1848
}
```

### Response fields

| Field | Meaning |
|---|---|
| `continuation` | An opaque string cursor used to fetch the subsequent page of results, or null when no further pages exist. |
| `items[].date_document` | The formal document enactment date formatted as YYYY-MM-DD. |
| `items[].date_entry_in_force` | The date the act or ordinance entered into force formatted as YYYY-MM-DD. |
| `items[].eli_uri` | The canonical European Legislation Identifier (ELI) URI for the legal document. |
| `items[].fedlex_url` | The direct web URL to the document's publication page on the official Fedlex platform. |
| `items[].in_force` | A boolean indicating whether the legal document is currently active (true) or repealed (false). |
| `items[].sr_number` | The classified Systematic Compilation of Swiss Law (Systematische Rechtssammlung) number. |
| `items[].title` | The full official title of the legal act in the requested language. |
| `year` | The four-digit calendar year filtered by the query. |

### Notes

- Results can be paged using either the numeric 'offset' parameter or the opaque 'continuation' token returned in the response.
- Page size is controlled by 'limit', which defaults to 20 items and allows a maximum of 100.
- Document titles can be requested in German ('de', default), French ('fr'), Italian ('it'), Romansh ('rm'), or English ('en').
- To look up the detailed text of an identified act, use [admin-ch/get-legislation](get-legislation.md), or use [admin-ch/search-legislation](search-legislation.md) for full-text queries.
- Data comes from Fedlex and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/admin-ch/list-by-year.json`](../../../catalog/models/admin-ch/list-by-year.json) · Store page: https://www.sandbase.ai/model/admin-ch/list-by-year
