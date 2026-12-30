# Printables Get Model Comments API: pricing, parameters and code examples

`printables/get-model-comments` · data API · Printables · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/printables.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=printables%2Fget-model-comments#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For user feedback and print experiences on a model you already identified.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=printables%2Fget-model-comments#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=printables%2Fget-model-comments#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "printables/get-model-comments", "model_id": "60046"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('printables/get-model-comments', {'model_id': '60046'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("printables/get-model-comments", {
  "model_id": "60046"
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
	result, err := c.Run(ctx, "printables/get-model-comments", sandbase.Params{
		"model_id": "60046",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/printables/get-model-comments` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `offset` | number |  | Offset.  |
| `model_id` | string | yes | Pattern: ^[0-9]{1,12}$.  |

## Details

This API returns paginated user comments and replies for a specific Printables 3D model, including author profiles, timestamps, likes, and attached image URLs. It requires a numeric model ID, with optional offset and limit parameters to page through the discussion.

### Use cases

- Identify common print failures and recommended slicer settings reported by other makers.
- Extract user-submitted photos of finished prints attached to discussion threads.
- Monitor community feedback and creator replies on specific model releases.
- Track engagement metrics by evaluating comment volume and like counts on a model over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/printables/get-model-comments" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model_id": "60046"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `model_id` | string | Yes | Pattern: ^[0-9]{1,12}$. |
| `offset` | number | No | Offset. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "comments": [
    {
      "author": {
        "avatar_url": "https://media.printables.com/media/auth/avatars/cc/cc41c3de-742c-4b9a-9bf0-452ce2228470.jpeg",
        "handle": "3DesignsCH",
        "id": "121108",
        "url": "https://www.printables.com/@3DesignsCH",
        "username": "3DesignsCH"
      },
      "created": "2021-03-17T14:07:37.039616+00:00",
      "id": "55463",
      "image_urls": [],
      "likes_count": 0,
      "replies": [
        {
          "author": {
            "avatar_url": "https://media.printables.com/media/auth/avatars/7f/7f879268-c43b-47cb-b763-8a73206f9d3a.jpg",
            "handle": "majkjanu_62112",
            "id": "62112",
            "url": "https://www.printables.com/@majkjanu_62112",
            "username": "majkjanu"
          },
          "created": "2021-03-18T01:44:51.639289+00:00",
          "id": "55632",
          "text": "Thank you for your feedback. You are right that the bottom angle is too sharp to print without supports. I will definitely do something about it.\n"
        }
      ],
      "text": "I like the idea and design. I tried to print it, but I failed due to the steep bottom of the container. I think it might be good if you change the design, th..."
    }
  ],
  "limit": 20,
  "model_id": "60046",
  "model_name": "IQOS HEETS ashtray",
  "model_url": "https://www.printables.com/model/60046-iqos-heets-ashtray",
  "next_offset": 20,
  "observed_at_ms": 1798474060335,
  "offset": 0,
  "total_count": 28
}
```

### Response fields

| Field | Meaning |
|---|---|
| `comments[].id` | Unique string identifier for the comment. |
| `comments[].author.username` | Display name of the user who posted the comment. |
| `comments[].created` | Date and time the comment was posted, formatted as an ISO 8601 timestamp with UTC offset. |
| `comments[].text` | Body text of the comment. |
| `comments[].image_urls[]` | Direct URLs to any photos uploaded and attached to the comment. |
| `comments[].likes_count` | Total number of likes received on the comment. |
| `comments[].replies[]` | List of nested response comments, containing their own author, timestamp, and text. |
| `total_count` | Total number of comments posted on the model. |
| `next_offset` | The offset value to use for the next page of comments, or null when all comments have been fetched. |

### Notes

- The model_id parameter must be a string consisting of 1 to 12 digits, which can be retrieved using [printables/get-model](get-model.md) or [printables/search-models](search-models.md).
- Paginate through comments by passing the returned next_offset into the offset parameter until next_offset is null.
- The observed_at_ms field indicates when the comment data was fetched as a Unix epoch timestamp in milliseconds.
- Data comes from Printables and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/printables/get-model-comments.json`](../../../catalog/models/printables/get-model-comments.json) · Store page: https://www.sandbase.ai/model/printables/get-model-comments
