# Gov.pl Ministry Directory API: pricing, parameters and code examples

`gov-pl/list-ministries` · data API · Gov.pl · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gov-pl.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gov-pl%2Flist-ministries#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering official Polish ministries, their portal slugs, and ministry URLs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gov-pl%2Flist-ministries#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gov-pl%2Flist-ministries#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gov-pl/list-ministries"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gov-pl/list-ministries', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gov-pl/list-ministries", {});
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
	result, err := c.Run(ctx, "gov-pl/list-ministries", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gov-pl/list-ministries` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Optional case-insensitive substring filter on ministry name or slug.  |

## Details

This API retrieves a directory of official Polish national ministries from the gov.pl portal, including their official names, slugs, and web addresses. It requires an optional JSON request body with a search string to filter records by name or slug.

### Use cases

- Populating a directory or dropdown of official Polish government departments in an application.
- Resolving ministry slugs needed to fetch specific department pages or documents.
- Validating and standardizing Polish ministry names against official gov.pl identifiers.
- Auditing changes in the active list of Polish national ministries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gov-pl/list-ministries" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | No | Optional case-insensitive substring filter on ministry name or slug. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "name": "Ministerstwo Aktywów Państwowych",
      "slug": "aktywa-panstwowe",
      "url": "https://www.gov.pl/web/aktywa-panstwowe"
    }
  ],
  "source_url": "https://www.gov.pl/web/gov/ministerstwa",
  "total_count": 19
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of ministry entries matching the request criteria. |
| `items[].name` | Official Polish name of the national ministry. |
| `items[].slug` | URL path identifier assigned to the ministry on gov.pl. |
| `items[].url` | Full HTTPS URL leading to the ministry's landing page on gov.pl. |
| `source_url` | HTTPS URL of the gov.pl directory page from which this list is compiled. |
| `total_count` | Total count of ministry entries returned in the response. |

### Notes

- The `query` parameter is optional and performs a case-insensitive substring search on both the `name` and `slug` fields.
- Passing an empty object `{}` returns all active ministries without filtering.
- Use the returned ministry slugs or URLs with [gov-pl/get-page](get-page.md) to fetch detailed page contents.
- Data comes from Gov.pl and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gov-pl/list-ministries.json`](../../../catalog/models/gov-pl/list-ministries.json) · Store page: https://www.sandbase.ai/model/gov-pl/list-ministries
