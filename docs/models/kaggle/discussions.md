# Kaggle Discussions API: pricing, parameters and code examples

`kaggle/discussions` · data API · Kaggle · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kaggle.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kaggle%2Fdiscussions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Finding discussions, announcements and reports.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kaggle%2Fdiscussions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kaggle%2Fdiscussions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kaggle/discussions"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kaggle/discussions', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kaggle/discussions", {});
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
	result, err := c.Run(ctx, "kaggle/discussions", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kaggle/discussions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page, from 1. With query Kaggle stops at page 500.  |
| `sort` | string |  | hot (default), newest, recent_comments or votes. Pinned topics come first in any order. Not with query.  |
| `query` | string |  | Words to look for. Kaggle orders these results itself, so sort and category cannot be combined with it.  |
| `dataset` | string |  | Only this dataset's topics, as owner/name, e.g. uciml/iris.  |
| `category` | string |  | Part of the site, when none of the three above is given. With competition only writeups works, which keeps solution reports; hackathons refuse it, since Kaggle keeps theirs elsewhere. Not with query.  |
| `benchmark` | string |  | Only this benchmark's topics, as owner/name, e.g. kaggle/chess-text.  |
| `competition` | string |  | Only this competition's topics, e.g. titanic.  |

## Details

Returns a paginated list of Kaggle discussion topics, including author information, comment counts, vote totals, and thread URLs. Results can be filtered by a specific competition, dataset, benchmark, site category, or keyword search. All request parameters are optional, defaulting to hot topics across the entire site.

### Use cases

- Track solution writeups and community strategies for a specific competition.
- Monitor user questions and issues posted under a particular dataset.
- Search across site discussions for mentions of specific machine learning tools or libraries.
- Discover trending and top-voted discussions across Kaggle.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kaggle/discussions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `benchmark` | string | No | Only this benchmark's topics, as owner/name, e.g. kaggle/chess-text. |
| `category` | string | No | Part of the site, when none of the three above is given. With competition only writeups works, which keeps solution reports; hackathons refuse it, since Kaggle keeps theirs elsewhere. Not with query. |
| `competition` | string | No | Only this competition's topics, e.g. titanic. |
| `dataset` | string | No | Only this dataset's topics, as owner/name, e.g. uciml/iris. |
| `page` | number | No | Page, from 1. With query Kaggle stops at page 500. |
| `query` | string | No | Words to look for. Kaggle orders these results itself, so sort and category cannot be combined with it. |
| `sort` | string | No | hot (default), newest, recent_comments or votes. Pinned topics come first in any order. Not with query. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "next_page": 2,
  "observed_at_ms": 1798475552544,
  "page": 1,
  "topics": [
    {
      "author": {
        "name": "José A. Guerrero",
        "tier": "grandmaster",
        "username": "blindape"
      },
      "comments": 36,
      "is_writeup": false,
      "last_comment_at": "2026-12-28T16:09:57.140Z",
      "pinned": false,
      "place": "Novartis - Breast Cancer Progression Prediction",
      "posted_at": "2026-12-27T10:34:23.110103600Z",
      "title": "Yet another data leak competition?",
      "topic_id": 773131,
      "url": "https://www.kaggle.com/competitions/novartis-breastcancer/discussion/773131",
      "votes": 59
    }
  ],
  "total": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of topics returned in the current page. |
| `next_page` | Page number for the next page of results, or null if no further pages exist. |
| `page` | Current page number. |
| `topics[].topic_id` | Unique numeric identifier for the discussion thread. |
| `topics[].title` | Headline title of the discussion topic. |
| `topics[].author.username` | Kaggle username of the topic author. |
| `topics[].author.tier` | Kaggle performance tier of the author, such as master or grandmaster. |
| `topics[].comments` | Total count of comments posted within the discussion thread. |
| `topics[].votes` | Net number of upvotes received by the topic. |
| `topics[].posted_at` | Creation timestamp of the topic in ISO 8601 UTC format. |

### Notes

- Results return 20 topics per page; keyword searches via the query parameter are capped at page 500.
- The query parameter cannot be combined with sort or category.
- Scope identifiers for dataset and benchmark must be formatted as owner/name (for example, uciml/iris).
- To retrieve the full post body and comment tree of a specific thread, pass topic_id to [kaggle/discussion](discussion.md).
- Data comes from Kaggle and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kaggle/discussions.json`](../../../catalog/models/kaggle/discussions.json) · Store page: https://www.sandbase.ai/model/kaggle/discussions
