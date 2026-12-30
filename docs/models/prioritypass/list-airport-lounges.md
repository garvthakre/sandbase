# Priority Pass lounge directory, List Airport Lounges API: pricing, parameters and code examples

`prioritypass/list-airport-lounges` · data API · Priority Pass lounge directory, · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/priority-pass-lounge-directory.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=prioritypass%2Flist-airport-lounges#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List the lounges and restaurants at an airport; feed lounge_slug into get_lounge.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=prioritypass%2Flist-airport-lounges#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=prioritypass%2Flist-airport-lounges#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "prioritypass/list-airport-lounges", "airport_slug": "heathrow", "country_slug": "united-kingdom"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('prioritypass/list-airport-lounges', {'airport_slug': 'heathrow', 'country_slug': 'united-kingdom'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("prioritypass/list-airport-lounges", {
  "airport_slug": "heathrow",
  "country_slug": "united-kingdom"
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
	result, err := c.Run(ctx, "prioritypass/list-airport-lounges", sandbase.Params{
		"airport_slug": "heathrow",
		"country_slug": "united-kingdom",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/prioritypass/list-airport-lounges` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `locale` | string |  | Site locale prefix; default en-GB.  |
| `airport_slug` | string | yes | Airport slug from search_airports or list_country_airports, e.g. heathrow. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$.  |
| `country_slug` | string | yes | Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$.  |

## Details

This API retrieves all Priority Pass outlets, such as lounges and dining locations, available at a specified airport. It requires the airport slug and country slug, with an optional locale parameter to control response language and regional formatting.

### Use cases

- Displaying available lounges and dining options for travelers departing from a specific airport terminal.
- Checking which airport lounges support pre-booking reservations ahead of travel.
- Extracting outlet slugs to fetch detailed amenity and access data via [prioritypass/get-lounge](get-lounge.md).
- Filtering lounges by terminal, operating hours, or average customer review ratings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/prioritypass/list-airport-lounges" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"airport_slug": "heathrow", "country_slug": "united-kingdom"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `airport_slug` | string | Yes | Airport slug from search_airports or list_country_airports, e.g. heathrow. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$. |
| `country_slug` | string | Yes | Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$. |
| `locale` | string | No | Site locale prefix; default en-GB. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "airport": {
    "code": "LHR",
    "location": "London, United Kingdom",
    "name": "Heathrow",
    "terminals": [
      "Terminal 2"
    ]
  },
  "airport_guide_url": "https://www.prioritypass.com/en-GB/airport-guides/london-heathrow",
  "airport_slug": "heathrow",
  "count": 11,
  "country_slug": "united-kingdom",
  "locale": "en-GB",
  "observed_at_ms": 1798473127490,
  "outlets": [
    {
      "award": null,
      "category": "LOUNGE",
      "image_url": "https://images.ctfassets.net/687qsr16btly/4ypVjNXLjtNoFiUjEmKy6M/a0a3387bcd982b6f8b2a3918eef8c309/IMG_2188.jpeg",
      "lounge_code": "LHR33",
      "name": "No.1 Lounge",
      "open_hours": "05:00 - 21:00",
      "prebook_available": false,
      "rating": {
        "average": 3.99,
        "count": 3368
      },
      "slug": "lhr33-no-1-lounge-heathrow-t2",
      "tags": [],
      "terminal": "Terminal 2",
      "url": "https://www.prioritypass.com/en-GB/lounges/united-kingdom/heathrow/lhr33-no-1-lounge-heathrow-t2"
    }
  ],
  "source_url": "https://www.prioritypass.com/en-GB/lounges/united-kingdom/heathrow"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `airport.code` | The three-letter IATA code identifying the airport, such as LHR. |
| `airport.terminals[]` | List of terminal names associated with the airport where facilities are present. |
| `count` | Total number of outlets returned for the specified airport. |
| `outlets[].category` | The facility classification type, such as LOUNGE or EAT. |
| `outlets[].lounge_code` | Unique alphanumeric identifier assigned to the specific lounge or outlet. |
| `outlets[].open_hours` | Operating hours of the outlet represented as a 24-hour time range string (HH:MM - HH:MM). |
| `outlets[].prebook_available` | Boolean flag indicating whether advance reservations can be made for this outlet. |
| `outlets[].rating.average` | Average user rating score on a numerical scale. |
| `outlets[].slug` | URL-friendly identifier for the outlet, used as an input parameter for [prioritypass/get-lounge](get-lounge.md). |
| `outlets[].terminal` | The airport terminal name where the outlet is physically located. |

### Notes

- Both airport_slug and country_slug must match kebab-case lowercase strings (^[a-z0-9]+(-[a-z0-9]+)*$), which can be retrieved via [prioritypass/search-airports](search-airports.md) or [prioritypass/list-country-airports](list-country-airports.md).
- The locale parameter defaults to en-GB if omitted from the request.
- The response returns all outlets in a single list without pagination parameters.
- Data comes from Priority Pass lounge directory, and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/prioritypass/list-airport-lounges.json`](../../../catalog/models/prioritypass/list-airport-lounges.json) · Store page: https://www.sandbase.ai/model/prioritypass/list-airport-lounges
