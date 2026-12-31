# Pipixia Keyword Search API: pricing, parameters and code examples

`pipixia/app/search` · data API · Pipixia · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../../docs/platforms/pipixia.md) · [Browse by type](../../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pipixia%2Fapp%2Fsearch#inspect)

**Price:** $0.001 per call (free daily quota) · **Modes:** sync

Search Pipixia (ByteDance humor community) by keyword across posts, videos, images, users and hashtags.

## Pricing

- **$0.001 per call** (USD)
- Free quota: 100 calls/day per organization (shared across free-quota APIs).

[Check eligibility and remaining calls](https://sandbaseai.github.io/cli/api-quota/?model=pipixia%2Fapp%2Fsearch) · [查询适用条件和剩余额度](https://sandbaseai.github.io/cli/zh/api-quota/?model=pipixia%2Fapp%2Fsearch)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pipixia%2Fapp%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pipixia%2Fapp%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pipixia/app/search", "keyword": "OpenAI", "offset": "0", "search_type": "1"}'
```

**Python** ([sdk/python](../../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pipixia/app/search', {'keyword': 'OpenAI', 'offset': '0', 'search_type': '1'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pipixia/app/search", {
  "keyword": "OpenAI",
  "offset": "0",
  "search_type": "1"
});
console.log(result.output ?? result.outputs ?? result);
```

**Go** · [Set up the Go module](../../../../sdk/go) and save as `main.go`. Run with `go run .`.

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
	result, err := c.Run(ctx, "pipixia/app/search", sandbase.Params{
		"keyword": "OpenAI",
		"offset": "0",
		"search_type": "1",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/pipixia/app/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `offset` | string |  | Page cursor, default is 0, get the corresponding value from the `offset` Key in the previous page. default `"0"` |
| `keyword` | string | yes | Search keyword.  |
| `search_type` | string |  | Search type, available values are as follows: 1: Comprehensive; 8: Hot; 9: Fresh; 2: Video; 3: Photo; 4: User; 5: Hashtag default `"1"` |

## Details

Searches Pipixia, the ByteDance humor community, for a keyword and returns a list of result cells. Each cell can hold a post, a hashtag or a group of users. The only required input is `keyword`.

### Use cases

- Collect posts that match a keyword such as a topic or brand name.
- Find user accounts that appear for a keyword and read their avatars and age text.
- Discover hashtags related to a keyword and check their `enter_num` and `followers_num` counts.
- Page through results with `offset` to build a larger set of posts on one topic.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pipixia/app/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "猫"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | Search keyword. |
| `offset` | string | No | Page cursor, default is 0, get the corresponding value from the `offset` Key in the previous page. |
| `search_type` | string | No | Search type, available values are as follows: 1: Comprehensive; 8: Hot; 9: Fresh; 2: Video; 3: Photo; 4: User; 5: Hashtag |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "correct_query": "",
    "data": [
      {
        "ad_info": null,
        "album_info": null,
        "banner_info": null,
        "block_info": null,
        "board_info": null,
        "button": null,
        "card_item": null,
        "cell_id": 3106651107666071,
        "cell_id_str": "3106651107666071",
        "cell_type": 7,
        "city_name": null,
        "club_info": null
      }
    ],
    "has_more": true,
    "middleground": true,
    "real_count": 20,
    "user_id": null,
    "user_id_str": null
  },
  "message": "success",
  "prompt": "",
  "status_code": 0,
  "time": 1793691715421
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data.data[]` | One result cell. Check `cell_type` to see what the cell holds, then read the matching object such as `item`, `hashtag` or `users_hashtag`. |
| `data.data[].cell_id_str` | ID of the cell as a string. For post cells it matches `item.ancestor_id` in the sample. |
| `data.data[].cell_type` | Number that tells the cell kind. The sample shows `1` for cells with an `item` and `7` for a cell with `users_hashtag`. |
| `data.data[].display_time` | Time value for the cell. The sample values look like Unix seconds. |
| `data.data[].city_name` | Region name attached to the cell, for example `江苏`. It is `null` when absent. |
| `data.data[].item.aha_image[]` | Image objects for a post. Each one has `uri`, `width`, `height`, `is_gif`, and lists of image URLs in `url_list` and `download_list`. |
| `data.data[].hashtag.enter_num / data.data[].hashtag.followers_num` | Counts for a hashtag attached to a result. `enter_num` is a total count and `followers_num` is the follower count. |
| `data.data[].hashtag.base_hashtag.category_list[].name` | Category name of the hashtag, for example `搞笑区`. |
| `data.data[].users_hashtag.users[]` | Users matched by the keyword. Each row has `age`, `article_count`, `achievements` and an `avatar` image object. |
| `data.data[].search_attach_info` | JSON string with extra search tracking data for the user and hashtag blocks. |

### Notes

- Set `search_type` to `1` (mixed results), `8` (hot), `9` (fresh), `2` (video), `3` (photo), `4` (user) or `5` (hashtag). The default is `1`.
- For the next page, pass the `offset` value from the previous response. The first page uses `0`.
- Many fields in each cell are `null`. Only the object that matches `cell_type` is filled.
- To get full data for a result, call [Pipixia Post Detail](post-detail.md), [Pipixia User Information](user-info.md) or [Pipixia Hashtag Details](hashtag-detail.md).

### Pricing

$0.001 per successful call. Failed calls are not charged. It is included in the daily free quota of each organization.

### Related APIs

- [Pipixia Hot Search](hot-search-board-list.md): Get the Pipixia hot search boards: trending posts with daily likes and top comments.
- [Get hashtag detail](hashtag-detail.md): Get hashtag detail data.
- [Get hashtag post list](hashtag-post-list.md): Get hashtag post list data.

---
Machine-readable: [`catalog/models/pipixia/app/search.json`](../../../../catalog/models/pipixia/app/search.json) · Store page: https://www.sandbase.ai/model/pipixia/app/search
