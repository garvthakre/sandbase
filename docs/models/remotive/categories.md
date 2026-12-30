# Remotive remote jobs Categories API: pricing, parameters and code examples

`remotive/categories` · data API · Remotive remote jobs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/remotive-remote-jobs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=remotive%2Fcategories#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

To find the category names and slugs search_jobs accepts.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=remotive%2Fcategories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=remotive%2Fcategories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "remotive/categories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('remotive/categories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("remotive/categories", {});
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
	result, err := c.Run(ctx, "remotive/categories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/remotive/categories` with the body above minus `model`.

## Details

This API returns the full list of available remote job categories, including their unique identifiers, display names, and URL slugs. It requires no request parameters and returns all categories in a single payload. You can use the returned slugs or names to filter job listings in search queries.

### Use cases

- Populating category dropdown menus and filter lists in job board user interfaces.
- Looking up valid category slugs to query [remotive/search-jobs](search-jobs.md).
- Mapping external job classifications against standard Remotive category titles.
- Caching and syncing the list of supported remote employment sectors.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/remotive/categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": {
    "notice": "Jobs come from Remotive (https://remotive.com) through its public API. Remotive's terms require linking each job back to its Remotive url and naming Remotive...",
    "source": "Remotive",
    "url": "https://remotive.com"
  },
  "categories": [
    {
      "id": 19,
      "name": "Software Development",
      "slug": "software-development"
    }
  ],
  "count": 30,
  "observed_at_ms": 1798441356045,
  "source_url": "https://remotive.com/api/remote-jobs/categories"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `categories[].id` | Unique integer identifier for the job category. |
| `categories[].name` | Human-readable display title of the category. |
| `categories[].slug` | Hyphenated, URL-friendly string identifying the category for use in search queries. |
| `count` | Total number of categories returned in the response array. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the category data was fetched. |
| `source_url` | The origin URL from which the category list was retrieved. |
| `attribution.notice` | Text outlining the mandatory attribution and backlinking requirements for using Remotive data. |

### Notes

- This endpoint accepts no input parameters and returns the complete set of categories in one request.
- Results are not paginated; all available categories are delivered inside the categories array.
- Use the values from `categories[].slug` or `categories[].name` as the category filter when calling [remotive/search-jobs](search-jobs.md).
- Data comes from Remotive remote jobs and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/remotive/categories.json`](../../../catalog/models/remotive/categories.json) · Store page: https://www.sandbase.ai/model/remotive/categories
