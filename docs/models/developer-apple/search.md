# Apple Developer Documentation Topic Search API: pricing, parameters and code examples

`developer-apple/search` · data API · Apple Developer Documentation · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/apple-developer-documentation.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=developer-apple%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find the documentation path of a framework, symbol, entitlement or article by name or topic before calling `get_documentation`, or find WWDC sessions and sample code about a topic.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=developer-apple%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=developer-apple%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "developer-apple/search", "query": "familycontrols"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('developer-apple/search', {'query': 'familycontrols'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("developer-apple/search", {
  "query": "familycontrols"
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
	result, err := c.Run(ctx, "developer-apple/search", sandbase.Params{
		"query": "familycontrols",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/developer-apple/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Free-text query, e.g. `FamilyActivityPicker` or `screen time entitlement`.  |
| `category` | string |  | Optional filter, the same values the search page's tabs return (`filterCategory`). Omit for all content.  |

## Details

This API searches Apple developer content, returning ranked search results and quick-search suggestions including documentation symbols, articles, web pages, and WWDC sessions. It requires a free-text query string and accepts an optional category filter to narrow the search scope.

### Use cases

- Look up the documentation path of a framework, symbol, or entitlement before retrieving details with get-documentation.
- Find articles and setup guides for specific capabilities like Screen Time or Family Controls.
- Search for WWDC video sessions and sample code covering a specific Apple framework.
- Retrieve quick-search keyword suggestions and related symbols for an API name.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/developer-apple/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "familycontrols"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Optional filter, the same values the search page's tabs return (`filterCategory`). Omit for all content. |
| `query` | string | Yes | Free-text query, e.g. `FamilyActivityPicker` or `screen time entitlement`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": null,
  "observed_at_ms": 1798442357494,
  "query": "familycontrols",
  "result_count": 36,
  "results": [
    {
      "availability": "iOS 15.0+ | iPadOS 15.0+ | Mac Catalyst 15.0+",
      "description": "Authorize your app to provide parental controls on a device.",
      "excerpt": "It shows an arrow from a Family Sharing logo Important You must add the Family Controls capability to your app before you call the `requestAuthorization(for:...",
      "hierarchy": "Family Controls",
      "kind": "collection",
      "origin": "documentation",
      "path": "familycontrols",
      "session": null,
      "title": "Family Controls",
      "url": "https://developer.apple.com/documentation/familycontrols"
    }
  ],
  "source_url": "https://developer.apple.com/search/?q=familycontrols",
  "suggestions": [
    {
      "availability": "iOS 15.0+ | iPadOS 15.0+ | Mac Catalyst 15.0+",
      "description": "Authorize your app to provide parental controls on a device.",
      "excerpt": null,
      "hierarchy": "Family Controls",
      "kind": "collection",
      "origin": "documentation",
      "path": "familycontrols",
      "session": null,
      "title": "Family Controls",
      "url": "https://developer.apple.com/documentation/familycontrols"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `query` | The search query string submitted in the request. |
| `result_count` | The total number of matches found for the query. |
| `results[].title` | The display headline or title of the matched item. |
| `results[].kind` | The item type classification, such as collection, article, or symbol. |
| `results[].path` | The relative documentation path that identifies the resource. |
| `results[].url` | The full HTTPS URL to the resource on developer.apple.com. |
| `results[].availability` | The platform and OS version availability string, separated by pipe characters. |
| `results[].origin` | The upstream content section the result originated from, such as documentation. |
| `suggestions[].path` | The relative documentation path for quick-search suggestion items. |

### Notes

- The API does not support pagination and returns a single relevance-ranked window of approximately 20 results.
- The category parameter is a soft upstream filter; inspect results[].origin to confirm the content source of each hit.
- Pass the value from results[].path into [developer-apple/get-documentation](get-documentation.md) to load the complete documentation node.
- Data comes from Apple Developer Documentation and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/developer-apple/search.json`](../../../catalog/models/developer-apple/search.json) · Store page: https://www.sandbase.ai/model/developer-apple/search
