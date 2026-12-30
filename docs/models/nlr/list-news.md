# National Laboratory of the Rockies List News API: pricing, parameters and code examples

`nlr/list-news` · data API · National Laboratory of the Rockies · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/national-laboratory-of-the-rockies.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nlr%2Flist-news#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Tracking recent National Laboratory of the Rockies (NLR / NREL) research announcements and news stories.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nlr%2Flist-news#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nlr%2Flist-news#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nlr/list-news"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nlr/list-news', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nlr/list-news", {});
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
	result, err := c.Run(ctx, "nlr/list-news", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nlr/list-news` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum news items to return (default 20, max 100).  |
| `query` | string |  | Optional case-insensitive keyword filter on headline.  |

## Details

This API returns recent news stories and research announcements published by the National Laboratory of the Rockies. Requests can be filtered by headline keywords and configured to control the number of returned results. Each entry contains the story title, publication date, article link, and thumbnail image URL.

### Use cases

- Displaying recent clean energy research headlines on an organizational dashboard.
- Monitoring laboratory press releases for mentions of specific technologies or funding programs.
- Collecting publication dates and links to archive laboratory media releases.
- Embedding NLR news feeds into research portal sidebars.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nlr/list-news" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum news items to return (default 20, max 100). |
| `query` | string | No | Optional case-insensitive keyword filter on headline. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "date": "Dec. 18, 2026",
      "image_url": "https://www.nlr.gov/images/libraries/news/program/2026/20261217-modeling-future-of-hydropower-on-western-grid-glen-canyon-dam-front-tn.webp?sfvrsn=340c6975_2",
      "title": "Modeling the Future of Hydropower on the Western Grid",
      "url": "https://www.nlr.gov/news/detail/program/2026/modeling-the-future-of-hydropower-on-the-western-grid"
    }
  ],
  "source_url": "https://www.nlr.gov/news",
  "total": 3
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of recent news articles and research feature stories. |
| `items[].date` | Publication date of the story formatted as an abbreviated month, day, and year. |
| `items[].image_url` | Direct URL to the featured preview image or thumbnail for the article. |
| `items[].title` | Headline of the news article. |
| `items[].url` | Full web link to the complete article on the NLR website. |
| `source_url` | Web address of the news index page where stories are listed. |
| `total` | Total number of news items returned in the response. |

### Notes

- The `limit` parameter defaults to 20 and supports a maximum value of 100 items.
- The `query` filter performs a case-insensitive keyword match strictly against article titles.
- For scientific reports and papers rather than press releases, use [nlr/list-publications](list-publications.md), or search the entire domain using [nlr/search-site](search-site.md).
- Data comes from National Laboratory of the Rockies and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nlr/list-news.json`](../../../catalog/models/nlr/list-news.json) · Store page: https://www.sandbase.ai/model/nlr/list-news
