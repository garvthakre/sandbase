# gob.mx Agency Archive API: pricing, parameters and code examples

`gob-mx/list-archive` · data API · gob.mx · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gob-mx.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gob-mx%2Flist-archive#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discover content of one agency: galleries of road projects (agency sict, section galerias), press releases mentioning a keyword in a date range (section prensa with q/from/to).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gob-mx%2Flist-archive#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gob-mx%2Flist-archive#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gob-mx/list-archive", "agency": "sict", "section": "prensa"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gob-mx/list-archive', {'agency': 'sict', 'section': 'prensa'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gob-mx/list-archive", {
  "agency": "sict",
  "section": "prensa"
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
	result, err := c.Run(ctx, "gob-mx/list-archive", sandbase.Params{
		"agency": "sict",
		"section": "prensa",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gob-mx/list-archive` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Keyword filter on card titles (the archive's advanced search; works in every section). The site applies keyword and dates only together, so the program completes whatever you omit: no keyword means every title, a…  |
| `to` | string |  | Latest publication date, YYYY-MM-DD, inclusive of the whole day. Usable alone, like `from`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `from` | string |  | Earliest publication date, YYYY-MM-DD, inclusive (sent to the site as dd/mm/yyyy). Usable alone: the program supplies the keyword and end bound the site insists on. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `page` | number |  | 1-based page number, 9 cards per page. Use `next_page` from the previous output.  |
| `order` | string |  | Publication order; DESC is newest first.  |
| `agency` | string | yes | Agency slug from list_agencies (for example `sict`, `presidencia`). Pattern: ^[a-z0-9][a-z0-9_-]*$.  |
| `section` | string | yes | Archive section. `galerias` are photo galleries, `prensa` press releases.  |
| `category` | string |  | Category tag as displayed on prensa cards (for example `Comunicado`, `Comunicados`, `Boletín`).  |

## Details

This API retrieves a paginated list of archived content cards from a specified Mexican government agency on gob.mx. It requires an agency identifier and an archive section, such as press releases or photo galleries. Results can be filtered by keyword, publication date range, and category.

### Use cases

- Find recent press releases published by a specific ministry like SICT.
- Locate photo galleries documenting regional public infrastructure and transit projects.
- Track press communications matching targeted keywords across a defined date range.
- Discover content slugs to pass into detail extraction endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gob-mx/list-archive" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"agency": "sict", "section": "prensa"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `agency` | string | Yes | Agency slug from list_agencies (for example `sict`, `presidencia`). Pattern: ^[a-z0-9][a-z0-9_-]*$. |
| `category` | string | No | Category tag as displayed on prensa cards (for example `Comunicado`, `Comunicados`, `Boletín`). |
| `from` | string | No | Earliest publication date, YYYY-MM-DD, inclusive (sent to the site as dd/mm/yyyy). Usable alone: the program supplies the keyword and end bound the site insists on. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `order` | string | No | Publication order; DESC is newest first. |
| `page` | number | No | 1-based page number, 9 cards per page. Use `next_page` from the previous output. |
| `q` | string | No | Keyword filter on card titles (the archive's advanced search; works in every section). The site applies keyword and dates only together, so the program completes whatever you omit: no keyword means every title, a missing date bound is left open. |
| `section` | string | Yes | Archive section. `galerias` are photo galleries, `prensa` press releases. |
| `to` | string | No | Latest publication date, YYYY-MM-DD, inclusive of the whole day. Usable alone, like `from`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "agency": "sict",
  "count": 9,
  "has_more": true,
  "items": [
    {
      "category": "Comunicado",
      "image_alt": "Personal del Centro SICT Chiapas trabaja arduamente con tres excavadoras, un cargador frontal, una retroexcavadora y camiones de volteo",
      "image_url": "https://www.gob.mx/cms/uploads/press/main_image/326965/post_FOTO.jpeg",
      "published_at": "2026-12-27 18:00:00",
      "published_date": "2026-12-27",
      "slug": "atiende-sict-afectaciones-en-un-tramo-de-la-carretera-villahermosa-tuxtla-gutierrez",
      "title": "Atiende SICT afectaciones en un tramo de la carretera Villahermosa-Tuxtla Gutiérrez",
      "url": "https://www.gob.mx/sict/prensa/atiende-sict-afectaciones-en-un-tramo-de-la-carretera-villahermosa-tuxtla-gutierrez?idiom=es"
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798473425162,
  "order": "DESC",
  "page": 1,
  "section": "prensa",
  "source_url": "https://www.gob.mx/sict/archivo/prensa?order=DESC&page=1"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `agency` | The unique slug identifier of the government agency. |
| `count` | The number of items returned in the current page. |
| `has_more` | A boolean indicating whether additional pages of content are available. |
| `next_page` | The next 1-based page number to request, or null if on the last page. |
| `items[].slug` | The URL slug identifier used to query specific item detail endpoints. |
| `items[].title` | The headline or title of the published item. |
| `items[].category` | The classification label assigned to the item, such as Comunicado. |
| `items[].published_at` | The publication timestamp in YYYY-MM-DD HH:MM:SS format. |
| `items[].url` | The canonical URL to the item on the gob.mx website. |
| `items[].image_url` | The direct URL to the item's preview thumbnail image. |

### Notes

- Valid agency slugs can be identified using [gob-mx/list-agencies](list-agencies.md).
- Pagination uses 1-based indexing with fixed blocks of 9 items per page; pass the returned `next_page` value to advance.
- Date filters (`from` and `to`) must follow the YYYY-MM-DD format.
- The returned `items[].slug` value can be used with [gob-mx/get-press-release](get-press-release.md) or [gob-mx/get-gallery](get-gallery.md) to fetch full records.
- Data comes from gob.mx and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gob-mx/list-archive.json`](../../../catalog/models/gob-mx/list-archive.json) · Store page: https://www.sandbase.ai/model/gob-mx/list-archive
