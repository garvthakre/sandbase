# Threads Autocomplete Suggestions API: pricing, parameters and code examples

`threads/search-suggest` · data API · Threads · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/threads.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=threads%2Fsearch-suggest#inspect)

**Price:** $0.001 per run in this example (actual price may vary) · **Modes:** sync

Look up keyword suggestions, related topics, and matching user profiles for a search query on Threads.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.001 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=threads%2Fsearch-suggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=threads%2Fsearch-suggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "threads/search-suggest", "keyword": "coffee"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('threads/search-suggest', {'keyword': 'coffee'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("threads/search-suggest", {
  "keyword": "coffee"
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
	result, err := c.Run(ctx, "threads/search-suggest", sandbase.Params{
		"keyword": "coffee",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/threads/search-suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `keyword` | string | yes | Specifies the search query to find public posts using search or creator profiles using discover_profiles. In trend_posts it is the trend's search term, the keyword of a trending row. In search_suggest it is the text…  |

## Details

This endpoint returns query autocompletions and profile matches based on partial or full text inputs. It provides suggested keyword phrases, associated topic metadata, and ranked user accounts matching the query string. Requests require a keyword parameter of up to 50 characters.

### Use cases

- Populate search autocompletion boxes with relevant Threads search terms.
- Find relevant user accounts and verified profiles matching a brand name or keyword.
- Identify trending or related discussion topics based on search volume and member count.
- Extract account usernames and profile IDs for further profile analysis.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/threads/search-suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "coffee"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | Specifies the search query to find public posts using search or creator profiles using discover_profiles. In trend_posts it is the trend's search term, the keyword of a trending row. In search_suggest it is the text typed in the search box, up to 50 characters. The discover_profiles action operates asynchronously, so the initial task status response must not be parsed as the final creator list. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "search_suggest",
  "platform": "threads",
  "results": {
    "keyword": "coffee",
    "keywords": [
      {
        "keyword": "coffee"
      }
    ],
    "platform": "threads",
    "profiles": [
      {
        "avatar_url": "https://scontent-lax3-1.cdninstagram.com/v/t51.2885-19/357992587_1658307407988448_4390514224540972714_n.jpg?stp=dst-jpg_s150x150_tt6&_nc_cat=103&_nc_map=urlg...",
        "display_name": "🧘🏻‍♀️C O F F E E  L A M🧘🏻‍♀️",
        "follower_count": 329258,
        "is_private": false,
        "is_verified": true,
        "platform": "threads",
        "rank": 1,
        "url": "https://www.threads.com/@coffee89921",
        "user_id": "63097155518",
        "username": "coffee89921"
      }
    ]
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results.keywords[].keyword` | Suggested search query text matching the input. |
| `results.keywords[].topic.display_name` | Public name of the topic linked to the suggested search phrase. |
| `results.keywords[].topic.member_count` | Total count of members associated with the topic. |
| `results.profiles[].username` | Threads handle for the suggested user profile. |
| `results.profiles[].display_name` | Visible profile name of the suggested account. |
| `results.profiles[].follower_count` | Total number of followers for the account. |
| `results.profiles[].is_verified` | Boolean indicator showing whether the account holds verification status. |
| `results.profiles[].rank` | Numerical ranking of the account within the search suggestion results. |

### Notes

- The keyword query accepts search text up to 50 characters in length.
- Topic metadata objects are included only for keywords that map to an active discussion topic.
- The online_count field mentioned in source documentation may be omitted from responses.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/threads/search-suggest.json`](../../../catalog/models/threads/search-suggest.json) · Store page: https://www.sandbase.ai/model/threads/search-suggest
