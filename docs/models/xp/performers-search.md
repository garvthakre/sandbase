# XP Performers Search API: pricing, parameters and code examples

`xp/performers-search` · data API · XP · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/xp.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=xp%2Fperformers-search#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Find an artist, team or comedian on XP by name (fuzzy, popular ones first) or league.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=xp%2Fperformers-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=xp%2Fperformers-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "xp/performers-search"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('xp/performers-search', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("xp/performers-search", {});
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
	result, err := c.Run(ctx, "xp/performers-search", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/xp/performers-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `name` | string |  | Performer name, fuzzy.  |
| `limit` | number |  | Most results per page, 1 to 100. XP's default is 50.  |
| `cursor` | string |  | next_cursor from the previous page. XP keeps a cursor for 5 minutes.  |
| `league` | string |  | League, such as NBA or NFL.  |

## Details

This API searches for performers such as artists, sports teams, and comedians, returning their profile identifiers and upcoming event counts. It accepts optional filters for fuzzy name searches and sports leagues, along with cursor-based pagination parameters.

### Use cases

- Search for an artist or comedian by name to retrieve their performer ID.
- Filter sports teams by league name, such as NBA or NFL.
- Check if an artist has scheduled upcoming events before fetching detailed dates.
- Build a performer autocomplete search bar for a ticketing application.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/xp/performers-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `name` | string | No | Performer name, fuzzy. |
| `league` | string | No | League, such as NBA or NFL. |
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
  "next_cursor": "MTtJxyP0h2B7ImZwIjoiNDQxMzZmYTM1NWIzNjc4YSIsImlkIjozMzAzMSwic29ydCI6Im5hbWUiLCJzb3J0X3ZhbHVlIjoiMTAyLjEgazEwMiBzZWNyZXQgc2hvdyAjMiIsInRzIjoxNzk4NDc1NDQ2fQ",
  "performers": [
    {
      "event_count": 0,
      "id": "prf_xyejp9vvmp2hdbrk",
      "league": null,
      "name": "007 - The Music of James Bond"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `attribution.source` | The name of the upstream ticketing platform providing the catalog data. |
| `attribution.source_url` | Web address of the source ticketing platform. |
| `attribution.note` | Attribution and purchasing notice provided by the data source. |
| `has_more` | Boolean indicating whether more results are available on subsequent pages. |
| `next_cursor` | Opaque pagination token for retrieving the next page of results, valid for 5 minutes. |
| `performers[].id` | Unique performer identifier prefixed with prf_. |
| `performers[].name` | Display name of the performer, band, or team. |
| `performers[].league` | Associated sports league code, or null if not applicable. |
| `performers[].event_count` | Integer count of future scheduled events for this performer. |

### Notes

- Page size is controlled by the limit parameter (1 to 100, default 50), and pagination cursors expire after 5 minutes.
- Pass a performer's id into the performer_ids parameter of [xp/events-search](events-search.md) to retrieve their upcoming event dates and venues.
- The name filter performs fuzzy matching and automatically ranks more popular performers first.
- Data comes from XP and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/xp/performers-search.json`](../../../catalog/models/xp/performers-search.json) · Store page: https://www.sandbase.ai/model/xp/performers-search
