# Polymarket Tag Relationships by ID API: pricing, parameters and code examples

`polymarket/tags-related-tags` · data API · Polymarket · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/polymarket.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=polymarket%2Ftags-related-tags#inspect)

**Price:** $0.00044 per call · **Modes:** sync

Get related tags (relationships) by tag id from Polymarket. Returns the official Polymarket API response unchanged.

## Pricing

- **$0.00044 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=polymarket%2Ftags-related-tags#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=polymarket%2Ftags-related-tags#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "polymarket/tags-related-tags", "id": 2}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('polymarket/tags-related-tags', {'id': 2})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("polymarket/tags-related-tags", {
  "id": 2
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
	result, err := c.Run(ctx, "polymarket/tags-related-tags", sandbase.Params{
		"id": 2,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/polymarket/tags-related-tags` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | integer | yes | id  |
| `status` | string |  | status one of: `active`, `closed`, `all` |
| `omit_empty` | boolean |  | omit_empty  |

## Details

Returns the relationship rows for one Polymarket tag. Each row links the tag you pass in `id` to a related tag and gives its rank. The only required input is the integer tag `id`.

### Use cases

- Build a "related topics" list for a Polymarket tag page, ordered by `rank`.
- Walk the tag graph from one tag to find neighbouring categories of markets.
- Collect related tag ids, then look up their names and slugs to label a topic map.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/polymarket/tags-related-tags" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": 2}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | integer | Yes | id |
| `omit_empty` | boolean | No | omit_empty |
| `status` | string | No | status |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
[
  {
    "id": "49569",
    "rank": 1,
    "relatedTagID": 126,
    "tagID": 2
  }
]
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | ID of the relationship row itself, returned as a string. It is not a tag id. |
| `rank` | Position of the related tag in the list for this tag. `1` is the first entry. |
| `relatedTagID` | Tag id of the related tag. Use it to look up that tag's details. |
| `tagID` | Tag id the relationship belongs to. It matches the `id` you sent in the request. |

### Notes

- `omit_empty` and `status` are optional. `status` accepts `active`, `closed` or `all`. The example response was requested with only `id`.
- The response is a plain JSON array. It has no pagination fields in this example.
- Call [Polymarket Get tag by id](tags-by-id.md) with a `relatedTagID` value to get the name of that tag.
- [Polymarket Get tags related to a tag id](tags-related-tags-tags.md) is a separate API that returns the related tags themselves.

### Pricing

$0.00044 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/polymarket/tags-related-tags.json`](../../../catalog/models/polymarket/tags-related-tags.json) · Store page: https://www.sandbase.ai/model/polymarket/tags-related-tags
