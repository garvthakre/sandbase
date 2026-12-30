# XP Venues Search API: pricing, parameters and code examples

`xp/venues-search` · data API · XP · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/xp.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=xp%2Fvenues-search#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Find a venue on XP by name (fuzzy, popular ones first), city, state or country.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=xp%2Fvenues-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=xp%2Fvenues-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "xp/venues-search"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('xp/venues-search', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("xp/venues-search", {});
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
	result, err := c.Run(ctx, "xp/venues-search", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/xp/venues-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `city` | string |  | Exact city name.  |
| `name` | string |  | Venue name, fuzzy.  |
| `limit` | number |  | Most results per page, 1 to 100. XP's default is 50.  |
| `cursor` | string |  | next_cursor from the previous page. XP keeps a cursor for 5 minutes.  |
| `state_code` | string |  | Two-letter US state or Canadian province code, such as NY.  |
| `country_code` | string |  | Two-letter ISO country code, such as US.  |

## Details

This API returns event venues from the XP catalog matching search and geographic filters. It accepts optional parameters including fuzzy venue name, exact city, two-letter state or province code, and two-letter country code. Each result contains the venue name, unique identifier, geographic location, and timezone.

### Use cases

- Resolve a venue name to an XP venue identifier for downstream event queries.
- List all indexed entertainment venues within a specific city or country.
- Power a venue autocomplete search field using fuzzy name matching.
- Look up the IANA timezone for a venue to display local event times accurately.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/xp/venues-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `name` | string | No | Venue name, fuzzy. |
| `city` | string | No | Exact city name. |
| `state_code` | string | No | Two-letter US state or Canadian province code, such as NY. |
| `country_code` | string | No | Two-letter ISO country code, such as US. |
| `limit` | number | No | Most results per page, 1 to 100. XP's default is 50. |
| `cursor` | string | No | next_cursor from the previous page. XP keeps a cursor for 5 minutes. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": {
    "note": "XP's event catalog. Tickets are bought only from XP; Firecrawl is not a party to the purchase.",
    "source": "XP",
    "source_url": "https://xp.tickets"
  },
  "has_more": true,
  "next_cursor": "QhaVSuyzxkN7ImZwIjoiNDQxMzZmYTM1NWIzNjc4YSIsImlkIjozOTI3MCwic29ydCI6Im5hbWUiLCJzb3J0X3ZhbHVlIjoiMTExMSBuaWdodGNsdWIiLCJ0cyI6MTc5ODQ3NTQ0Nn0",
  "venues": [
    {
      "city": "Tilburg",
      "country_code": "NL",
      "id": "vnu_524rrra7xa5t63fy",
      "name": "013 De Plint - Tilburg Parking",
      "state_code": null,
      "timezone": "Europe/Amsterdam"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `venues[].id` | Unique venue identifier starting with the 'vnu_' prefix. |
| `venues[].name` | Full display name of the venue. |
| `venues[].city` | City name where the venue is located. |
| `venues[].state_code` | Two-letter US state or Canadian province code, or null if not applicable. |
| `venues[].country_code` | Two-letter ISO 3166-1 alpha-2 country code. |
| `venues[].timezone` | IANA timezone identifier for the venue's local time. |
| `has_more` | Boolean flag indicating if additional result pages exist. |
| `next_cursor` | Opaque pagination token to pass as cursor in the next request. |
| `attribution.source` | Data source name for attribution requirements. |

### Notes

- Results are paginated using cursor tokens; each `next_cursor` expires after 5 minutes.
- The `limit` parameter accepts integers between 1 and 100, with a default of 50 results per page.
- You can pass the returned venue `id` as `venue_ids` to [xp/events-search](events-search.md) to find events at that location.
- Data comes from XP and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/xp/venues-search.json`](../../../catalog/models/xp/venues-search.json) · Store page: https://www.sandbase.ai/model/xp/venues-search
