# Arch Linux List News API: pricing, parameters and code examples

`archlinux/list-news` · data API · Arch Linux · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/arch-linux.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=archlinux%2Flist-news#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Checking latest Arch Linux announcements, breaking upgrade notices, and manual intervention steps.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=archlinux%2Flist-news#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=archlinux%2Flist-news#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "archlinux/list-news"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('archlinux/list-news', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("archlinux/list-news", {});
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
	result, err := c.Run(ctx, "archlinux/list-news", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/archlinux/list-news` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of news items to return (default 10).  |

## Details

This API retrieves recent official Arch Linux news announcements and manual intervention notices from the archlinux.org feed. It accepts an optional numeric limit parameter to control how many entries are returned. Each entry contains the article title, publication date, summary, and link to the full announcement.

### Use cases

- Checking for manual intervention instructions required before running pacman system updates.
- Displaying the latest Arch Linux maintenance notices and security bulletins in a developer dashboard.
- Sending automated notifications to team chat channels when critical distribution news is published.
- Gathering article URLs to fetch complete text for specific breaking change reports.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/archlinux/list-news" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of news items to return (default 10). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "feed_url": "https://archlinux.org/feeds/news/",
  "items": [
    {
      "author": null,
      "pub_date": "Thu, 24 Dec 2026 19:10:55 +0000",
      "summary": "Check your pacman -Qi gcc-libs \"Required By\" section. If there are still AUR packages depending on them please point their maintainer to this news item. gcc-...",
      "title": "gcc-libs to be replaced by libgcc, libstdc++, etc. by next gcc release",
      "url": "https://archlinux.org/news/gcc-libs-to-be-replaced-by-libgcc-libstdc-etc-by-next-gcc-release/"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `feed_url` | The source URL of the Arch Linux news feed. |
| `items` | A list of recent news announcement entries. |
| `items[].author` | The author of the news post, or null if no author is listed. |
| `items[].pub_date` | The publication timestamp in RFC 2822 date format with UTC offset. |
| `items[].summary` | A text excerpt summarizing the news article or advisory. |
| `items[].title` | The headline of the announcement. |
| `items[].url` | The web URL pointing to the full announcement on archlinux.org. |

### Notes

- The `limit` parameter is optional and defaults to 10 items if omitted.
- Dates in `items[].pub_date` are formatted according to RFC 2822 standards (e.g., 'Thu, 24 Dec 2026 19:10:55 +0000').
- You can retrieve full story content using [archlinux/get-news-article](get-news-article.md).
- Data comes from Arch Linux and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/archlinux/list-news.json`](../../../catalog/models/archlinux/list-news.json) · Store page: https://www.sandbase.ai/model/archlinux/list-news
