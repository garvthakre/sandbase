# Apple Developer Documentation List Technologies API: pricing, parameters and code examples

`developer-apple/list-technologies` · data API · Apple Developer Documentation · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/apple-developer-documentation.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=developer-apple%2Flist-technologies#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List Apple frameworks, developer tools, and module paths with abstracts and supported languages using group, query, limit, and cursor parameters.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=developer-apple%2Flist-technologies#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=developer-apple%2Flist-technologies#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "developer-apple/list-technologies", "query": "Parental Controls"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('developer-apple/list-technologies', {'query': 'Parental Controls'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("developer-apple/list-technologies", {
  "query": "Parental Controls"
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
	result, err := c.Run(ctx, "developer-apple/list-technologies", sandbase.Params{
		"query": "Parental Controls",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/developer-apple/list-technologies` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `group` | string |  | Exact group name as the catalog states it, e.g. `App Services`.  |
| `limit` | number |  | Limit.  |
| `query` | string |  | Case-insensitive substring matched against title and tags, e.g. `screen time`.  |
| `cursor` | string |  | `next_cursor` from the previous page.  |

## Details

This API returns the catalog of Apple frameworks, developer tools, and documentation collections with their module paths, categories, supported languages, and abstracts. It accepts optional filters for exact group names, keyword search strings across titles and tags, and pagination controls.

### Use cases

- Discover available frameworks and tools for a specific domain such as Parental Controls or Screen Time.
- Retrieve module path identifiers required to inspect symbols or documentation pages.
- List all Apple technologies categorized under a specific group like App Services or Developer Tools.
- Inspect supported programming languages and metadata tags for documented technologies.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/developer-apple/list-technologies" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Parental Controls"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | `next_cursor` from the previous page. |
| `group` | string | No | Exact group name as the catalog states it, e.g. `App Services`. |
| `limit` | number | No | Limit. |
| `query` | string | No | Case-insensitive substring matched against title and tags, e.g. `screen time`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "catalog_total": 410,
  "groups": [
    "App Frameworks"
  ],
  "next_cursor": null,
  "observed_at_ms": 1798442305594,
  "offset": 0,
  "source_url": "https://developer.apple.com/tutorials/data/documentation/technologies.json",
  "technologies": [
    {
      "abstract": "Monitor device activity with your app extension while maintaining privacy.",
      "group": "App Services",
      "kind": "symbol",
      "languages": [
        "swift"
      ],
      "path": "deviceactivity",
      "role": "collection",
      "tags": [
        "App Services"
      ],
      "title": "Device Activity",
      "url": "https://developer.apple.com/documentation/deviceactivity"
    }
  ],
  "total": 4
}
```

### Response fields

| Field | Meaning |
|---|---|
| `catalog_total` | The total number of documented technologies available across the entire catalog. |
| `total` | The number of technologies matching the current filter criteria. |
| `groups[]` | Top-level category names present in the catalog, such as App Frameworks or Developer Tools. |
| `next_cursor` | Opaque pagination cursor for the next page, or null if there are no more results. |
| `technologies[].title` | The official display name of the framework or tool. |
| `technologies[].path` | URL path segment and module identifier for the technology. |
| `technologies[].group` | The category group to which this technology belongs. |
| `technologies[].languages[]` | Programming languages supported by the documentation, such as swift. |
| `technologies[].tags[]` | Topic keywords and categorization labels applied to the technology. |
| `technologies[].abstract` | A short summary describing what the framework or tool does. |

### Notes

- The query parameter performs a case-insensitive substring match across both technology titles and tags.
- The group parameter requires an exact name match against catalog categories, such as App Services.
- Pagination is handled by passing the returned next_cursor value into the cursor parameter on subsequent requests.
- Use the returned technologies[].path values with [developer-apple/list-symbols](list-symbols.md) and [developer-apple/get-documentation](get-documentation.md).
- Data comes from Apple Developer Documentation and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/developer-apple/list-technologies.json`](../../../catalog/models/developer-apple/list-technologies.json) · Store page: https://www.sandbase.ai/model/developer-apple/list-technologies
