# Sejm RP & ELI Open Data API Search Acts API: pricing, parameters and code examples

`sejm-gov-pl/search-acts` · data API · Sejm RP & ELI Open Data API · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sejm-rp-eli-open-data-api.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sejm-gov-pl%2Fsearch-acts#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding Polish statutes, regulations, or official gazette publications by keyword, year, or journal.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sejm-gov-pl%2Fsearch-acts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sejm-gov-pl%2Fsearch-acts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sejm-gov-pl/search-acts"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sejm-gov-pl/search-acts', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sejm-gov-pl/search-acts", {});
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
	result, err := c.Run(ctx, "sejm-gov-pl/search-acts", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sejm-gov-pl/search-acts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number |  | Publication year (e.g. 2024).  |
| `limit` | number |  | Maximum items per page (default 20, max 100).  |
| `title` | string |  | Optional title keyword filter.  |
| `offset` | number |  | Zero-based item offset (default 0).  |
| `in_force` | boolean |  | When true, return only acts currently in force.  |
| `publisher` | string |  | Official journal publisher code: DU (Dziennik Ustaw) or MP (Monitor Polski).  |
| `continuation` | string |  | Opaque offset cursor from a previous page.  |

## Details

This API searches Polish legal acts published in the European Legislation Identifier (ELI) Open Data registry, covering Dziennik Ustaw (DU) and Monitor Polski (MP). You can query acts using optional filters such as publisher code, publication year, title keywords, and current in-force status. It returns a paginated list of matching legal acts containing identification metadata, key legislative dates, and official document URLs.

### Use cases

- Find active Polish statutes and ministerial regulations matching specific title keywords.
- Retrieve all official legal publications issued in Dziennik Ustaw for a specific calendar year.
- Monitor newly promulgated legal acts and their upcoming entry-into-force dates.
- Check whether a specific historical or current Polish regulation remains in force.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sejm-gov-pl/search-acts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque offset cursor from a previous page. |
| `in_force` | boolean | No | When true, return only acts currently in force. |
| `limit` | number | No | Maximum items per page (default 20, max 100). |
| `offset` | number | No | Zero-based item offset (default 0). |
| `publisher` | string | No | Official journal publisher code: DU (Dziennik Ustaw) or MP (Monitor Polski). |
| `title` | string | No | Optional title keyword filter. |
| `year` | number | No | Publication year (e.g. 2024). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": "20",
  "items": [
    {
      "act_type": "Rozporządzenie",
      "address": "WDU20260001779",
      "announcement_date": "2026-12-15",
      "change_date": "2026-12-28T10:55:31",
      "display_address": "Dz.U. 2026 poz. 1779",
      "eli": "DU/2026/1779",
      "entry_into_force": "2026-12-24",
      "in_force": "IN_FORCE",
      "pos": 1779,
      "promulgation": "2026-12-23",
      "publisher": "DU",
      "source_url": "https://api.sejm.gov.pl/eli/acts/DU/2026/1779",
      "status": "obowiązujący",
      "text_html": false,
      "text_pdf": true,
      "title": "Rozporządzenie Ministra Infrastruktury z dnia 15 grudnia 2026 r. w sprawie świadectw operatora urządzeń radiowych w służbie radiokomunikacyjnej morskiej i że...",
      "year": 2026
    }
  ],
  "limit": 20,
  "offset": 0,
  "source_url": "https://api.sejm.gov.pl/eli/acts/search?limit=20&offset=0",
  "total_count": 165363
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].eli` | European Legislation Identifier for the act formatted as publisher/year/position. |
| `items[].title` | Full official title of the legal act in Polish. |
| `items[].act_type` | Classification or legal form of the document, such as Rozporządzenie (regulation) or Ustawa (statute). |
| `items[].publisher` | Official gazette code, either DU for Dziennik Ustaw or MP for Monitor Polski. |
| `items[].display_address` | Standard legal citation string showing journal name, year, and position number. |
| `items[].entry_into_force` | Date the act takes legal effect, formatted as YYYY-MM-DD. |
| `items[].in_force` | Current legal validity state of the act, such as IN_FORCE. |
| `items[].source_url` | Direct URL to the underlying official Sejm API resource for the specific act. |
| `continuation` | Opaque cursor token to pass into subsequent requests to fetch the next page of results. |
| `total_count` | Total number of legal acts matching the search parameters across all pages. |

### Notes

- Pagination is controlled using `limit` (default 20, max 100) along with either `offset` or the returned `continuation` cursor token.
- The `publisher` filter accepts only official journal codes: `DU` (Dziennik Ustaw) or `MP` (Monitor Polski).
- To retrieve the full text and detailed metadata for an act found via search, use the returned ELI path with [sejm-gov-pl/get-act](get-act.md).
- Data comes from Sejm RP & ELI Open Data API and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sejm-gov-pl/search-acts.json`](../../../catalog/models/sejm-gov-pl/search-acts.json) · Store page: https://www.sandbase.ai/model/sejm-gov-pl/search-acts
