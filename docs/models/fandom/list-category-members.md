# Fandom Wikis List Category Members API: pricing, parameters and code examples

`fandom/list-category-members` · data API · Fandom Wikis · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fandom-wikis.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fandom%2Flist-category-members#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Enumerate all characters, planets, items, or episodes inside a Fandom wiki category.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fandom%2Flist-category-members#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fandom%2Flist-category-members#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fandom/list-category-members", "category": "Planets", "wiki": "starwars"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fandom/list-category-members', {'category': 'Planets', 'wiki': 'starwars'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fandom/list-category-members", {
  "category": "Planets",
  "wiki": "starwars"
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
	result, err := c.Run(ctx, "fandom/list-category-members", sandbase.Params{
		"category": "Planets",
		"wiki": "starwars",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fandom/list-category-members` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `wiki` | string | yes | Wiki.  |
| `limit` | number |  | Limit.  |
| `category` | string | yes | Category name with or without the Category: prefix (e.g. Planets).  |
| `continuation` | string |  | Continuation.  |

## Details

This API returns a list of pages categorized under a specific topic on a Fandom wiki, such as characters, episodes, or items. It requires the target wiki subdomain and the category name, with optional parameters to control pagination and page limits.

### Use cases

- Enumerate all character pages within a designated wiki category.
- Fetch a full inventory of items or equipment listed under a game's category.
- Build an index of planetary or location articles for a fictional universe.
- Paginate through episode or chapter lists across a media franchise wiki.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fandom/list-category-members" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category": "Planets", "wiki": "starwars"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | Yes | Category name with or without the Category: prefix (e.g. Planets). |
| `continuation` | string | No | Continuation. |
| `limit` | number | No | Limit. |
| `wiki` | string | Yes | Wiki. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": "Planets",
  "count": 10,
  "items": [
    {
      "namespace": 0,
      "page_id": 921685,
      "title": "Dymano",
      "url": "https://starwars.fandom.com/wiki/Dymano"
    }
  ],
  "limit": 10,
  "source_url": "https://starwars.fandom.com/api.php?action=query&list=categorymembers&cmtitle=Category%3APlanets&cmlimit=10&format=json&formatversion=2",
  "wiki": "starwars"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category` | The name of the category queried, as an un-prefixed string. |
| `count` | The number of items returned in the current response batch. |
| `items` | An array of page records belonging to the requested category. |
| `items[].namespace` | The MediaWiki namespace integer for the page, where 0 indicates main content. |
| `items[].page_id` | The unique internal numeric identifier of the wiki page. |
| `items[].title` | The human-readable title of the wiki page. |
| `items[].url` | The direct HTTPS web URL to the wiki article. |
| `limit` | The maximum number of category members requested per batch. |
| `source_url` | The underlying MediaWiki action query URL used to retrieve the data. |
| `wiki` | The subdomain identifier of the target Fandom wiki. |

### Notes

- The category input accepts names either with or without the 'Category:' prefix (for example, 'Planets').
- Pagination across large categories is handled by passing the continuation token received from previous requests into the continuation parameter.
- To retrieve the full article contents of any returned item, pass its title or page ID to [fandom/get-page](get-page.md).
- Data comes from Fandom Wikis and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fandom/list-category-members.json`](../../../catalog/models/fandom/list-category-members.json) · Store page: https://www.sandbase.ai/model/fandom/list-category-members
