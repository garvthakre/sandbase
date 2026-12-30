# LEGO.com Store Event API: pricing, parameters and code examples

`lego/store-event` · data API · LEGO.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/lego-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=lego%2Fstore-event#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Detail for an event from store_events or store.events.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=lego%2Fstore-event#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=lego%2Fstore-event#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "lego/store-event", "url_key": "lbr-26-store-celebrations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('lego/store-event', {'url_key': 'lbr-26-store-celebrations'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("lego/store-event", {
  "url_key": "lbr-26-store-celebrations"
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
	result, err := c.Run(ctx, "lego/store-event", sandbase.Params{
		"url_key": "lbr-26-store-celebrations",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/lego/store-event` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A lego.com event page URL (/<locale>/stores/events/<url_key> or /stores/events/<url_key>).  |
| `locale` | string |  | Storefront locale sent as the x-locale header (language-REGION, e.g. en-US, en-GB, de-DE, fr-CA). Selects currency, price, availability and the regional SKU. Verified live: en-US and en-GB. Pattern:…  |
| `url_key` | string |  | Event key, e.g. lbr-little-builder-classes. Pattern: ^[a-z0-9][a-z0-9-]*$.  |

## Details

This API retrieves full details for a single in-store LEGO event using its event URL or URL key. It returns descriptive headings, body copy in both HTML and plain text formats, header image dimensions, and associated store links. You can also provide an optional locale to fetch regional event descriptions and URLs.

### Use cases

- Displaying full event schedules and participation guidelines for a specific retail store promotion.
- Extracting participating store URLs and sign-up links referenced within an event announcement.
- Rendering event promotional banners using the returned image dimensions and CDN asset URLs.
- Fetching localized event descriptions when navigating from regional store listings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/lego/store-event" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url_key": "lbr-26-store-celebrations"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `locale` | string | No | Storefront locale sent as the x-locale header (language-REGION, e.g. en-US, en-GB, de-DE, fr-CA). Selects currency, price, availability and the regional SKU. Verified live: en-US and en-GB. Pattern: ^[a-zA-Z]{2}-[a-zA-Z]{2}$. |
| `url` | string | No | A lego.com event page URL (/<locale>/stores/events/<url_key> or /stores/events/<url_key>). |
| `url_key` | string | No | Event key, e.g. lbr-little-builder-classes. Pattern: ^[a-z0-9][a-z0-9-]*$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "body_html": "<p><b>GRAND OPENING EVENTS </b></p>\n\n<p>Check back throughout the year as we celebrate LEGO® Store openings across the United States and Canada!  </p>\n\n<p>Jo...",
  "body_text": "GRAND OPENING EVENTS\nCheck back throughout the year as we celebrate LEGO® Store openings across the United States and Canada!\nJoin us for a grand opening wee...",
  "event_id": "blt71f9f78f5379d057",
  "heading": "Grand Opening & Store Anniversary Events",
  "image": {
    "height": 720,
    "url": "https://www.lego.com/cdn/cs/set/assets/blt05073f310512b08f/LBR2642_New_Store_Digital_Asset-ALL_STORES-1280x720_Event.jpg?fit=crop&format=jpg&quality=80&width...",
    "width": 1280
  },
  "links": [
    "https://www.lego.com/en-us/stores/store/town-center-crossing"
  ],
  "locale": "en-US",
  "observed_at_ms": 1798477381750,
  "sub_heading": "Celebrate our new 2026 openings and one-year milestones with us!",
  "url": "https://www.lego.com/en-us/stores/events/lbr-26-store-celebrations",
  "url_key": "lbr-26-store-celebrations"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `event_id` | Internal unique identifier string for the store event. |
| `heading` | Primary title or headline of the store event. |
| `sub_heading` | Secondary descriptive headline accompanying the main event title. |
| `body_html` | Full event description and schedule formatted as HTML markup. |
| `body_text` | Full event description and schedule converted to unformatted plain text. |
| `image.url` | Full URL of the event's promotional image hosted on the CDN. |
| `links[]` | List of URLs extracted from the event body, typically pointing to participating store pages. |
| `observed_at_ms` | Timestamp in milliseconds indicating when the event data was retrieved. |
| `url_key` | Slug identifier used in the event's page path. |

### Notes

- Events can be queried either by passing the `url_key` slug or the full event page `url`.
- The `locale` parameter accepts a language-region code formatted like `en-US` or `en-GB` to return region-specific URLs and copy.
- Event keys can be discovered for a particular location using [lego/store](store.md) or listed across locations with [lego/store-events](store-events.md).
- Data comes from LEGO.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/lego/store-event.json`](../../../catalog/models/lego/store-event.json) · Store page: https://www.sandbase.ai/model/lego/store-event
