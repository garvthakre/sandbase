# GetYourGuide Activity API: pricing, parameters and code examples

`getyourguide/activity` · data API · GetYourGuide · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/getyourguide.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=getyourguide%2Factivity#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Checking a rating or review count, whether transport, tickets or food is included, or the category names and languages that availability takes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=getyourguide%2Factivity#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=getyourguide%2Factivity#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "getyourguide/activity", "activity_id": 195566}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('getyourguide/activity', {'activity_id': 195566})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("getyourguide/activity", {
  "activity_id": 195566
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
	result, err := c.Run(ctx, "getyourguide/activity", sandbase.Params{
		"activity_id": 195566,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/getyourguide/activity` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Activity page on www.getyourguide.com, e.g. https://www.getyourguide.com/rome-l33/colosseum-roman-forum-palatine-hill-guided-tour-t195566/. Give this or activity_id.  |
| `currency` | string |  | Three-letter currency code for prices, e.g. EUR. Default USD. Pattern: ^[A-Z]{3}$.  |
| `activity_id` | number |  | Number after -t in an activity URL, e.g. 195566.  |

## Details

The GetYourGuide Activity API returns comprehensive details for a single tour or experience, including pricing, inclusions, itinerary steps, participant restrictions, and supported languages. Requests require either an activity ID or a direct GetYourGuide activity URL, with an optional three-letter currency code.

### Use cases

- Verify what is included or excluded, such as entry tickets or transportation, before booking an experience.
- Retrieve current review counts and average ratings to evaluate supplier quality.
- Extract participant categories and age ranges to build accurate booking intake forms.
- Confirm supported tour languages and cancellation policies for customer support reference.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/getyourguide/activity" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"activity_id": 195566}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `activity_id` | number | No | Number after -t in an activity URL, e.g. 195566. |
| `currency` | string | No | Three-letter currency code for prices, e.g. EUR. Default USD. Pattern: ^[A-Z]{3}$. |
| `url` | string | No | Activity page on www.getyourguide.com, e.g. https://www.getyourguide.com/rome-l33/colosseum-roman-forum-palatine-hill-guided-tour-t195566/. Give this or activity_id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "activity_id": 195566,
  "currency": "USD",
  "description": "Gladiators fought for the crowd, senators shaped public life, and emperors ruled from the hill above. Discover how their stories connect on a guided journey ...",
  "excludes": [
    "Transportation"
  ],
  "good_to_know": [
    "Each participant must enter their official full name and date of birth during the booking process. These must match the ID or passport of each participant. F..."
  ],
  "highlights": [
    "Enter the Colosseum at a reserved time with a licensed guide"
  ],
  "includes": [
    "Entry to the Colosseum"
  ],
  "itinerary": [
    {
      "detail": "Depends on the selected option",
      "name": "2 starting location options",
      "note": null
    }
  ],
  "key_details": [
    {
      "detail": "Cancel up to 3 days in advance for a full refund",
      "title": "Free cancellation"
    }
  ],
  "languages": [
    {
      "code": "en",
      "name": "English"
    }
  ],
  "location": "Rome",
  "location_id": 33,
  "meeting_point_note": "Meeting point may vary depending on the option you select. Check availability for more details.",
  "meeting_points": [],
  "not_allowed": [
    "Pets"
  ],
  "not_suitable_for": [
    "People with mobility impairments"
  ],
  "observed_at_ms": 1798476443132,
  "participant_categories": [
    {
      "ages": "Age 25-99",
      "category": "Adult",
      "max_count": 999
    }
  ],
  "photos": [
    "https://cdn.getyourguide.com/img/tour/33cca66c19886c9f.jpeg/53.jpg"
  ],
  "price_from": 52.41,
  "price_unit": "per person",
  "rating": 4.76,
  "regular_price_from": 65.51,
  "review_count": 95720,
  "summary": "Explore the Colosseum, Roman Forum, and Palatine Hill with a licensed guide and timed entry to the Colosseum. Hear stories of gladiators and emperors. Opt fo...",
  "supplier": "Crown Tours",
  "supplier_url": "https://www.getyourguide.com/crown-tours-s30741/",
  "title": "Colosseum, Roman Forum & Palatine Hill Guided Tour",
  "url": "https://www.getyourguide.com/rome-l33/colosseum-roman-forum-palatine-hill-guided-tour-t195566/",
  "what_to_bring": [
    "Passport or ID card"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `activity_id` | The unique numeric identifier for the activity on GetYourGuide. |
| `price_from` | The lowest available starting price for the activity in the requested currency. |
| `price_unit` | The charging unit associated with the base price, such as 'per person'. |
| `rating` | The overall customer rating on a 5-point scale. |
| `review_count` | The total number of customer reviews submitted for this activity. |
| `itinerary[].name` | The name or location of an individual stop or milestone along the tour itinerary. |
| `languages[].code` | The two-letter ISO language code for an available tour guide or audio guide language. |
| `participant_categories[].category` | The label identifying a participant classification, such as 'Adult', 'Youth', or 'Child'. |
| `participant_categories[].ages` | The age eligibility range assigned to a participant category, such as 'Age 25-99'. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the activity details were retrieved. |

### Notes

- Provide either `activity_id` (the number following `-t` in the URL) or the full `url` string in the request.
- The `currency` parameter expects a three-letter uppercase ISO currency code and defaults to `USD` if omitted.
- Activity IDs can be discovered by querying the [getyourguide/search](search.md) API.
- Data comes from GetYourGuide and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/getyourguide/activity.json`](../../../catalog/models/getyourguide/activity.json) · Store page: https://www.sandbase.ai/model/getyourguide/activity
