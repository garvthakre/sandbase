# Can I use News and Announcements API: pricing, parameters and code examples

`caniuse/list-news` · data API · Can I use · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/can-i-use.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=caniuse%2Flist-news#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

See recently added features and announcements on caniuse.com.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=caniuse%2Flist-news#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=caniuse%2Flist-news#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "caniuse/list-news"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('caniuse/list-news', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("caniuse/list-news", {});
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
	result, err := c.Run(ctx, "caniuse/list-news", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/caniuse/list-news` with the body above minus `model`.

## Details

This API returns recent site announcements and newly added web platform features from caniuse.com. It requires no query parameters or request body.

### Use cases

- Displaying a timeline of newly added web features in a developer dashboard.
- Triggering alerts when caniuse.com adds tracking for a new browser capability.
- Extracting feature identifiers to monitor emerging CSS and JavaScript specifications.
- Archiving caniuse.com platform updates and release announcements.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/caniuse/list-news" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "date": "Mar 5, 2026",
      "description_html": "<a href=\"https://caniuse.com/loading-lazy-media\">Lazy loading via attribute for video & audio</a>: <p>The <code>loading</code> attribute on video &amp; audio...",
      "feature_ids": [
        "loading-lazy-media"
      ],
      "title": "New feature: Lazy loading via attribute for video & audio"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of recent news posts and newly tracked feature announcements. |
| `items[].date` | Publication date of the news entry, formatted as a string like 'Mon DD, YYYY'. |
| `items[].description_html` | HTML string containing the announcement text, links, and formatting. |
| `items[].feature_ids[]` | Can I use feature slug identifiers linked to this announcement, if any. |
| `items[].title` | Title or headline of the news entry. |

### Notes

- This endpoint takes no request parameters and returns a fixed list of recent news items without pagination.
- Entries regarding general site updates may contain an empty items[].feature_ids array.
- Feature slugs retrieved from items[].feature_ids can be queried directly using [caniuse/get-feature](get-feature.md).
- Data comes from Can I use and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/caniuse/list-news.json`](../../../catalog/models/caniuse/list-news.json) · Store page: https://www.sandbase.ai/model/caniuse/list-news
