# Fragrantica Perfume API: pricing, parameters and code examples

`fragrantica/perfume` · data API · Fragrantica · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fragrantica.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fragrantica%2Fperfume#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Notes, accords, perfumer or overall rating of a perfume whose Fragrantica address or id is known.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fragrantica%2Fperfume#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fragrantica%2Fperfume#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fragrantica/perfume", "perfume_id": 3806}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fragrantica/perfume', {'perfume_id': 3806})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fragrantica/perfume", {
  "perfume_id": 3806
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
	result, err := c.Run(ctx, "fragrantica/perfume", sandbase.Params{
		"perfume_id": 3806,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fragrantica/perfume` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | The perfume's own page on www.fragrantica.com, e.g. https://www.fragrantica.com/perfume/Dior/Sauvage-31861.html. Give this or perfume_id. A name does not work here; find the perfume with brand_perfumes.  |
| `perfume_id` | number |  | The number at the end of a perfume's address, e.g. 31861. Give this or url.  |

## Details

This API retrieves detailed profile data for a single perfume on Fragrantica, including its fragrance notes, accords, launch year, perfumers, and community ratings. Requests require either the numeric perfume ID or the full Fragrantica URL. It does not accept plain perfume names directly.

### Use cases

- Displaying olfactory pyramids and scent accords inside an e-commerce catalog.
- Matching fragrances with similar note profiles or accord strengths for recommendation engines.
- Enriching perfume database records with release years, target audience, and credited perfumers.
- Evaluating community reception using average rating scores and vote counts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fragrantica/perfume" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"perfume_id": 3806}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `perfume_id` | number | No | The number at the end of a perfume's address, e.g. 31861. Give this or url. |
| `url` | string | No | The perfume's own page on www.fragrantica.com, e.g. https://www.fragrantica.com/perfume/Dior/Sauvage-31861.html. Give this or perfume_id. A name does not work here; find the perfume with brand_perfumes. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "accords": [
    {
      "name": "floral",
      "strength_percent": 100
    }
  ],
  "audience": "women",
  "brand": "Creed",
  "family": "Floral",
  "image_url": "https://fimgs.net/mdimg/perfume/o.3806.jpg",
  "launch_year": 2001,
  "name": "2000 Fleurs",
  "notes": {
    "base": [
      "Musk"
    ],
    "middle": [
      "Iris"
    ],
    "top": [
      "Magnolia"
    ],
    "unlayered": []
  },
  "observed_at_ms": 1798477278011,
  "perfume_id": 3806,
  "perfumers": [
    "Olivier Creed"
  ],
  "rating": {
    "average": 3.46,
    "out_of": 5,
    "votes": 146
  },
  "url": "https://www.fragrantica.com/perfume/Creed/2000-Fleurs-3806.html"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `accords[].name` | The label of the scent accord, such as floral or green. |
| `accords[].strength_percent` | The relative prominence of the accord, represented as an integer percentage from 0 to 100. |
| `notes.top[]` | List of top or opening fragrance notes in the scent pyramid. |
| `perfumers[]` | Names of the noses or perfumers who composed the fragrance. |
| `rating.average` | The average community score given to the fragrance, rated on a scale up to the value in rating.out_of. |
| `rating.votes` | The total number of user ratings contributing to the average score. |
| `observed_at_ms` | The Unix timestamp in milliseconds recording when the perfume data was captured. |

### Notes

- You must provide either 'perfume_id' or 'url'; supplying a perfume name directly will not resolve.
- To look up a perfume's ID or URL by name, query [fragrantica/brand-perfumes](brand-perfumes.md).
- Detailed written user impressions are not part of this payload and can be retrieved using [fragrantica/reviews](reviews.md).
- Community vote breakdowns for longevity, sillage, season suitability, and individual notes are not included in the response.
- Data comes from Fragrantica and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fragrantica/perfume.json`](../../../catalog/models/fragrantica/perfume.json) · Store page: https://www.sandbase.ai/model/fragrantica/perfume
