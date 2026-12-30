# Platforma Zakupowa Search Proceedings API: pricing, parameters and code examples

`platformazakupowa-pl/search-proceedings` · data API · Platforma Zakupowa · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/platforma-zakupowa.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=platformazakupowa-pl%2Fsearch-proceedings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Browse or keyword-search proceedings that are currently open on platformazakupowa.pl itself (freshest state); ended proceedings are only in search_tenders with active=false.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=platformazakupowa-pl%2Fsearch-proceedings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=platformazakupowa-pl%2Fsearch-proceedings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "platformazakupowa-pl/search-proceedings"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('platformazakupowa-pl/search-proceedings', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("platformazakupowa-pl/search-proceedings", {});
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
	result, err := c.Run(ctx, "platformazakupowa-pl/search-proceedings", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/platformazakupowa-pl/search-proceedings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `limit` | number |  | Rows per page; the site offers 30, 50 or 100.  |
| `query` | string |  | Full-text query over title, reference number and buyer name.  |

## Details

This API retrieves paginated listings of currently open public procurement proceedings from platformazakupowa.pl. It accepts optional parameters for search keywords, page number, and the number of results per page. Each response provides high-level metadata, the total count of active proceedings, and a list of matching records.

### Use cases

- Monitor live procurement notices published by Polish public sector organizations.
- Search for open public contracts matching specific keywords or reference codes.
- Track upcoming proposal submission deadlines for active tenders.
- Retrieve proceeding IDs to fetch full details using downstream endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/platformazakupowa-pl/search-proceedings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Rows per page; the site offers 30, 50 or 100. |
| `page` | number | No | Page. |
| `query` | string | No | Full-text query over title, reference number and buyer name. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country": "PL",
  "last_page": 96,
  "limit": 30,
  "next_page": 2,
  "observed_at_ms": 1798437987378,
  "open_count": 2864,
  "page": 1,
  "proceedings": [
    {
      "buyer_name": "Gmina Miasto Świdnica",
      "encrypted": false,
      "id": 1431253,
      "logo_url": "https://platformazakupowa.pl/uploads/media/logo_646230a0b430f.jpeg",
      "offers_deadline": "2026-12-28 07:20:00",
      "title": "46/2026 Dostawa internetu do szkoły",
      "url": "https://platformazakupowa.pl/transakcja/1431253"
    }
  ],
  "query": null,
  "source_url": "https://platformazakupowa.pl/all?page=1&limit=30",
  "timezone": "Europe/Warsaw"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `open_count` | The total number of currently open proceedings available across the platform. |
| `page` | The current page number returned in the response. |
| `last_page` | The final page number available based on the total results and chosen limit. |
| `next_page` | The page number for the subsequent page of results, or null if on the last page. |
| `proceedings[].id` | The unique numeric identifier for the procurement proceeding. |
| `proceedings[].title` | The official title and reference number of the proceeding. |
| `proceedings[].buyer_name` | The name of the purchasing authority or contracting institution. |
| `proceedings[].offers_deadline` | The submission deadline for bids, formatted as YYYY-MM-DD HH:MM:SS in the Europe/Warsaw timezone. |
| `proceedings[].encrypted` | A boolean indicating whether the bidding process requires encrypted offer submissions. |
| `proceedings[].url` | The direct web URL to the proceeding page on platformazakupowa.pl. |

### Notes

- Results include only open proceedings; to search concluded or inactive tenders, use [platformazakupowa-pl/search-tenders](search-tenders.md).
- The 'limit' parameter supports values of 30, 50, or 100 rows per page.
- Full details for any item can be retrieved via [platformazakupowa-pl/get-proceeding](get-proceeding.md) using the returned 'id'.
- Data comes from Platforma Zakupowa and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/platformazakupowa-pl/search-proceedings.json`](../../../catalog/models/platformazakupowa-pl/search-proceedings.json) · Store page: https://www.sandbase.ai/model/platformazakupowa-pl/search-proceedings
