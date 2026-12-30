# Federal Student Aid Search Pages API: pricing, parameters and code examples

`studentaid/search-pages` · data API · Federal Student Aid · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/federal-student-aid.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=studentaid%2Fsearch-pages#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Find studentaid.gov page paths, URLs, and modification dates. Filter official sitemap records by keyword query, path section, and result limit.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=studentaid%2Fsearch-pages#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=studentaid%2Fsearch-pages#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "studentaid/search-pages"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('studentaid/search-pages', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("studentaid/search-pages", {});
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
	result, err := c.Run(ctx, "studentaid/search-pages", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/studentaid/search-pages` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum URLs to return (1-100).  |
| `query` | string |  | Optional case-insensitive URL/path keyword filter.  |
| `section` | string |  | Optional path prefix filter (e.g. data-center, understand-aid, manage-loans, help-center).  |

## Details

The Federal Student Aid Search Pages API queries the official studentaid.gov sitemap to return page paths, full URLs, and modification dates. It accepts optional filters for path prefix sections, keywords, and result limits. Use this endpoint to locate exact page paths across the site.

### Use cases

- Find relevant page paths within specific sections like 'data-center' or 'help-center'.
- Locate exact paths before retrieving page contents using the [studentaid/get-page](get-page.md) API.
- Search studentaid.gov documentation and articles by keyword.
- Monitor page modification dates to identify recently updated aid resources.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/studentaid/search-pages" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum URLs to return (1-100). |
| `query` | string | No | Optional case-insensitive URL/path keyword filter. |
| `section` | string | No | Optional path prefix filter (e.g. data-center, understand-aid, manage-loans, help-center). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "lastmod": "2020-09-25",
      "path": "es/help/fsa-id",
      "url": "https://studentaid.gov/es/help/fsa-id"
    }
  ],
  "total": 25
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items` | List of matching studentaid.gov sitemap pages. |
| `items[].lastmod` | The last modification date of the page in YYYY-MM-DD format. |
| `items[].path` | The relative URL path of the page on studentaid.gov without a leading slash. |
| `items[].url` | The complete, fully qualified HTTPS URL for the page. |
| `total` | The number of items returned in the response. |

### Notes

- The `limit` parameter accepts integers from 1 to 100.
- The `query` parameter performs a case-insensitive keyword search against the page path and URL.
- Common values for `section` include 'data-center', 'understand-aid', 'manage-loans', and 'help-center'.
- You can take the discovered `items[].path` values and fetch their full content using [studentaid/get-page](get-page.md).
- Data comes from Federal Student Aid and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/studentaid/search-pages.json`](../../../catalog/models/studentaid/search-pages.json) · Store page: https://www.sandbase.ai/model/studentaid/search-pages
