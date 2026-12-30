# n8n community forum List Tags API: pricing, parameters and code examples

`community-n8n/list-tags` · data API · n8n community forum · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/n8n-community-forum.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=community-n8n%2Flist-tags#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List forum tags and topic counts from the n8n community forum. Filter tags by name substring, minimum topic count, and limit parameters.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=community-n8n%2Flist-tags#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=community-n8n%2Flist-tags#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "community-n8n/list-tags"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('community-n8n/list-tags', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("community-n8n/list-tags", {});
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
	result, err := c.Run(ctx, "community-n8n/list-tags", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/community-n8n/list-tags` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of tags to return (1-400).  |
| `min_count` | number |  | Only tags with at least this many topics.  |
| `name_contains` | string |  | Case-insensitive fragment the tag slug or display name must contain.  |

## Details

This API returns the public tag directory from the n8n community forum, sorted in descending order by topic count. It accepts optional filter parameters including a tag name fragment, a minimum topic count, and a result limit.

### Use cases

- Look up tag slugs to use as filters in topic listing queries.
- Find discussion tags associated with specific integrations using substring matching.
- Filter for high-volume tags that meet a minimum topic threshold.
- Monitor topic counts across tags to gauge community activity around specific features.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/community-n8n/list-tags" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of tags to return (1-400). |
| `min_count` | number | No | Only tags with at least this many topics. |
| `name_contains` | string | No | Case-insensitive fragment the tag slug or display name must contain. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 100,
  "observed_at_ms": 1798438015481,
  "source_url": "https://community.n8n.io/tags.json",
  "tags": [
    {
      "count": 5314,
      "description": null,
      "id": 5,
      "name": "node",
      "slug": "node",
      "url": "https://community.n8n.io/tag/node"
    }
  ],
  "total": 413
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of tag objects returned in the current response. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the data was retrieved. |
| `source_url` | Full URL of the forum endpoint that supplied the tag data. |
| `total` | Total count of public tags registered in the forum directory. |
| `tags[].id` | Unique integer identifier for the tag. |
| `tags[].name` | Display name of the tag. |
| `tags[].slug` | URL-safe slug for the tag, used for API filtering. |
| `tags[].count` | Total number of topics tagged with this item. |
| `tags[].description` | Text description of the tag, or null if unset. |
| `tags[].url` | Absolute URL to the tag's topic list on the forum. |

### Notes

- The `limit` parameter accepts values between 1 and 400.
- `name_contains` performs a case-insensitive search across both tag names and slugs.
- Tag slugs retrieved here can be passed directly to [community-n8n/list-topics](list-topics.md) to fetch tagged discussions.
- Data comes from n8n community forum and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/community-n8n/list-tags.json`](../../../catalog/models/community-n8n/list-tags.json) · Store page: https://www.sandbase.ai/model/community-n8n/list-tags
