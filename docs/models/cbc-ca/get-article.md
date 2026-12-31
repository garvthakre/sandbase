# CBC News Article Details API: pricing, parameters and code examples

`cbc-ca/get-article` · data API · CBC News · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cbc-news.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cbc-ca%2Fget-article#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Full text, exact timestamps and correction history of a story found by search_articles or list_articles, or of a pasted cbc.ca article URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cbc-ca%2Fget-article#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cbc-ca%2Fget-article#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cbc-ca/get-article", "source_id": "9.7378332"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cbc-ca/get-article', {'source_id': '9.7378332'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cbc-ca/get-article", {
  "source_id": "9.7378332"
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
	result, err := c.Run(ctx, "cbc-ca/get-article", sandbase.Params{
		"source_id": "9.7378332",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cbc-ca/get-article` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `source_id` | string | yes | CBC dotted source id (`9.7378332`) or a cbc.ca article URL ending in `-<id>`.  |

## Details

This API retrieves the complete content, metadata, and correction history for an individual CBC News article. It requires a single identifier: either a dotted CBC source ID or a full cbc.ca article URL. The returned payload includes the headline, plain text and block-structured body content, embedded media, categorization tags, and revision timestamps.

### Use cases

- Extract the full article body and paragraph blocks for content archival or text analysis.
- Inspect formal post-publication corrections and clarifications along with their exact timestamps.
- Retrieve embedded image URLs, captions, and video durations associated with a news story.
- Resolve a pasted cbc.ca article URL into structured metadata, taxonomy concepts, and author credits.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cbc-ca/get-article" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"source_id": "9.7378332"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `source_id` | string | Yes | CBC dotted source id (`9.7378332`) or a cbc.ca article URL ending in `-<id>`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "authors": [],
  "body": {
    "blocks": [
      {
        "tag": "p",
        "text": "A 42-year-old man killed while riding a roller-coaster at Six Flags Over Georgia was thrown from his seat and struck other patrons before landing below the r..."
      }
    ],
    "contains_audio": false,
    "contains_photogallery": false,
    "contains_video": true,
    "embeds": [
      {
        "caption": "The Goliath roller-coaster towers above the park, standing 61 metres tall at its highest peak.",
        "credit": "Mike Stewart/The Associated Press",
        "duration_s": null,
        "kind": "polopoly_image",
        "media_type": null,
        "source_id": "f402ce0f-c8f3-48e1-80c4-e8711bb43940",
        "title": "US Roller Coaster Death",
        "url": "https://i.cbc.ca/ais/f402ce0f-c8f3-48e1-80c4-e8711bb43940,1791942685232/full/max/0/default.jpg"
      }
    ],
    "text": "A 42-year-old man killed while riding a roller-coaster at Six Flags Over Georgia was thrown from his seat and struck other patrons before landing below the r..."
  },
  "byline": "The Associated Press",
  "categories": [
    {
      "id": 20,
      "name": "News",
      "path": "News",
      "slug": "news"
    }
  ],
  "clarifications": [],
  "concepts": [
    {
      "path": "The Americas/North America/Canada",
      "type": "location"
    }
  ],
  "corrections": [
    {
      "at": "2026-10-13T17:39:03.920Z",
      "at_ms": 1791913143920,
      "text": "An earlier version of this story said Six Flags Over Georgia was located in Austell, Ga. In fact, the amusement park is located in Mableton, Ga."
    }
  ],
  "deck": "Montreal's La Ronde, until recently a Six Flags park, temporarily shut its Goliath ride",
  "description": "A 42-year-old man killed while riding a roller-coaster at Six Flags Over Georgia was thrown from his seat and struck other patrons before landing below the r...",
  "editorial_source": "With files from CBC News",
  "external_links": [],
  "flag": null,
  "highlights": null,
  "id": 7378332,
  "image_url": "https://i.cbc.ca/ais/0efa547b-4fba-4702-8ac0-35a6f69b6155,1791859585209/full/max/0/default.jpg?im=Crop%2Crect%3D%280%2C210%2C4032%2C2268%29%3B",
  "language": "en",
  "observed_at_ms": 1798472980592,
  "published_at": "2026-10-13T03:03:47.856Z",
  "published_at_ms": 1791860627856,
  "related_links": [
    {
      "title": "Amusement ride accidents are spectacular, but experts say they're rare",
      "type": "story",
      "url": "https://www.cbc.ca/news/business/amusement-ride-safety-canada-us-1.4224353"
    }
  ],
  "section": {
    "label": "World",
    "path": "news/world"
  },
  "source_id": "9.7378332",
  "tags": [
    {
      "name": "Canada's Wonderland",
      "type": "company"
    }
  ],
  "title": "Roller-coaster fatality in Georgia leads to temporary closure of 3 rides at Canadian parks",
  "type": "story",
  "updated_at": "2026-10-14T02:58:46.874Z",
  "updated_at_ms": 1791946726874,
  "url": "https://www.cbc.ca/news/world/roller-coaster-six-flags-georgia-death-9.7378332",
  "word_count": 959
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The main headline of the article. |
| `deck` | A secondary headline or summary deck displayed below the title. |
| `body.text` | The entire article body formatted as a single plain text string. |
| `body.blocks[]` | Ordered content elements that make up the article, each containing an HTML tag type and text. |
| `body.embeds[].url` | Direct URL for an embedded image, related story link, or video player item. |
| `published_at` | Original publication instant formatted as an RFC 3339 UTC timestamp. |
| `updated_at` | Timestamp of the most recent article modification in RFC 3339 UTC format. |
| `corrections[].text` | Notice explaining an editorial correction made to the article after publication. |
| `tags[].name` | Name of an assigned subject, organization, or location tag. |
| `word_count` | Total number of words contained within the article body. |

### Notes

- The `source_id` parameter accepts both dotted numeric IDs (e.g., `9.7378332` or legacy `1.633085`) and full cbc.ca URLs ending in `-<id>`.
- An unrecognized or invalid article identifier returns a `not_found` error response.
- To find article source IDs, query [cbc-ca/search-articles](search-articles.md) or retrieve recent content via [cbc-ca/list-articles](list-articles.md).
- Data comes from CBC News and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cbc-ca/get-article.json`](../../../catalog/models/cbc-ca/get-article.json) · Store page: https://www.sandbase.ai/model/cbc-ca/get-article
