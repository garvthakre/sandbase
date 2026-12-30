# Printables Related Models API: pricing, parameters and code examples

`printables/related-models` · data API · Printables · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/printables.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=printables%2Frelated-models#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To widen from one known model to similar designs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=printables%2Frelated-models#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=printables%2Frelated-models#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "printables/related-models", "model_id": "60046"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('printables/related-models', {'model_id': '60046'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("printables/related-models", {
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
	result, err := c.Run(ctx, "printables/related-models", sandbase.Params{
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

Same call via the path form: `POST /v1/api/printables/related-models` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `model_id` | string | yes | Pattern: ^[0-9]{1,12}$.  |

## Details

This API retrieves a list of related 3D models recommended for a specific Printables model. It requires a target `model_id` string and accepts an optional numeric `limit` to control the number of returned results.

### Use cases

- Display alternative or complementary 3D models on a product detail page.
- Discover alternative designs when a selected model does not meet specific dimensional requirements.
- Feed recommendation algorithms with design similarity associations.
- Build automated design discovery paths starting from a known model identifier.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/printables/related-models" \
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

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "model_id": "60046",
  "model_name": "IQOS HEETS ashtray",
  "model_url": "https://www.printables.com/model/60046-iqos-heets-ashtray",
  "models": [
    {
      "category": {
        "id": "44",
        "name": "Home Decor"
      },
      "comment_count": 34,
      "date_published": "2022-03-05T12:39:00.347962+00:00",
      "download_count": 1176,
      "files_count": 3,
      "first_published": "2022-03-05T12:39:00.347962+00:00",
      "has_model": true,
      "id": "145680",
      "image": {
        "height": 4000,
        "url": "https://media.printables.com/media/prints/145680/images/1376117_611fd0d6-eb48-43d4-801d-0b2d227f31bc/img_1189.jpg",
        "width": 6000
      },
      "likes_count": 117,
      "maker": {
        "avatar_url": "https://media.printables.com/media/auth/avatars/96/9617064b-3046-4d0a-b08e-3a5bad9cc6ea.png",
        "handle": "MakebyL",
        "id": "49680",
        "url": "https://www.printables.com/@MakebyL",
        "username": "Make by L."
      },
      "makes_count": 32,
      "name": "IQOS HEETS Ashtray",
      "nsfw": false,
      "premium": false,
      "price": null,
      "rating_avg": 4.962962963,
      "rating_count": 27,
      "slug": "iqos-heets-ashtray",
      "summary": "Lockable ashtray for heated cigarettes.",
      "url": "https://www.printables.com/model/145680-iqos-heets-ashtray"
    }
  ],
  "observed_at_ms": 1798474069315
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of related models returned in the response array. |
| `model_id` | The unique identifier of the source model being queried. |
| `model_name` | The title of the source model. |
| `models[].id` | The unique identifier of the recommended model. |
| `models[].name` | The display title of the recommended model. |
| `models[].category.name` | The name of the category to which the recommended model belongs. |
| `models[].maker.handle` | The unique profile handle of the user who created the recommended model. |
| `models[].download_count` | The total number of times the recommended model's files have been downloaded. |
| `models[].rating_avg` | The average review rating of the recommended model on a scale up to 5. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the data was retrieved. |

### Notes

- The `model_id` parameter must be a numeric string matching the pattern `^[0-9]{1,12}$`.
- Use the `limit` parameter to set the maximum number of related models returned in the `models` array.
- To inspect full details or download files for any returned recommendation, pass its ID to [printables/get-model](get-model.md) or [printables/get-download-link](get-download-link.md).
- Data comes from Printables and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/printables/related-models.json`](../../../catalog/models/printables/related-models.json) · Store page: https://www.sandbase.ai/model/printables/related-models
