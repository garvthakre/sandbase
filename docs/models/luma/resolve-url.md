# Luma URL Resolution API: pricing, parameters and code examples

`luma/resolve-url` · data API · Luma · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/luma.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=luma%2Fresolve-url#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Look up any Luma URL or slug to retrieve its underlying entity type, internal API ID, title, and description for events, calendars, or places.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=luma%2Fresolve-url#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=luma%2Fresolve-url#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "luma/resolve-url", "slug": "mtpl1vvd"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('luma/resolve-url', {'slug': 'mtpl1vvd'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("luma/resolve-url", {
  "slug": "mtpl1vvd"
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
	result, err := c.Run(ctx, "luma/resolve-url", sandbase.Params{
		"slug": "mtpl1vvd",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/luma/resolve-url` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `slug` | string | yes | Luma slug (e.g. ai, nyc) or full luma.com/lu.ma URL.  |

## Details

This API resolves any Luma URL or slug to its underlying resource type, identifier, and summary metadata. It takes a single slug or full Luma URL string and returns the target entity's kind, internal API ID, title, and description.

### Use cases

- Identify whether an incoming Luma link points to an event, calendar, place, or category before fetching additional details.
- Extract the internal API ID of an event from a user-submitted short URL or custom slug.
- Display preview metadata such as title and description when users paste Luma links into a form.
- Validate and normalize various Luma URL formats into canonical URLs and entity types.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/luma/resolve-url" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "mtpl1vvd"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | Yes | Luma slug (e.g. ai, nyc) or full luma.com/lu.ma URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_id": "evt-xLkzvlmdgoccbKT",
  "description": "Join us for our NJ FAST Powered by Plug and Play Batch 5 Expo. This event will be to show off all the progress made by the incredible founders who participat...",
  "event_count": null,
  "kind": "event",
  "name": "NJ FAST Expo 2026",
  "slug": "mtpl1vvd",
  "source_url": "https://api2.luma.com/url?url=mtpl1vvd",
  "url": "https://luma.com/mtpl1vvd"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `api_id` | The internal Luma identifier for the resolved resource, such as an event ID prefixed with evt-. |
| `description` | A text summary or description of the resolved resource. |
| `event_count` | The count of events associated with the resource, or null if not applicable to the resource type. |
| `kind` | The entity type of the resolved URL, such as event, calendar, place, or category. |
| `name` | The display title or name of the resolved entity. |
| `slug` | The clean URL path identifier for the resource. |
| `source_url` | The backend lookup endpoint used to resolve the provided slug or link. |
| `url` | The canonical web URL for the resource on luma.com. |

### Notes

- Accepts either a short slug (such as 'mtpl1vvd' or 'nyc') or a full URL with domains like 'lu.ma' or 'luma.com'.
- Fields like 'event_count' return null when the resolved 'kind' is an individual event rather than a collection or location.
- If the resolved resource is a city place, you can explore related locations using [luma/list-discover-places](list-discover-places.md) or browse upcoming listings using [luma/discover-events](discover-events.md).
- Data comes from Luma and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/luma/resolve-url.json`](../../../catalog/models/luma/resolve-url.json) · Store page: https://www.sandbase.ai/model/luma/resolve-url
