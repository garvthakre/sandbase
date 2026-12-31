# IEEE Xplore Author Details API: pricing, parameters and code examples

`ieeexplore-ieee/get-author` · data API · IEEE Xplore · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ieee-xplore.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ieeexplore-ieee%2Fget-author#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

One author id from search_articles or get_article authors[].author_id.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ieeexplore-ieee%2Fget-author#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ieeexplore-ieee%2Fget-author#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ieeexplore-ieee/get-author", "author_id": "37067863900"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ieeexplore-ieee/get-author', {'author_id': '37067863900'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ieeexplore-ieee/get-author", {
  "author_id": "37067863900"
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
	result, err := c.Run(ctx, "ieeexplore-ieee/get-author", sandbase.Params{
		"author_id": "37067863900",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ieeexplore-ieee/get-author` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A https://ieeexplore.ieee.org/author/{id} URL.  |
| `author_id` | string |  | Pattern: ^[0-9]{1,18}$.  |

## Details

This endpoint returns the profile details of an IEEE Xplore author, including biographical text, affiliations, citation metrics, research topics, and co-author relationships. It requires either a numeric IEEE author identifier or the direct IEEE author profile URL.

### Use cases

- Populate academic profile pages with an author's biography, affiliations, and verified ORCID.
- Map researcher collaboration graphs using the co-author names and author IDs.
- Analyze a researcher's primary topics and annual publication activity.
- Retrieve author metadata before querying their complete list of publications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ieeexplore-ieee/get-author" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"author_id": "37067863900"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `author_id` | string | No | Pattern: ^[0-9]{1,18}$. |
| `url` | string | No | A https://ieeexplore.ieee.org/author/{id} URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "affiliations": [
    "Research Center for Neural Engineering, and the Guangdong-Hong Kong-Macao Joint Laboratory of Human-Machine Intelligence-Synergy Systems, Shenzhen Institutes..."
  ],
  "aliases": [
    "Wan-hua Lin"
  ],
  "article_count": 14,
  "author_id": "37067863900",
  "biography": [
    "Wan-Hua Lin (Member, IEEE) received the Ph.D. degree in pattern recognition and smart system from the University of Chinese Academy of Sciences in 2019. Sinc..."
  ],
  "citation_count": 172,
  "co_authors": [
    {
      "author_id": "37085520737",
      "name": "Shixiong Chen"
    }
  ],
  "first_name": "Wanhua",
  "first_published_year": 2010,
  "last_name": "Lin",
  "last_published_year": 2026,
  "observed_at_ms": 1798442342779,
  "orcid": "0000-0002-8953-8469",
  "photo_url": "https://ieeexplore.ieee.org/mediastore/IEEE/content/freeimages/7361/9539108/9475051/lin-3094845-small.gif",
  "preferred_name": "Wan-Hua Lin",
  "publication_years": [
    {
      "count": 1,
      "year": "2010"
    }
  ],
  "topics": [
    {
      "count": 2,
      "name": "Diastolic Blood Pressure"
    }
  ],
  "url": "https://ieeexplore.ieee.org/author/37067863900"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `author_id` | The unique numeric identifier for the author in IEEE Xplore. |
| `preferred_name` | The primary display name recorded for the author. |
| `affiliations[]` | Institutional and departmental affiliations associated with the author. |
| `citation_count` | Total number of citations accumulated across the author's indexed articles. |
| `article_count` | Total number of IEEE articles indexed for this author. |
| `co_authors[].author_id` | The numeric IEEE author identifier for a collaborator. |
| `publication_years[].year` | A four-digit year string indicating when the author published works. |
| `topics[].name` | Subject or research topic tag associated with the author's indexed output. |
| `orcid` | The author's standard 16-character ORCID identifier. |

### Notes

- Supply either an `author_id` (a string of 1 to 18 digits) or a full `url` in the format `https://ieeexplore.ieee.org/author/{id}`.
- Author IDs can be discovered in the `authors[].author_id` field of [ieeexplore-ieee/get-article](get-article.md) or [ieeexplore-ieee/search-articles](search-articles.md).
- This endpoint returns summary metrics and frequent co-authors; to retrieve the author's full bibliography, query [ieeexplore-ieee/search-articles](search-articles.md) with their `author_id`.
- Data comes from IEEE Xplore and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ieeexplore-ieee/get-author.json`](../../../catalog/models/ieeexplore-ieee/get-author.json) · Store page: https://www.sandbase.ai/model/ieeexplore-ieee/get-author
