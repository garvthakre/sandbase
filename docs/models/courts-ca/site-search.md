# California Courts Site Search API: pricing, parameters and code examples

`courts-ca/site-search` · data API · California Courts · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/california-courts.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=courts-ca%2Fsite-search#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When you do not know whether the answer is a rule, a form page or a program page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=courts-ca%2Fsite-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=courts-ca%2Fsite-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "courts-ca/site-search", "query": "discovery"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('courts-ca/site-search', {'query': 'discovery'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("courts-ca/site-search", {
  "query": "discovery"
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
	result, err := c.Run(ctx, "courts-ca/site-search", sandbase.Params{
		"query": "discovery",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/courts-ca/site-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `query` | string | yes | Query.  |

## Details

This API performs a site-wide search across courts.ca.gov and returns indexed pages including rules, news, and self-help guides. It requires a text query string and accepts an optional zero-based page number to navigate results.

### Use cases

- Locating general information and program pages when the exact document category is unknown.
- Searching for public invitations to comment and administrative announcements on judicial policy.
- Finding self-help resources across the California court system by keyword.
- Discovering related content across both rules and public notices for a specific legal topic.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/courts-ca/site-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "discovery"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Page. |
| `query` | string | Yes | Query. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "last_page": 8,
  "next_page": 1,
  "observed_at_ms": 1798473701877,
  "page": 0,
  "query": "discovery",
  "range_end": 16,
  "range_start": 1,
  "results": [
    {
      "category": "Invitations to Comment",
      "snippet": "… Civil Practice and Procedure: Separate Statements for Discovery Motions, SPR19-10 Description The Civil and Small … reflect the change in law regarding sep...",
      "title": "Civil Practice and Procedure: Separate Statements for Discovery Motions, SPR19-10",
      "url": "https://courts.ca.gov/node/29894"
    }
  ],
  "total": 143,
  "url": "https://courts.ca.gov/search?search=discovery&page=0"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of search results matching the query across courts.ca.gov. |
| `page` | Current zero-based page index. |
| `last_page` | Zero-based index of the final available page of results. |
| `next_page` | Zero-based index of the next page of results. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the search query was executed. |
| `results[].category` | Content type or section name assigned to the result, such as 'Rules of Court' or 'Invitations to Comment'. |
| `results[].title` | Display title of the matched webpage. |
| `results[].url` | Absolute URL linking to the matched page on courts.ca.gov. |
| `results[].snippet` | Text excerpt from the page showing matched keywords in context. |
| `range_start` | One-based rank of the first item included on the current page. |

### Notes

- Results are paginated with 16 items per page using a zero-based `page` parameter.
- A search query that matches no documents returns an empty `results` array and a `total` of 0.
- For dedicated legal rule text, query [courts-ca/rule](rule.md); for court forms, use [courts-ca/forms-search](forms-search.md).
- Data comes from California Courts and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/courts-ca/site-search.json`](../../../catalog/models/courts-ca/site-search.json) · Store page: https://www.sandbase.ai/model/courts-ca/site-search
