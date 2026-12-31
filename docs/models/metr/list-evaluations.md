# METR Evaluation Reports API: pricing, parameters and code examples

`metr/list-evaluations` · data API · METR · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/metr.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=metr%2Flist-evaluations#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering all published METR frontier model evaluation reports (such as GPT-5, Claude, o3, DeepSeek) or browsing site sections.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=metr%2Flist-evaluations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=metr%2Flist-evaluations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "metr/list-evaluations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('metr/list-evaluations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("metr/list-evaluations", {});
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
	result, err := c.Run(ctx, "metr/list-evaluations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/metr/list-evaluations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of URLs to return (default 50).  |
| `query` | string |  | Optional case-insensitive substring filter on slug or URL.  |
| `section` | string |  | Section filter (default evaluations).  |

## Details

This API lists model evaluation reports, blog posts, and documentation pages published on the METR website. It accepts optional parameters to filter by site section, search for text within slugs or URLs, and limit the maximum number of results returned.

### Use cases

- Discovering all published METR frontier AI model evaluation reports for models like Claude and GPT.
- Tracking when specific evaluation reports were last updated using their modification timestamps.
- Collecting report URLs and slugs to retrieve full text using downstream endpoints.
- Auditing available pages within specific site sections like evaluations or notes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/metr/list-evaluations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of URLs to return (default 50). |
| `query` | string | No | Optional case-insensitive substring filter on slug or URL. |
| `section` | string | No | Section filter (default evaluations). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "lastmod": "2024-08-07T00:00:00-07:00",
      "section": "evaluations",
      "slug": "gpt-4o-report",
      "url": "https://metr.org/evaluations/gpt-4o-report/"
    }
  ],
  "returned": 10,
  "section": "evaluations",
  "total": 10,
  "url": "https://metr.org/sitemap.xml"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of discovered pages matching the query criteria. |
| `items[].lastmod` | ISO 8601 timestamp with timezone offset indicating when the page was last modified. |
| `items[].section` | The site section that the page belongs to, such as 'evaluations'. |
| `items[].slug` | The URL slug identifier for the page. |
| `items[].url` | The full HTTPS URL for the published page. |
| `returned` | The number of items returned in the current response. |
| `section` | The active section filter applied to the request. |
| `total` | The total number of matching items found for the given section. |
| `url` | The source sitemap URL queried for these entries. |

### Notes

- The `section` parameter defaults to 'evaluations', and `limit` defaults to 50.
- The `query` parameter applies a case-insensitive substring match against both the item `slug` and `url`.
- Pass a retrieved report URL or slug to [metr/get-article](get-article.md) to fetch the complete report text.
- Data comes from METR and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/metr/list-evaluations.json`](../../../catalog/models/metr/list-evaluations.json) · Store page: https://www.sandbase.ai/model/metr/list-evaluations
