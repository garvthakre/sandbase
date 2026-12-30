# SevenRooms reservations Venue API: pricing, parameters and code examples

`sevenrooms/venue` · data API · SevenRooms reservations · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sevenrooms-reservations.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sevenrooms%2Fvenue#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look up public venue identity, address, phone and IANA timezone by known venue URL key.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sevenrooms%2Fvenue#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sevenrooms%2Fvenue#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sevenrooms/venue", "venue": "bennelong"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sevenrooms/venue', {'venue': 'bennelong'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sevenrooms/venue", {
  "venue": "bennelong"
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
	result, err := c.Run(ctx, "sevenrooms/venue", sandbase.Params{
		"venue": "bennelong",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sevenrooms/venue` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `venue` | string | yes | Known SevenRooms venue URL key, e.g. bennelong. No global name search. Pattern: ^[a-z0-9_-]{1,100}$.  |

## Details

This API retrieves public venue details from SevenRooms using a specific venue URL key. It returns location metadata including the venue's internal ID, display name, physical address, phone number, local currency, and IANA timezone. The request requires a single valid SevenRooms venue slug.

### Use cases

- Resolve internal SevenRooms venue IDs and IANA timezones from known reservation links.
- Enrich restaurant directory profiles with street addresses, phone numbers, and postal codes.
- Identify the local currency code for a restaurant prior to displaying reservation options.
- Generate direct links to a venue's public reservation search widget.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sevenrooms/venue" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"venue": "bennelong"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `venue` | string | Yes | Known SevenRooms venue URL key, e.g. bennelong. No global name search. Pattern: ^[a-z0-9_-]{1,100}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "booking_channel": "SevenRooms",
  "observed_at_ms": 1798478212825,
  "records": [
    {
      "address": "Sydney Opera House",
      "booking_url": "https://www.sevenrooms.com/explore/bennelong/reservations/create/search/",
      "city": "Sydney",
      "country_code": "au",
      "currency": "AUD",
      "id": "ahNzfnNldmVucm9vbXMtc2VjdXJlchwLEg9uaWdodGxvb3BfVmVudWUYgIDQ_sSv3AoM",
      "name": "Bennelong",
      "phone_number": "(+61) 2 9240 8000",
      "postal_code": "2000",
      "state": "NSW",
      "timezone": "Australia/Sydney",
      "url_key": "bennelong"
    }
  ],
  "scope": "public_widget_only",
  "source_url": "https://www.sevenrooms.com/explore/bennelong/reservations/create/search/",
  "warnings": [
    "Venue metadata only; use availability to inspect bookable slots."
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `booking_channel` | The reservation network or platform name, such as SevenRooms. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the venue profile was retrieved. |
| `records[].id` | The internal unique identifier assigned to the venue by SevenRooms. |
| `records[].name` | The public display name of the venue. |
| `records[].address` | The street or building address where the venue is physically located. |
| `records[].timezone` | The standard IANA timezone string for the venue, such as Australia/Sydney. |
| `records[].currency` | The three-letter ISO currency code used for bookings at this venue. |
| `records[].booking_url` | The direct URL to the venue's public reservation creation and search widget. |

### Notes

- The venue parameter must be an exact URL key matching the pattern ^[a-z0-9_-]{1,100}$; free-text name searches are not supported.
- Coverage is verified for venues on www.sevenrooms.com and eu.sevenrooms.com in Australia and France; other regions remain unverified.
- This endpoint returns static venue metadata only and does not list available reservation tables or time slots.
- Data comes from SevenRooms reservations and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sevenrooms/venue.json`](../../../catalog/models/sevenrooms/venue.json) · Store page: https://www.sandbase.ai/model/sevenrooms/venue
