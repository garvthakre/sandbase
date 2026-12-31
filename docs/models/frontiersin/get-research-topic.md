# Frontiers Research Topic Details API: pricing, parameters and code examples

`frontiersin/get-research-topic` · data API · Frontiers · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/frontiers.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=frontiersin%2Fget-research-topic#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To see what a Frontiers Research Topic covers and which articles it contains, given a /research-topics/{id}/...

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=frontiersin%2Fget-research-topic#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=frontiersin%2Fget-research-topic#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "frontiersin/get-research-topic", "id": 2845}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('frontiersin/get-research-topic', {'id': 2845})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("frontiersin/get-research-topic", {
  "id": 2845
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
	result, err := c.Run(ctx, "frontiersin/get-research-topic", sandbase.Params{
		"id": 2845,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/frontiersin/get-research-topic` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | number |  | Numeric Research Topic id. Pass url or id.  |
| `url` | string |  | A Research Topic URL, e.g. https://www.frontiersin.org/research-topics/2845/turn-taking-in-human-communicative-interaction/magazine (any tab). Pass url or id.  |
| `limit` | number |  | Articles to return (default 20).  |
| `offset` | number |  | Articles to skip (default 0).  |

## Details

This API returns details and article listings for a specific Frontiers Research Topic collection. It requires either a numeric topic identifier or a Frontiers topic URL, with optional pagination parameters to page through associated articles.

### Use cases

- Audit the thematic scope and list of academic editors handling a Frontiers research collection.
- Retrieve the full list of published article DOIs in a collection to process with citation or text-analysis tools.
- Track engagement metrics like views, downloads, and citations across all papers in a specific topic.
- Map researcher affiliations and co-editor networks for specific academic fields.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/frontiersin/get-research-topic" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": 2845}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | number | No | Numeric Research Topic id. Pass url or id. |
| `limit` | number | No | Articles to return (default 20). |
| `offset` | number | No | Articles to skip (default 0). |
| `url` | string | No | A Research Topic URL, e.g. https://www.frontiersin.org/research-topics/2845/turn-taking-in-human-communicative-interaction/magazine (any tab). Pass url or id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "articles": [
    {
      "article_type": "Editorial",
      "authors": [
        "Judith Holler"
      ],
      "citations": 65,
      "doi": "10.3389/fpsyg.2015.01919",
      "downloads": 4056,
      "journal_slug": "psychology",
      "published_on": "2015-12-21",
      "title": "Editorial: Turn-Taking in Human Communicative Interaction",
      "url": "https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2015.01919/full",
      "views": 26126
    }
  ],
  "count": 20,
  "description": "The core use of language is in face-to-face conversation. This is characterized by rapid turn-taking. This turn-taking poses a number central puzzles for the...",
  "editors": [
    {
      "affiliation": "Donders Institute for Brain, Cognition and Behaviour, Radboud University, Nijmegen, Netherlands",
      "name": "Judith Holler",
      "profile_url": "https://loop.frontiersin.org/people/23536/overview",
      "role": "Topic Editor"
    }
  ],
  "id": 2845,
  "license": "CC BY 4.0",
  "next_offset": 20,
  "observed_at_ms": 1798442801516,
  "offset": 0,
  "published_on": "2014-03-31",
  "title": "Turn-Taking in Human Communicative Interaction",
  "total_articles": 22,
  "url": "https://www.frontiersin.org/research-topics/2845/turn-taking-in-human-communicative-interaction",
  "views": 369151
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The title of the Research Topic collection. |
| `description` | The scope description and summary text explaining the theme of the collection. |
| `views` | Total cumulative views recorded across the Research Topic. |
| `total_articles` | The total number of articles published in this collection. |
| `editors[].name` | The full name of a topic editor. |
| `editors[].affiliation` | The institutional affiliation string of the topic editor. |
| `articles[].doi` | The Digital Object Identifier (DOI) assigned to the article. |
| `articles[].article_type` | The publication type category, such as Editorial, Correction, or Original Research. |
| `articles[].views` | The total number of views for the individual article. |
| `articles[].citations` | The total citation count recorded for the article. |

### Notes

- Requests require either a numeric `id` or a valid Frontiers Research Topic `url` covering any tab (such as overview, magazine, or articles).
- Article results are returned newest first and paginated using `limit` (default 20) and `offset` (default 0). Check `next_offset` to fetch subsequent batches until all `total_articles` are retrieved.
- To retrieve the full metadata and content for a paper found in `articles`, query the article's DOI or URL using [frontiersin/get-article](get-article.md).
- Data comes from Frontiers and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/frontiersin/get-research-topic.json`](../../../catalog/models/frontiersin/get-research-topic.json) · Store page: https://www.sandbase.ai/model/frontiersin/get-research-topic
