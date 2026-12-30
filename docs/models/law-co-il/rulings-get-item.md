# law.co.il Rulings Get Item API: pricing, parameters and code examples

`law-co-il/rulings-get-item` · data API · law.co.il · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/law-co-il.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=law-co-il%2Frulings-get-item#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pass a card's url (or its path) from search, list_items or latest_feed.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=law-co-il%2Frulings-get-item#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=law-co-il%2Frulings-get-item#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "law-co-il/rulings-get-item", "url": "https://www.law.co.il/computer-law/2026/12/28/biton-v-google-llc/"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('law-co-il/rulings-get-item', {'url': 'https://www.law.co.il/computer-law/2026/12/28/biton-v-google-llc/'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("law-co-il/rulings-get-item", {
  "url": "https://www.law.co.il/computer-law/2026/12/28/biton-v-google-llc/"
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
	result, err := c.Run(ctx, "law-co-il/rulings-get-item", sandbase.Params{
		"url": "https://www.law.co.il/computer-law/2026/12/28/biton-v-google-llc/",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/law-co-il/rulings-get-item` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Item URL (https://www.law.co.il/{section}/{yyyy}/{mm}/{dd}/{slug}/) or the same path starting with '/'.  |

## Details

This API retrieves full details for a single law.co.il article or ruling. It accepts an item URL or relative path and returns parsed case numbers, party names, editorial summaries, decision metadata, linked judgment PDFs, and related articles.

### Use cases

- Download original court ruling PDFs associated with a specific case summary.
- Extract structured legal metadata such as court names, presiding judges, and decision dates.
- Display the full editorial text and topic tags for an individual legal article.
- Map plaintiff and defendant entities from Israeli technology law rulings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/law-co-il/rulings-get-item" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.law.co.il/computer-law/2026/12/28/biton-v-google-llc/"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Item URL (https://www.law.co.il/{section}/{yyyy}/{mm}/{dd}/{slug}/) or the same path starting with '/'. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "author": {
    "name": "עו\"ד טל קפלן",
    "url": "https://www.law.co.il/lawyers/tal-kaplan/"
  },
  "body_text": "התובע מבקש לרתום את ביהמ\"ש לאשרר תרגיל חקירה שיצר, כדי לאשש חשד על פרופילים פיקטיביים, חלף הבאת ראיות עצמאיות (החלטה, שלום בת-ים, השופטת אידית קליימן-בלק, 21...",
  "case_number": "ת\"א 42323-04-22",
  "decision": {
    "court": "שלום בת-ים",
    "decided_on": "2026-12-21",
    "judges": "השופטת אידית קליימן-בלק",
    "kind": "החלטה"
  },
  "documents": [
    {
      "label": "עיון במסמך",
      "url": "https://www.law.co.il/media/computer-law/biton36.pdf"
    }
  ],
  "headline": "התובע מבקש לרתום את ביהמ\"ש לאשרר תרגיל חקירה שיצר, כדי לאשש חשד על פרופילים פיקטיביים, חלף הבאת ראיות עצמאיות (החלטה, שלום בת-ים, השופטת אידית קליימן-בלק, 21...",
  "observed_at_ms": 1798476699209,
  "parties": {
    "defendant": "Google LLC",
    "plaintiff": "ביטון"
  },
  "path": "/computer-law/2026/12/28/biton-v-google-llc/",
  "published_at": "2026-12-28T15:26:32+02:00",
  "reading_time": "דקה אחת",
  "related": [
    {
      "section": "computer-law",
      "title": "ת\"א 54965-12-23 ברסלר נ' יוחאי",
      "url": "https://www.law.co.il/computer-law/2026/10/21/bressler-v-yohai/"
    }
  ],
  "section": "computer-law",
  "slug": "biton-v-google-llc",
  "source_url": "https://www.law.co.il/computer-law/2026/12/28/biton-v-google-llc/",
  "title": "ת\"א 42323-04-22 ביטון נ' Google LLC",
  "topics": [
    {
      "name": "אחריות ספקים",
      "slug": "suppliers-liability"
    }
  ],
  "url": "https://www.law.co.il/computer-law/2026/12/28/biton-v-google-llc/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `case_number` | The court docket or case identification number in standard Israeli format. |
| `parties.plaintiff` | The name of the plaintiff identified in the court proceedings. |
| `parties.defendant` | The name of the defendant identified in the court proceedings. |
| `decision.decided_on` | The date the decision or judgment was rendered, formatted as YYYY-MM-DD. |
| `decision.court` | The specific court that issued the ruling. |
| `documents[].url` | Direct URL to the original court judgment PDF file. |
| `body_text` | The complete editorial summary and analysis of the ruling as plain text. |
| `published_at` | The publication timestamp of the article in ISO 8601 format with timezone offset. |
| `topics[].slug` | URL slug identifying the legal classification or topic category. |

### Notes

- Input URLs can be full URLs starting with 'https://www.law.co.il/' or absolute paths beginning with '/'.
- Item URLs and paths can be obtained using [law-co-il/rulings-search](rulings-search.md) or [law-co-il/rulings-list-items](rulings-list-items.md).
- Court judgment PDF filenames under '/media/computer-law/' do not match the article slug and must be retrieved directly from the 'documents' field.
- Submitting a URL or path that does not exist results in a not_found error.
- Data comes from law.co.il and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/law-co-il/rulings-get-item.json`](../../../catalog/models/law-co-il/rulings-get-item.json) · Store page: https://www.sandbase.ai/model/law-co-il/rulings-get-item
