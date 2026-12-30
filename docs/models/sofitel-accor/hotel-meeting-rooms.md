# Sofitel Hotels & Resorts (Accor) Hotel Meeting Rooms API: pricing, parameters and code examples

`sofitel-accor/hotel-meeting-rooms` · data API · Sofitel Hotels & Resorts (Accor) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sofitel-hotels-resorts-accor.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sofitel-accor%2Fhotel-meeting-rooms#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For banquet or conference capacity questions.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sofitel-accor%2Fhotel-meeting-rooms#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sofitel-accor%2Fhotel-meeting-rooms#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sofitel-accor/hotel-meeting-rooms", "rid": "1295"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sofitel-accor/hotel-meeting-rooms', {'rid': '1295'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sofitel-accor/hotel-meeting-rooms", {
  "rid": "1295"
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
	result, err := c.Run(ctx, "sofitel-accor/hotel-meeting-rooms", sandbase.Params{
		"rid": "1295",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sofitel-accor/hotel-meeting-rooms` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `rid` | string | yes | Pattern: ^[A-Za-z0-9]{3,6}$.  |
| `locale` | string |  | Locale.  |

## Details

This API returns event space details and seating capacities for a specified Sofitel property. It requires a hotel identifier (`rid`) and accepts an optional language `locale` to fetch room dimensions and layout limits for formats such as theater, boardroom, U-shape, classroom, and banquet.

### Use cases

- Verify whether a hotel has meeting spaces that meet attendee thresholds for corporate conferences or seminars.
- Evaluate room dimensions and ceiling clearance for staging, AV production, or exhibition booth installations.
- Filter venues based on layout-specific seating capacities like boardroom or U-shape configurations.
- Import official meeting space specifications into event planning software or corporate venue directories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sofitel-accor/hotel-meeting-rooms" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"rid": "1295"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `locale` | string | No | Locale. |
| `rid` | string | Yes | Pattern: ^[A-Za-z0-9]{3,6}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 4,
  "hotel_name": "Sofitel Paris Le Faubourg",
  "locale": "en",
  "observed_at_ms": 1798437962957,
  "rid": "1295",
  "rooms": [
    {
      "banquet": null,
      "boardroom": 15,
      "classroom": 15,
      "height_m": 3.03,
      "height_text": "3.03m",
      "name": "Concorde Meeting Room",
      "surface_m2": 36,
      "surface_text": "36m2",
      "theater": 30,
      "u_shape": 14
    }
  ],
  "url": "https://sofitel.accor.com/en/hotels/1295/meetings.html"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of meeting and event spaces returned for the hotel. |
| `hotel_name` | Full name of the hotel property. |
| `rooms[].name` | Display name of the meeting room or event space. |
| `rooms[].surface_m2` | Usable floor surface area of the room in square meters. |
| `rooms[].height_m` | Ceiling height of the room in meters. |
| `rooms[].boardroom` | Maximum seat capacity in a boardroom layout, or null if unsupported. |
| `rooms[].classroom` | Maximum seat capacity in a classroom layout, or null if unsupported. |
| `rooms[].theater` | Maximum seat capacity in a theater layout, or null if unsupported. |
| `rooms[].u_shape` | Maximum seat capacity in a U-shape layout, or null if unsupported. |
| `rooms[].banquet` | Maximum seat capacity in a banquet dining layout, or null if unsupported. |

### Notes

- The `rid` parameter requires a 3 to 6 character alphanumeric property ID, which can be found using [sofitel-accor/list-hotels](list-hotels.md).
- Properties without a dedicated meetings page return a `not_found` response.
- If a property has an event section but does not publish a capacity table, the `rooms` array will be empty and include a warning.
- Capacities set to `null` indicate that the room either cannot accommodate that layout or does not publish capacity metrics for it.
- Data comes from Sofitel Hotels & Resorts (Accor) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sofitel-accor/hotel-meeting-rooms.json`](../../../catalog/models/sofitel-accor/hotel-meeting-rooms.json) · Store page: https://www.sandbase.ai/model/sofitel-accor/hotel-meeting-rooms
