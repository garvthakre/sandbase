# Wowhead Guide Get API: pricing, parameters and code examples

`wowhead/guide-get` · data API · Wowhead · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wowhead.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wowhead%2Fguide-get#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read a public Wowhead guide (class, build, leveling or any other category) with its complete authored body markup, author, publication/change timestamps and game version.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wowhead%2Fguide-get#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wowhead%2Fguide-get#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wowhead/guide-get", "url": "https://www.wowhead.com/guide/reputation/achievements/the-exalted-an-overview-of-all-reputations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wowhead/guide-get', {'url': 'https://www.wowhead.com/guide/reputation/achievements/the-exalted-an-overview-of-all-reputations'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wowhead/guide-get", {
  "url": "https://www.wowhead.com/guide/reputation/achievements/the-exalted-an-overview-of-all-reputations"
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
	result, err := c.Run(ctx, "wowhead/guide-get", sandbase.Params{
		"url": "https://www.wowhead.com/guide/reputation/achievements/the-exalted-an-overview-of-all-reputations",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wowhead/guide-get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Url.  |

## Details

This API retrieves the full content and metadata of a public Wowhead guide. It returns the raw authored markup, author details, publication and update timestamps, multi-page navigation lists, and any talent builds referenced in the text. It requires the URL of the guide as input.

### Use cases

- Extract talent build import strings from class guides to import into in-game tools or addons.
- Render complete guide text and formatting in an external community portal or application.
- Monitor guide revision dates to alert players when class or leveling recommendations update.
- Map out multi-page guide hierarchies using the page navigation list.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wowhead/guide-get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.wowhead.com/guide/reputation/achievements/the-exalted-an-overview-of-all-reputations"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Url. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "author": "Wowhead",
  "body_markup": "[toc]This guide provides an overview of all the factions in the game to help you work towards your [title=77], [title=308] and [title=629] titles, and the [i...",
  "builds": [],
  "data_env": 1,
  "description": "This guide provides an overview of all the factions in the game to help you work towards your Pureheart Courser mount. We've provided summaries of each facti...",
  "id": 12,
  "observed_at_ms": 1798442640505,
  "pages": [],
  "published_at": "2011-07-20T02:51:08-05:00",
  "title": "The Exalted: An Overview of all Reputations",
  "updated_at": "2025-04-03T13:43:14-05:00",
  "url": "https://www.wowhead.com/guide/reputation/achievements/the-exalted-an-overview-of-all-reputations"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `author` | Username or organization name credited with authoring the guide. |
| `body_markup` | Complete authored guide text containing formatting and Wowhead bracketed tags. |
| `builds` | List of talent builds extracted from the guide, including calculator links and Blizzard import strings. |
| `data_env` | Integer identifying the Wowhead data environment or game version. |
| `description` | Brief summary or excerpt describing the guide's topic. |
| `id` | Unique numeric identifier for the guide. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the guide data was captured. |
| `pages` | List of related sub-pages and section links for multi-page guides. |
| `published_at` | ISO 8601 timestamp with timezone offset indicating the initial publication time. |
| `updated_at` | ISO 8601 timestamp with timezone offset indicating when the guide was last revised. |

### Notes

- Both canonical guide URLs and legacy `/guides/{slug}` URLs are accepted and automatically resolve to the canonical guide.
- For standalone or single-page guides without exported talent data, the `pages` and `builds` lists will be empty arrays.
- You can discover guide URLs to pass to this endpoint using [wowhead/guides-search](guides-search.md).
- User comments and discussion threads associated with a guide are retrieved separately via [wowhead/comments-list](comments-list.md).
- Data comes from Wowhead and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wowhead/guide-get.json`](../../../catalog/models/wowhead/guide-get.json) · Store page: https://www.sandbase.ai/model/wowhead/guide-get
