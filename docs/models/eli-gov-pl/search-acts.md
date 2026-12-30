# Poland European Legislation Identifier Search Acts API: pricing, parameters and code examples

`eli-gov-pl/search-acts` · data API · Poland European Legislation Identifier · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/poland-european-legislation-identifier.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=eli-gov-pl%2Fsearch-acts#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding Polish laws, regulations, and announcements matching a topic, year, or publisher with pagination.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=eli-gov-pl%2Fsearch-acts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=eli-gov-pl%2Fsearch-acts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "eli-gov-pl/search-acts"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('eli-gov-pl/search-acts', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("eli-gov-pl/search-acts", {});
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
	result, err := c.Run(ctx, "eli-gov-pl/search-acts", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/eli-gov-pl/search-acts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number |  | Optional publication year.  |
| `limit` | number |  | Results per page (default 20, max 100).  |
| `title` | string |  | Optional title substring filter.  |
| `offset` | number |  | Zero-based result offset (default 0).  |
| `keyword` | string |  | Optional subject keyword filter.  |
| `act_type` | string |  | Optional act type filter (e.g. Ustawa, Rozporzadzenie).  |
| `publisher` | string |  | Optional publisher code (DU or MP).  |
| `continuation` | string |  | Opaque offset cursor from a previous call.  |

## Details

This API searches Polish legal acts published in Dziennik Ustaw (DU) and Monitor Polski (MP) using the European Legislation Identifier (ELI) system. It accepts filtering parameters such as publisher, publication year, act type, keyword, or title substring. It returns a paginated list of matching legal acts along with metadata, legal statuses, and direct resource links.

### Use cases

- Search for specific Polish parliamentary acts or ministerial decrees by title keywords and publication year.
- Retrieve the full list of regulations published under a specific official journal code like DU or MP.
- Monitor recently promulgated legal notices and check whether their full PDF or HTML versions are available.
- Paginate through historical legislation records dating back to 1918 to build a legal reference archive.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/eli-gov-pl/search-acts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `act_type` | string | No | Optional act type filter (e.g. Ustawa, Rozporzadzenie). |
| `continuation` | string | No | Opaque offset cursor from a previous call. |
| `keyword` | string | No | Optional subject keyword filter. |
| `limit` | number | No | Results per page (default 20, max 100). |
| `offset` | number | No | Zero-based result offset (default 0). |
| `publisher` | string | No | Optional publisher code (DU or MP). |
| `title` | string | No | Optional title substring filter. |
| `year` | number | No | Optional publication year. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": "20",
  "items": [
    {
      "act_type": "Obwieszczenie",
      "announcement_date": "2026-12-10",
      "api_url": "https://api.sejm.gov.pl/eli/acts/DU/2026/1769",
      "display_address": "Dz.U. 2026 poz. 1769",
      "eli": "DU/2026/1769",
      "entry_into_force": null,
      "has_html": false,
      "has_pdf": true,
      "in_force": "IN_FORCE",
      "pos": 1769,
      "promulgation": "2026-12-22",
      "publisher": "DU",
      "status": "obowiązujący",
      "title": "Obwieszczenie Ministra Rolnictwa i Rozwoju Wsi z dnia 10 grudnia 2026 r. w sprawie ogłoszenia jednolitego tekstu rozporządzenia Ministra Rolnictwa i Rozwoju ...",
      "web_url": "https://eli.gov.pl/eli/DU/2026/1769/ogl",
      "year": 2026
    }
  ],
  "limit": 20,
  "offset": 0,
  "source_url": "https://api.sejm.gov.pl/eli/acts/search?limit=20&offset=0",
  "total_count": 165348
}
```

### Response fields

| Field | Meaning |
|---|---|
| `continuation` | An opaque token or index used to request the next page of search results. |
| `total_count` | The total number of legal acts matching the search criteria. |
| `items[].eli` | The European Legislation Identifier path representing the publication journal, year, and item position. |
| `items[].title` | The full official title and description of the legal act. |
| `items[].act_type` | The legal classification of the document, such as Ustawa, Rozporządzenie, or Obwieszczenie. |
| `items[].promulgation` | The official promulgation date formatted as YYYY-MM-DD. |
| `items[].entry_into_force` | The date the act enters into force formatted as YYYY-MM-DD, or null if not applicable. |
| `items[].in_force` | The standard legal validity state of the act, such as IN_FORCE. |
| `items[].has_pdf` | A boolean indicating whether a PDF version of the document is available. |
| `items[].api_url` | The direct API endpoint URL to fetch the complete details for the individual act. |

### Notes

- Results support pagination via the `limit` parameter (default 20, maximum 100) and `offset`, or by passing the returned `continuation` token.
- The `publisher` parameter accepts official journal identifiers such as `DU` (Dziennik Ustaw) or `MP` (Monitor Polski); explore valid codes using [eli-gov-pl/list-publishers](list-publishers.md).
- Dates in the response follow the ISO-8601 extended format (`YYYY-MM-DD`), and individual records can be fetched in full detail using [eli-gov-pl/get-act](get-act.md).
- Data comes from Poland European Legislation Identifier and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/eli-gov-pl/search-acts.json`](../../../catalog/models/eli-gov-pl/search-acts.json) · Store page: https://www.sandbase.ai/model/eli-gov-pl/search-acts
