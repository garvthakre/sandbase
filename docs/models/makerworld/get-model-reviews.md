# MakerWorld Model Reviews API: pricing, parameters and code examples

`makerworld/get-model-reviews` · data API · MakerWorld · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/makerworld.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=makerworld%2Fget-model-reviews#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After get_model, to read what makers who printed the model report.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=makerworld%2Fget-model-reviews#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=makerworld%2Fget-model-reviews#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "makerworld/get-model-reviews", "design_id": 2151198}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('makerworld/get-model-reviews', {'design_id': 2151198})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("makerworld/get-model-reviews", {
  "design_id": 2151198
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
	result, err := c.Run(ctx, "makerworld/get-model-reviews", sandbase.Params{
		"design_id": 2151198,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/makerworld/get-model-reviews` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `offset` | number |  | Offset.  |
| `design_id` | number | yes | Design id.  |

## Details

This API retrieves user reviews, print ratings, and comments for a specified MakerWorld design, ordered newest first. It requires a numeric design ID and supports pagination via limit and offset parameters. Responses include user comments, optional machine translations, photos, nested replies, and print-profile ratings.

### Use cases

- Monitor user feedback and print success rates across specific model profiles.
- Display community comments, user photos, and review scores on model detail pages.
- Analyze common print defects by aggregating low_score_reasons reported by users.
- Track community Q&A and maker interactions within nested comment replies.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/makerworld/get-model-reviews" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"design_id": 2151198, "limit": 5}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `design_id` | number | Yes | Design id. |
| `limit` | number | No | Limit. |
| `offset` | number | No | Offset. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 5,
  "design_id": 2151198,
  "items": [
    {
      "author": {
        "certificated": false,
        "handle": "ClaudiaMarkus94",
        "level": 26,
        "name": "CD Creations",
        "uid": 1609988099,
        "url": "https://makerworld.com/en/@ClaudiaMarkus94"
      },
      "content": "Der Druck lief absolut problemlos und das Ergebnis ist sauber geworden. Die gerippte Struktur kommt mit dem matten Schwarz von Bambu Lab richtig gut zur Gelt...",
      "content_translated": "The print ran absolutely without problems and the result was clean. The ribbed structure really shows off well with the matte black from Bambu Lab, combined ...",
      "created_at": "2026-06-15T19:42:50Z",
      "edited": false,
      "id": 228856707,
      "images": [
        "https://makerworld.bblmw.com/makerworld/comment/20260616/1609988099/c59df6f7dc2cc901.jpg"
      ],
      "like_count": 24,
      "rating": {
        "low_score_reasons": [
          "Support Issue"
        ],
        "pinned": false,
        "print_profile_id": 2331307,
        "print_profile_title": "0.2mm layer, 2 walls, 10% infill",
        "score": 5,
        "success_printed": true
      },
      "replies": [
        {
          "author": {
            "certificated": false,
            "handle": "DeMoK_187",
            "level": 9,
            "name": "DeMoK_187",
            "uid": 3266711759,
            "url": "https://makerworld.com/en/@DeMoK_187"
          },
          "content": "sieht sehr geil aus\n",
          "content_translated": "looks very cool",
          "created_at": "2026-06-21T15:55:01Z",
          "id": 2682507,
          "like_count": 2
        }
      ],
      "reply_count": 9,
      "type": "rating"
    }
  ],
  "limit": 5,
  "next_offset": 5,
  "observed_at_ms": 1798333156259,
  "offset": 0,
  "total": 2131
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].type` | Indicates whether the entry is a 'rating' with a profile score or a general 'comment'. |
| `items[].author.handle` | The unique username handle of the user who posted the review or comment. |
| `items[].content_translated` | The machine-translated text of the comment into English, or null if no translation is available. |
| `items[].images[]` | URLs pointing to photo attachments uploaded by the user with their review. |
| `items[].rating.score` | The numerical score given to the model, on a scale of 1 to 5 stars. |
| `items[].rating.print_profile_id` | The unique ID of the specific print profile evaluated in the review. |
| `items[].rating.low_score_reasons[]` | Predefined issue tags associated with the review, such as bed adhesion or support issues. |
| `items[].replies[].content` | The raw text message of a reply directed at the parent comment or review. |
| `next_offset` | The offset value to pass into the next request to fetch the subsequent page of reviews. |
| `total` | The total number of comments and reviews available for the given design ID. |

### Notes

- To paginate through results, pass the returned 'next_offset' as the 'offset' parameter in subsequent requests.
- Print profiles referenced in 'items[].rating.print_profile_id' correspond to profiles returned by [makerworld/get-model](get-model.md).
- General comments have a 'rating' value of null and a 'type' of 'comment', whereas print reviews set 'type' to 'rating'.
- Data comes from MakerWorld and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/makerworld/get-model-reviews.json`](../../../catalog/models/makerworld/get-model-reviews.json) · Store page: https://www.sandbase.ai/model/makerworld/get-model-reviews
