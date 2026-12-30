# Hipcamp Land Reviews API: pricing, parameters and code examples

`hipcamp/land-reviews` · data API · Hipcamp · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hipcamp.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hipcamp%2Fland-reviews#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read reviews for a land from search_lands or land; pass next_cursor to continue.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hipcamp%2Fland-reviews#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hipcamp%2Fland-reviews#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hipcamp/land-reviews", "masked_id": "v1qhzdl7"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hipcamp/land-reviews', {'masked_id': 'v1qhzdl7'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hipcamp/land-reviews", {
  "masked_id": "v1qhzdl7"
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
	result, err := c.Run(ctx, "hipcamp/land-reviews", sandbase.Params{
		"masked_id": "v1qhzdl7",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hipcamp/land-reviews` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cursor` | string |  | next_cursor from the previous page. Pattern: ^[A-Za-z0-9=_-]{1,64}$.  |
| `masked_id` | string | yes | Hipcamp land maskedId, the 8-character token at the end of a land URL (…-v1qhzdl7). Pattern: ^[a-z0-9]{6,12}$.  |

## Details

Public camper reviews for a land, newest first, 30 per page with cursor pagination: title, text, recommend verdict, display date, reviewer display name, site stayed at, trip details and the host's public reply.

### When to use

Read reviews for a land from search_lands or land; pass next_cursor to continue.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hipcamp/land-reviews" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"masked_id": "v1qhzdl7"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | next_cursor from the previous page. Pattern: ^[A-Za-z0-9=_-]{1,64}$. |
| `masked_id` | string | Yes | Hipcamp land maskedId, the 8-character token at the end of a land URL (…-v1qhzdl7). Pattern: ^[a-z0-9]{6,12}$. |

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 13,
  "land_id": "251297",
  "masked_id": "1xmhry2k",
  "next_cursor": null,
  "observed_at_ms": 1790021221070,
  "recommends_count": 14,
  "recommends_percentage": 100,
  "reviews": [
    {
      "author_name": "Jean K.",
      "author_reviews_count": 1,
      "created_at_text": "August 26, 2026",
      "group_type": "PETS",
      "host_reply": null,
      "id": "1480337",
      "photo_count": 0,
      "recommend": "positive",
      "rv_length": "50 ft",
      "rv_type": "fifth_wheeler",
      "shelter_type": "Vehicle",
      "site_id": "2002489",
      "site_name": "Meadow View Haven RV/Trailer Spot",
      "text": "Lovely spot in a quiet neighborhood within a hourish drive to Yosemite",
      "title": "",
      "upvotes_count": 0,
      "uuid": "fcbfb17d-3155-4695-b076-6cb325a5aca1"
    }
  ],
  "total_count": 13
}
```

### Notes

- Data comes from Hipcamp and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hipcamp/land-reviews.json`](../../../catalog/models/hipcamp/land-reviews.json) · Store page: https://www.sandbase.ai/model/hipcamp/land-reviews
