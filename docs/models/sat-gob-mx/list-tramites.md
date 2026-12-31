# SAT Mexico Tramite Catalog API: pricing, parameters and code examples

`sat-gob-mx/list-tramites` · data API · SAT Mexico · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sat-mexico.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sat-gob-mx%2Flist-tramites#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Enumerate the catalog of procedure pages (81 at recording) or resolve a slug to an entity without a keyword search.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sat-gob-mx%2Flist-tramites#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sat-gob-mx%2Flist-tramites#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sat-gob-mx/list-tramites"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sat-gob-mx/list-tramites', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sat-gob-mx/list-tramites", {});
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
	result, err := c.Run(ctx, "sat-gob-mx/list-tramites", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sat-gob-mx/list-tramites` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `page_size` | number |  | Page size.  |

## Details

This API retrieves a paginated list of all procedure and service pages (trámites) published on the official Mexican SAT portal. It returns page titles, slugs, entity identifiers, and public URLs, accepting optional page and page size parameters.

### Use cases

- Enumerate the entire catalog of official SAT procedures without performing keyword searches.
- Map SAT procedure URL slugs to their internal entity identifiers for automated routing.
- Monitor changes to published SAT procedures and their public portal URLs.
- Pre-populate local navigation menus or dropdown catalogs for Mexican tax services.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sat-gob-mx/list-tramites" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Page. |
| `page_size` | number | No | Page size. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country": "MX",
  "language": "es",
  "observed_at_ms": 1798473527282,
  "page": 1,
  "page_count": 1,
  "page_size": 100,
  "total": 81,
  "tramites": [
    {
      "entity": "3031AGSCIARFCPF",
      "id": "1",
      "page_type": "TRSTA001",
      "published": true,
      "slug": "inscripcion-y-aviso-al-rfc",
      "title": "Inscripción y avisos al Registro Federal de Contribuyentes (RFC) para Personas",
      "url": "https://www.sat.gob.mx/portal/public/tramites/inscripcion-y-aviso-al-rfc"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `country` | Two-letter ISO country code for the origin portal, always 'MX'. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the data was observed. |
| `page` | Current page number in the paginated result set. |
| `page_count` | Total number of available pages based on the selected page size. |
| `total` | Total count of procedure records available across all pages. |
| `tramites[].entity` | Internal alphanumeric identifier assigned to the procedure entity by SAT. |
| `tramites[].page_type` | Internal classification code representing the type of portal page. |
| `tramites[].slug` | URL-friendly path component that uniquely identifies the procedure page. |
| `tramites[].title` | Full public title of the procedure in Spanish. |
| `tramites[].url` | Direct canonical web URL to the procedure on the SAT portal. |

### Notes

- Pagination is configured via 'page' (defaulting to 1) and 'page_size' (up to 100).
- Use the returned 'tramites[].entity' or 'tramites[].slug' values to query detailed procedure data using [sat-gob-mx/tramite](tramite.md).
- If the total number of records exceeds the product of 'page' and 'page_size', increment 'page' to retrieve additional results.
- Data comes from SAT Mexico and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sat-gob-mx/list-tramites.json`](../../../catalog/models/sat-gob-mx/list-tramites.json) · Store page: https://www.sandbase.ai/model/sat-gob-mx/list-tramites
