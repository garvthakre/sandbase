# n8n community forum List Categories API: pricing, parameters and code examples

`community-n8n/list-categories` · data API · n8n community forum · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/n8n-community-forum.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=community-n8n%2Flist-categories#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List top-level categories from the n8n community forum, including IDs, descriptions, topic counts, and activity metrics with no required inputs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=community-n8n%2Flist-categories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=community-n8n%2Flist-categories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "community-n8n/list-categories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('community-n8n/list-categories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("community-n8n/list-categories", {});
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
	result, err := c.Run(ctx, "community-n8n/list-categories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/community-n8n/list-categories` with the body above minus `model`.

## Details

This API returns the list of top-level categories from the n8n community forum, including their identifiers, descriptions, topic and post totals, and recent activity metrics. It requires no input parameters.

### Use cases

- Look up category IDs or slugs to filter queries in topic listings or search endpoints.
- Display a directory of n8n forum categories with their descriptions and community links.
- Identify subcategory relationships using the listed subcategory IDs.
- Monitor category activity levels using daily, weekly, monthly, and yearly topic volume statistics.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/community-n8n/list-categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "description": "Stay up to date on the most recent n8n updates and news.",
      "id": 11,
      "name": "Announcements",
      "post_count": 2467,
      "read_restricted": false,
      "slug": "announcements",
      "subcategory_ids": [],
      "topic_count": 208,
      "topics_day": 0,
      "topics_month": 14,
      "topics_week": 1,
      "topics_year": 50,
      "url": "https://community.n8n.io/c/announcements/11"
    }
  ],
  "count": 17,
  "observed_at_ms": 1798438016396,
  "source_url": "https://community.n8n.io/categories.json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of categories returned in the response. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the category data was fetched. |
| `categories[].id` | The unique integer identifier of the forum category. |
| `categories[].name` | The display name of the category. |
| `categories[].slug` | The URL-friendly text identifier for the category. |
| `categories[].description` | A short summary explaining the purpose and scope of the category. |
| `categories[].topic_count` | The lifetime number of topics created under this category. |
| `categories[].post_count` | The lifetime number of posts published within this category. |
| `categories[].subcategory_ids` | An array of integer IDs representing subcategories nested under this category. |
| `categories[].url` | The full web URL to the category's page on the n8n community forum. |

### Notes

- This endpoint accepts an empty JSON object `{}` and takes no filter or pagination parameters.
- Use the returned `categories[].id` or `categories[].slug` values when querying endpoints like [community-n8n/list-topics](list-topics.md) or [community-n8n/search](search.md).
- If a category has no nested sections, `categories[].subcategory_ids` returns an empty array.
- Data comes from n8n community forum and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/community-n8n/list-categories.json`](../../../catalog/models/community-n8n/list-categories.json) · Store page: https://www.sandbase.ai/model/community-n8n/list-categories
