# law.co.il Coverage Latest Feed API: pricing, parameters and code examples

`law-co-il/coverage-latest-feed` · data API · law.co.il · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/law-co-il.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=law-co-il%2Fcoverage-latest-feed#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Poll for new rulings, news, articles or legislation.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=law-co-il%2Fcoverage-latest-feed#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=law-co-il%2Fcoverage-latest-feed#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "law-co-il/coverage-latest-feed"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('law-co-il/coverage-latest-feed', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("law-co-il/coverage-latest-feed", {});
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
	result, err := c.Run(ctx, "law-co-il/coverage-latest-feed", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/law-co-il/coverage-latest-feed` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `section` | string |  | Section.  |

## Details

Returns the 10 most recent entries published in a specified section of law.co.il. It requires a target section name as an input parameter and returns feed metadata alongside article summaries, case numbers, and direct links.

### Use cases

- Check for newly published legal rulings or articles in a specific category.
- Trigger automated alerts when new content appears in the computer law section.
- Display a live feed of recent legal decisions within an internal dashboard.
- Detect whether a section has updated before initiating a full historical crawl.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/law-co-il/coverage-latest-feed" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `section` | string | No | Section. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "feed_title": "law.co.il - פסקי דין",
  "items": [
    {
      "case_number": "ת\"א 42323-04-22",
      "categories": [
        "אחריות ספקים"
      ],
      "path": "/computer-law/2026/12/28/biton-v-google-llc/",
      "published_at": "2026-12-28T13:26:32+00:00",
      "section": "computer-law",
      "slug": "biton-v-google-llc",
      "summary": "התובע מבקש לרתום את ביהמ\"ש לאשרר תרגיל חקירה שיצר, כדי לאשש חשד על פרופילים פיקטיביים, חלף הבאת ראיות עצמאיות (החלטה, שלום בת-ים, השופטת אידית קליימן-בלק, 21...",
      "title": "ת\"א 42323-04-22 ביטון נ' Google LLC",
      "url": "https://www.law.co.il/computer-law/2026/12/28/biton-v-google-llc/"
    }
  ],
  "last_build_at": "2026-12-28T13:26:32+00:00",
  "observed_at_ms": 1798473388598,
  "section": "computer-law",
  "source_url": "https://www.law.co.il/rss/computer-law/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `feed_title` | The display name of the RSS feed channel. |
| `last_build_at` | ISO 8601 timestamp representing when the feed was last updated by the source. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the feed was fetched. |
| `items[].title` | Headline or legal case title of the published item. |
| `items[].case_number` | Formal court case identifier associated with the ruling. |
| `items[].published_at` | ISO 8601 timestamp marking when the item was published. |
| `items[].categories` | List of topic tags and category labels assigned to the entry. |
| `items[].summary` | Text excerpt summarizing the case facts, decision, or news item. |
| `items[].url` | Full web URL linking to the original publication on law.co.il. |

### Notes

- The endpoint returns a fixed set of the 10 most recent items and does not support pagination parameters.
- To access historical records or retrieve older content beyond the latest 10 items, use [law-co-il/rulings-list-items](rulings-list-items.md).
- The `section` parameter accepts slug identifiers like `computer-law` to target specific legal topics.
- Data comes from law.co.il and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/law-co-il/coverage-latest-feed.json`](../../../catalog/models/law-co-il/coverage-latest-feed.json) · Store page: https://www.sandbase.ai/model/law-co-il/coverage-latest-feed
