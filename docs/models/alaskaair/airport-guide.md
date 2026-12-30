# Alaska Airlines Airport Guide API: pricing, parameters and code examples

`alaskaair/airport-guide` · data API · Alaska Airlines · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/alaska-airlines.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=alaskaair%2Fairport-guide#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have an IATA code from `airports`, `schedule` or `fare_search` and want the on-the-ground details Alaska posts for it.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=alaskaair%2Fairport-guide#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=alaskaair%2Fairport-guide#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "alaskaair/airport-guide", "code": "SEA"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('alaskaair/airport-guide', {'code': 'SEA'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("alaskaair/airport-guide", {
  "code": "SEA"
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
	result, err := c.Run(ctx, "alaskaair/airport-guide", sandbase.Params{
		"code": "SEA",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/alaskaair/airport-guide` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `code` | string | yes | 3-letter IATA station code, e.g. SEA. Pattern: ^[A-Za-z0-9]{3}$.  |

## Details

This API returns Alaska Airlines' station-specific airport guide for a given 3-letter IATA code. It provides operational details including physical address coordinates, ticket counter hours, recommended arrival times, gate locations, amenities, and station advisories. Input is limited to a single station code.

### Use cases

- Display recommended terminal arrival times to passengers based on whether they are checking bags.
- Check gate assignment areas and ticket counter operating hours for Alaska and Horizon flights.
- Inform travelers about airport accessibility features and available services like lounges or cargo handling.
- Show station-specific travel advisories and external airport authority links within a booking confirmation screen.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/alaskaair/airport-guide" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"code": "SEA"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `code` | string | Yes | 3-letter IATA station code, e.g. SEA. Pattern: ^[A-Za-z0-9]{3}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "accessibility": "Jet bridges, boarding ramp or stairs, and shuttle buses are used to board and exit aircraft here.",
  "advisories": [
    {
      "direction": "Seattle (SEA)",
      "level": "information",
      "message": "<auro-hyperlink href=\"https://www.portseattle.org/Security\">Security checkpoint hours and screening options</auro-hyperlink> from the Port of Seattle."
    }
  ],
  "alert_html": null,
  "amenities": [
    {
      "available": true,
      "href": null,
      "key": "alaska_lounge",
      "label": "Alaska lounge"
    }
  ],
  "arrive_minutes_with_bags": 180,
  "arrive_minutes_without_bags": 120,
  "city": "Seattle",
  "code": "SEA",
  "continent": "North America",
  "country": "United States of America",
  "country_code": "USA",
  "destination_url": "https://www.alaskaair.com/content/where-we-fly/washington/seattle",
  "gate_locations": "Alaska And Horizon: Concourses A, B, C, D, North Satellite And South Satellite. International Flights Arrive At The S and A Concourse. C and D gates may incl...",
  "image_url": "https://images.contentstack.io/v3/assets/blt2cefe12c88e9dd91/blte3ffbed7ea4a3425/65543a148e973898fc53155f/SEA.jpg",
  "latitude": 47.4502,
  "longitude": -122.3088,
  "name": "Seattle Tacoma International",
  "observed_at_ms": 1798441200399,
  "postal_code": "98158",
  "source": "alaskaair.com",
  "state": "Washington",
  "state_code": "WA",
  "street_address": "17801 International Blvd",
  "ticket_counter_hours_html": "<p><strong>Daily:</strong> 3:30 am&ndash;12:05 am</p>\n<p><strong>Checked baggage will be accepted during ticket counter hours only&mdash;and no more than 4 h...",
  "time_zone": "Pacific Standard Time",
  "updated_at": "2026-12-23T22:52:21.892Z",
  "url": "https://www.alaskaair.com/retaincontent/retrostack/api/getAllAirportsFromContentstack",
  "website": "http://www.portseattle.org/Sea-Tac"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `code` | Three-letter IATA airport station code. |
| `arrive_minutes_with_bags` | Recommended airport arrival lead time in minutes when checking luggage. |
| `arrive_minutes_without_bags` | Recommended airport arrival lead time in minutes when traveling with carry-on luggage only. |
| `ticket_counter_hours_html` | HTML string detailing daily ticket counter operating hours and baggage acceptance rules. |
| `gate_locations` | Description of concourses and gate zones used by Alaska Airlines and Horizon Air at the airport. |
| `amenities[]` | Array of services available at the station, indicating availability status, key identifier, label, and optional URL. |
| `advisories[]` | List of station-specific operational advisories, including advisory level, message HTML, and direction. |
| `accessibility` | Summary of boarding equipment and physical accessibility infrastructure used at the station. |
| `time_zone` | Standard time zone name for the airport location. |

### Notes

- The `code` parameter must be a 3-character alphanumeric string matching an IATA station code (pattern `^[A-Za-z0-9]{3}$`).
- Guides are only available for roughly 150 stations served by Alaska Airlines; unsupported codes return a `not_found` error.
- Station codes can be discovered using [alaskaair/airports](airports.md) or [alaskaair/airport-suggest](airport-suggest.md).
- Data comes from Alaska Airlines and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/alaskaair/airport-guide.json`](../../../catalog/models/alaskaair/airport-guide.json) · Store page: https://www.sandbase.ai/model/alaskaair/airport-guide
