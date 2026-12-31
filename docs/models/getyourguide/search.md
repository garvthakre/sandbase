# GetYourGuide Activity Search API: pricing, parameters and code examples

`getyourguide/search` · data API · GetYourGuide · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/getyourguide.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=getyourguide%2Fsearch#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Finding tours, tickets, day trips and transfers, or listing one supplier's or destination's activities.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=getyourguide%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=getyourguide%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "getyourguide/search", "location_id": 33}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('getyourguide/search', {'location_id': 33})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("getyourguide/search", {
  "location_id": 33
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
	result, err := c.Run(ctx, "getyourguide/search", sandbase.Params{
		"location_id": 33,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/getyourguide/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based, 24 results each. GetYourGuide lists at most 30 pages.  |
| `sort` | string |  | Default recommended. Only with a location or supplier.  |
| `query` | string |  | Free text, with the place in the words, e.g. cooking class in Rome. Used alone: it cannot be combined with a location, supplier or sort.  |
| `currency` | string |  | Three-letter currency code for prices, e.g. EUR. Default USD. Pattern: ^[A-Z]{3}$.  |
| `location_id` | number |  | Number after -l in a destination URL, e.g. 33 for Rome. Instead of location_url.  |
| `supplier_id` | number |  | Number after -s in a supplier URL. Instead of supplier_url.  |
| `location_url` | string |  | Destination or attraction page, e.g. https://www.getyourguide.com/rome-l33/. Gives every activity there.  |
| `supplier_url` | string |  | Supplier page, e.g. https://www.getyourguide.com/crown-tours-s30741/. Alone or with a location.  |

## Details

Returns GetYourGuide activities matching a text search, destination, or supplier. Requests require either a free-text `query`, a destination identifier via `location_id` or `location_url`, or a supplier identifier via `supplier_id` or `supplier_url`. Each response provides up to 24 activity summaries including IDs, ratings, duration, and starting prices.

### Use cases

- List all available tours, transfers, and attractions for a specific city or destination ID.
- Search for specific types of experiences using free-text queries like 'cooking class in Rome'.
- Monitor catalog offerings and baseline prices provided by a specific tour operator or supplier.
- Retrieve basic metadata and review metrics across destinations to feed into tour comparison tools.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/getyourguide/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"location_id": 33}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `currency` | string | No | Three-letter currency code for prices, e.g. EUR. Default USD. Pattern: ^[A-Z]{3}$. |
| `location_id` | number | No | Number after -l in a destination URL, e.g. 33 for Rome. Instead of location_url. |
| `location_url` | string | No | Destination or attraction page, e.g. https://www.getyourguide.com/rome-l33/. Gives every activity there. |
| `page` | number | No | 1-based, 24 results each. GetYourGuide lists at most 30 pages. |
| `query` | string | No | Free text, with the place in the words, e.g. cooking class in Rome. Used alone: it cannot be combined with a location, supplier or sort. |
| `sort` | string | No | Default recommended. Only with a location or supplier. |
| `supplier_id` | number | No | Number after -s in a supplier URL. Instead of supplier_url. |
| `supplier_url` | string | No | Supplier page, e.g. https://www.getyourguide.com/crown-tours-s30741/. Alone or with a location. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 24,
  "currency": "USD",
  "location": {
    "location_id": 33,
    "name": "Rome",
    "type": "city"
  },
  "match": "exact",
  "next_page": 2,
  "observed_at_ms": 1798476446433,
  "page": 1,
  "page_count": 30,
  "results": [
    {
      "activity_id": 195566,
      "activity_type": "Guided tour",
      "badges": [
        "Top pick"
      ],
      "duration": "2.5 hours",
      "location": "Rome",
      "location_id": 33,
      "next_available_at": "2026-12-31T09:30:00.000+01:00",
      "price_from": 52.41,
      "price_unit": "per person",
      "rating": 4.76,
      "regular_price_from": 65.51,
      "review_count": 95720,
      "summary": "Explore the Colosseum, Roman Forum, and Palatine Hill with a licensed guide and timed entry to the Colosseum. Hear stories of gladiators and emperors. Opt fo...",
      "title": "Colosseum, Roman Forum & Palatine Hill Guided Tour",
      "url": "https://www.getyourguide.com/rome-l33/colosseum-roman-forum-palatine-hill-guided-tour-t195566/"
    }
  ],
  "total_count": 4302
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of activity results returned in the current page. |
| `match` | Matching precision for the search, such as 'exact' for destination filters or 'relevance' for free-text searches. |
| `results[].activity_id` | Unique integer identifier for the activity. |
| `results[].title` | Public title of the activity listing. |
| `results[].duration` | Estimated duration of the activity expressed as a human-readable string. |
| `results[].rating` | Average user rating on a scale up to 5.0. |
| `results[].price_from` | Lowest available price across all future dates in the specified currency. |
| `results[].next_available_at` | ISO 8601 timestamp with timezone offset indicating the next available start time. |
| `results[].badges[]` | List of promotional or certification labels assigned to the listing, such as 'Top pick' or 'Likely to sell out'. |

### Notes

- The free-text `query` parameter must be used alone and cannot be combined with location, supplier, or `sort` parameters.
- Pagination is 1-based using `page`, returning 24 items per page up to a hard ceiling of 30 pages (maximum 720 results).
- Listed `price_from` values represent the absolute lowest rate across any future date; use [getyourguide/activity](activity.md) to check pricing and availability for specific dates.
- Data comes from GetYourGuide and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/getyourguide/search.json`](../../../catalog/models/getyourguide/search.json) · Store page: https://www.sandbase.ai/model/getyourguide/search
