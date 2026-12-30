# LEGO.com Store Events API: pricing, parameters and code examples

`lego/store-events` · data API · LEGO.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/lego-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=lego%2Fstore-events#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discover what is happening at LEGO Stores (classes, exclusives, celebrations); pass url_key to store_event for dates, rules and sign-up links.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=lego%2Fstore-events#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=lego%2Fstore-events#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "lego/store-events"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('lego/store-events', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("lego/store-events", {});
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
	result, err := c.Run(ctx, "lego/store-events", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/lego/store-events` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `locale` | string |  | Storefront locale sent as the x-locale header (language-REGION, e.g. en-US, en-GB, de-DE, fr-CA). Selects currency, price, availability and the regional SKU. Verified live: en-US and en-GB. Pattern:…  |

## Details

Returns current promotional and community events scheduled across LEGO Stores for a specified storefront locale. It accepts an optional locale header to return regionally tailored event lists, headlines, and links. Each record includes basic metadata and an identifier used to retrieve full event specifics.

### Use cases

- Displaying an aggregate list of in-store building activities and store celebrations for a regional audience.
- Collecting event identifiers to fetch detailed rules and registration dates via downstream endpoints.
- Monitoring upcoming promotional make-and-take sessions across international storefronts.
- Embedding local LEGO Store event promotions and thumbnail graphics into shopping companion apps.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/lego/store-events" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `locale` | string | No | Storefront locale sent as the x-locale header (language-REGION, e.g. en-US, en-GB, de-DE, fr-CA). Selects currency, price, availability and the regional SKU. Verified live: en-US and en-GB. Pattern: ^[a-zA-Z]{2}-[a-zA-Z]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 4,
  "events": [
    {
      "heading": "Grand Opening & Store Anniversary Events",
      "image": {
        "height": 276,
        "url": "https://www.lego.com/cdn/cs/set/assets/blt05073f310512b08f/LBR2642_New_Store_Digital_Asset-ALL_STORES-1280x720_Event.jpg?fit=crop&format=jpg&quality=80&width...",
        "width": 415
      },
      "sub_heading": "Celebrate our new 2026 openings and one-year milestones with us!",
      "url": "https://www.lego.com/en-us/stores/events/lbr-26-store-celebrations",
      "url_key": "lbr-26-store-celebrations"
    }
  ],
  "locale": "en-US",
  "observed_at_ms": 1798474348080
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of active events returned in the response array. |
| `locale` | The storefront locale code applied to the request, such as en-US or en-GB. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the event data was observed. |
| `events[].heading` | The primary title of the store event or promotional activity. |
| `events[].sub_heading` | Subtitle describing participant requirements, target ages, or event timing. |
| `events[].url` | The canonical web URL for the event page on the LEGO storefront. |
| `events[].url_key` | Slug identifier for the event, used to query detailed event schedules and rules. |
| `events[].image.url` | Direct URL hosting the promotional thumbnail image for the event. |
| `events[].image.width` | Rendered width of the event image asset in pixels. |
| `events[].image.height` | Rendered height of the event image asset in pixels. |

### Notes

- Locale is specified as a language-region pair matching the format ^[a-zA-Z]{2}-[a-zA-Z]{2}$ (for example, en-US or en-GB).
- Use the returned url_key with [lego/store-event](store-event.md) to retrieve specific store locations, registration dates, and attendance rules.
- To find physical store locations hosting these events, query [lego/find-stores](find-stores.md).
- Data comes from LEGO.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/lego/store-events.json`](../../../catalog/models/lego/store-events.json) · Store page: https://www.sandbase.ai/model/lego/store-events
