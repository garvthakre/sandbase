# Gov.pl Portal Search API: pricing, parameters and code examples

`gov-pl/search` · data API · Gov.pl · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gov-pl.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gov-pl%2Fsearch#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding Polish government services, legal guides, or ministry announcements by keyword.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gov-pl%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gov-pl%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gov-pl/search", "query": "paszport"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gov-pl/search', {'query': 'paszport'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gov-pl/search", {
  "query": "paszport"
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
	result, err := c.Run(ctx, "gov-pl/search", sandbase.Params{
		"query": "paszport",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gov-pl/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (default 1).  |
| `size` | number |  | Number of results per page (default 10, max 50).  |
| `query` | string | yes | Search keywords (Polish or English, e.g. 'paszport', 'podatki', 'PESEL').  |
| `continuation` | string |  | Opaque page cursor from a previous call.  |

## Details

This API searches Poland's central government portal (gov.pl) for official citizen guides, public administration procedures, and ministry notices. It takes a search keyword query in Polish or English and returns matching article titles, URLs, and publication metadata. Requests can be filtered by page number, continuation cursor, and page size.

### Use cases

- Locating official procedures and requirements for citizen services such as passport and PESEL applications.
- Finding regulatory announcements and tax filing guidelines issued by Polish ministries.
- Searching business registration steps and legal requirements for foreign or local entrepreneurs in Poland.
- Retrieving gov.pl document paths and URLs to pass downstream to content extraction services.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gov-pl/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "paszport"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque page cursor from a previous call. |
| `page` | number | No | 1-based page number (default 1). |
| `query` | string | Yes | Search keywords (Polish or English, e.g. 'paszport', 'podatki', 'PESEL'). |
| `size` | number | No | Number of results per page (default 10, max 50). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": "2",
  "has_more": true,
  "items": [
    {
      "intro": null,
      "path": "/web/gov/uzyskaj-paszport-dla-dziecka",
      "publish_date": "2019-09-27T12:16:32.736Z",
      "title": "Uzyskaj paszport dla dziecka",
      "unit": "gov",
      "url": "https://www.gov.pl/web/gov/uzyskaj-paszport-dla-dziecka"
    }
  ],
  "page": 1,
  "query": "paszport",
  "size": 10,
  "source_url": "https://www.gov.pl/api/data/search?query=paszport&page=1&size=10",
  "total_count": 1962
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | Total number of search results matching the query. |
| `has_more` | Boolean indicating whether additional result pages exist. |
| `continuation` | Opaque cursor string to pass into subsequent calls for the next page of results. |
| `items[].title` | The official title or headline of the government service or article. |
| `items[].url` | The canonical web URL for the resource on gov.pl. |
| `items[].path` | The relative URL path of the resource on the gov.pl portal. |
| `items[].publish_date` | The date and time the item was published, formatted as an ISO 8601 UTC timestamp. |
| `items[].unit` | The administrative unit or department slug that published the resource. |
| `items[].intro` | Introductory summary text for the search result, or null if no excerpt is provided. |

### Notes

- Pagination is 1-based using the `page` parameter, or sequentially using the `continuation` cursor token provided in the response.
- The default page size is 10 items, and the maximum allowed `size` per request is 50.
- You can use the resulting `path` with [gov-pl/get-page](get-page.md) to retrieve the full body content of an article or service guide.
- Data comes from Gov.pl and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gov-pl/search.json`](../../../catalog/models/gov-pl/search.json) · Store page: https://www.sandbase.ai/model/gov-pl/search
