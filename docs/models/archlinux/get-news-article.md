# Arch Linux Get News Article API: pricing, parameters and code examples

`archlinux/get-news-article` · data API · Arch Linux · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/arch-linux.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=archlinux%2Fget-news-article#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading the full text of a specific Arch Linux news announcement or manual intervention guide.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=archlinux%2Fget-news-article#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=archlinux%2Fget-news-article#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "archlinux/get-news-article", "url": "https://archlinux.org/news/delays-in-onboarding/"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('archlinux/get-news-article', {'url': 'https://archlinux.org/news/delays-in-onboarding/'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("archlinux/get-news-article", {
  "url": "https://archlinux.org/news/delays-in-onboarding/"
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
	result, err := c.Run(ctx, "archlinux/get-news-article", sandbase.Params{
		"url": "https://archlinux.org/news/delays-in-onboarding/",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/archlinux/get-news-article` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Full archlinux.org news URL or path (e.g. '/news/delays-in-onboarding/' or 'https://archlinux.org/news/delays-in-onboarding/').  |

## Details

This API retrieves the full content of a specific Arch Linux news announcement from archlinux.org. It requires an article URL or path and returns the article title, author metadata, publication date, and body paragraphs.

### Use cases

- Reading manual intervention instructions required before running system package upgrades.
- Displaying official Arch Linux system announcements inside a desktop widget or terminal dashboard.
- Fetching full article text for headlines discovered via news feeds or listing endpoints.
- Archiving plain-text copies of distribution announcements for offline search and documentation.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/archlinux/get-news-article" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://archlinux.org/news/delays-in-onboarding/"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Full archlinux.org news URL or path (e.g. '/news/delays-in-onboarding/' or 'https://archlinux.org/news/delays-in-onboarding/'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "paragraphs": [
    "Onboarding of new users to our GitLab has been slow over the past months, with many new accounts still stuck in the process. We are currently working on reso..."
  ],
  "published_info": "2026-12-08 - David Runge",
  "title": "Delays in onboarding",
  "url": "https://archlinux.org/news/delays-in-onboarding/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The headline of the news article. |
| `published_info` | The publication date and author name formatted as YYYY-MM-DD - Author Name. |
| `url` | The canonical URL of the article on archlinux.org. |
| `paragraphs` | An array of strings representing the body text of the article, split paragraph by paragraph. |
| `paragraphs[]` | A single body paragraph represented as plain text. |

### Notes

- The `url` parameter accepts either a full URL (like `https://archlinux.org/news/delays-in-onboarding/`) or a relative path (like `/news/delays-in-onboarding/`).
- You can discover article paths and headlines to feed into this endpoint using [archlinux/list-news](list-news.md).
- Hyperlinks and rich formatting in the original web page are converted to plain text within the `paragraphs` array.
- Data comes from Arch Linux and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/archlinux/get-news-article.json`](../../../catalog/models/archlinux/get-news-article.json) · Store page: https://www.sandbase.ai/model/archlinux/get-news-article
