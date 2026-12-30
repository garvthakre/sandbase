# law.co.il Rulings List Items API: pricing, parameters and code examples

`law-co-il/rulings-list-items` · data API · law.co.il · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/law-co-il.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=law-co-il%2Frulings-list-items#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List publication summaries and legal decisions from law.co.il by section. Fetch paginated entries ordered newest first with optional topic slug filters.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=law-co-il%2Frulings-list-items#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=law-co-il%2Frulings-list-items#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "law-co-il/rulings-list-items", "section": "computer-law"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('law-co-il/rulings-list-items', {'section': 'computer-law'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("law-co-il/rulings-list-items", {
  "section": "computer-law"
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
	result, err := c.Run(ctx, "law-co-il/rulings-list-items", sandbase.Params{
		"section": "computer-law",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/law-co-il/rulings-list-items` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page; pass next_page from the previous response.  |
| `topic` | string |  | Optional topic slug filter (one of the site's topics, e.g. spam-email, ecommerce, privacy-security; also hot-topics). Unknown slugs are not_found. Pattern: ^[a-z0-9-]+$.  |
| `section` | string | yes | Section to list. computer-law is the court rulings archive.  |

## Details

This API retrieves paginated lists of publications from law.co.il ordered newest first, returning 8 entries per page. It requires a target section such as court rulings, news, articles, or legislation, and supports optional filtering by topic slug. It is designed for walking category archives or monitoring recent additions without executing text searches.

### Use cases

- Enumerate recent Israeli computer law court rulings to index newly published legal decisions.
- Track all publications filed under a specific category slug such as 'spam-email' or 'privacy-security'.
- Build a local archive of legislation or legal news items by iterating sequentially across archive pages.
- Fetch latest case summaries and metadata to trigger automated notifications when new rulings appear.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/law-co-il/rulings-list-items" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"section": "computer-law"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page; pass next_page from the previous response. |
| `section` | string | Yes | Section to list. computer-law is the court rulings archive. |
| `topic` | string | No | Optional topic slug filter (one of the site's topics, e.g. spam-email, ecommerce, privacy-security; also hot-topics). Unknown slugs are not_found. Pattern: ^[a-z0-9-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "case_number": "ת\"א 42323-04-22",
      "path": "/computer-law/2026/12/28/biton-v-google-llc/",
      "published_at": "2026-12-28T15:26:32+02:00",
      "reading_time": "דקה אחת",
      "section": "computer-law",
      "slug": "biton-v-google-llc",
      "summary": "התובע מבקש לרתום את ביהמ\"ש לאשרר תרגיל חקירה שיצר, כדי לאשש חשד על פרופילים פיקטיביים, חלף הבאת ראיות עצמאיות (החלטה, שלום בת-ים, השופטת אידית קליימן-בלק, 21...",
      "title": "ת\"א 42323-04-22 ביטון נ' Google LLC",
      "topic": {
        "name": "אחריות ספקים",
        "slug": "suppliers-liability"
      },
      "url": "https://www.law.co.il/computer-law/2026/12/28/biton-v-google-llc/"
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798473388907,
  "page": 1,
  "section": "computer-law",
  "source_url": "https://www.law.co.il/content/items/?page=1&type=computer-law",
  "topic": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of publication records returned for the requested page, containing up to 8 items. |
| `items[].case_number` | The formal court case identifier string associated with the ruling. |
| `items[].published_at` | The publication date and time formatted as an ISO 8601 timestamp with timezone offset. |
| `items[].slug` | URL-safe unique identifier for the individual article or ruling. |
| `items[].topic.name` | The display name of the assigned legal topic category in Hebrew. |
| `items[].topic.slug` | The URL slug identifier for the assigned legal topic category. |
| `next_page` | The 1-based index of the next page to fetch, or null if no further pages exist. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the response was retrieved. |
| `section` | The section identifier matching the requested category, such as 'computer-law'. |

### Notes

- Drive pagination strictly using the integer provided in `next_page`; requesting a page index past the end returns a 500 error.
- The `topic` parameter requires a lowercase alphanumeric slug pattern (`^[a-z0-9-]+$`); submitting an unrecognised topic returns a 404 not found.
- To retrieve full decision texts from item slugs or paths, use the [law-co-il/rulings-get-item](rulings-get-item.md) endpoint.
- For keyword-based queries across legal texts rather than browsing by category, query [law-co-il/rulings-search](rulings-search.md).
- Data comes from law.co.il and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/law-co-il/rulings-list-items.json`](../../../catalog/models/law-co-il/rulings-list-items.json) · Store page: https://www.sandbase.ai/model/law-co-il/rulings-list-items
