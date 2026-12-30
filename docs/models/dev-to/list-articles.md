# DEV Community List Articles API: pricing, parameters and code examples

`dev-to/list-articles` · data API · DEV Community · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dev-community.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dev-to%2Flist-articles#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find recent or top dev.to posts on a topic (tag=rust), everything a writer or organization (username=aws-builders) published, or to page through them before reading one with get_article.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dev-to%2Flist-articles#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dev-to%2Flist-articles#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dev-to/list-articles", "per_page": 5, "username": "aws-builders"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dev-to/list-articles', {'per_page': 5, 'username': 'aws-builders'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dev-to/list-articles", {
  "per_page": 5,
  "username": "aws-builders"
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
	result, err := c.Run(ctx, "dev-to/list-articles", sandbase.Params{
		"per_page": 5,
		"username": "aws-builders",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dev-to/list-articles` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `tag` | string |  | Tag without #, e.g. rust, webdev, ai.  |
| `top` | number |  | Return the most popular articles published in the last N days instead of the newest.  |
| `page` | number |  | Page number, from 1 (default 1).  |
| `per_page` | number |  | Articles per page (default 30).  |
| `username` | string |  | User or organization handle, e.g. ben or aws-builders.  |

## Details

Returns published dev.to articles sorted newest first or by reaction count over a specified number of days. It accepts optional filters for tags, author or organization usernames, and pagination parameters. Responses include article metadata, author details, engagement counts, and links without full article bodies.

### Use cases

- List recent articles published under a specific topic tag such as webdev or rust.
- Retrieve all published articles from a specific writer or organization account.
- Find the most-reacted articles across dev.to over the last several days.
- Collect article IDs and metadata to browse before fetching full content with the get-article endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dev-to/list-articles" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"per_page": 5, "username": "aws-builders"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Page number, from 1 (default 1). |
| `per_page` | number | No | Articles per page (default 30). |
| `tag` | string | No | Tag without #, e.g. rust, webdev, ai. |
| `top` | number | No | Return the most popular articles published in the last N days instead of the newest. |
| `username` | string | No | User or organization handle, e.g. ben or aws-builders. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "articles": [
    {
      "author": {
        "name": "Daniel German Rivera",
        "username": "danielrive"
      },
      "comments_count": 1,
      "description": "I like Kubernetes, and I work with it often. This post is not against it. Here I want to share my...",
      "id": 5387627,
      "organization": {
        "name": "AWS Community Builders",
        "username": "aws-builders"
      },
      "published_at": "2026-12-27T21:07:20Z",
      "reactions_count": 6,
      "reading_time_minutes": 4,
      "tags": [
        "kubernetes"
      ],
      "title": "Why Kubernetes is not for all the apps",
      "url": "https://dev.to/aws-builders/why-kubernetes-is-not-for-all-the-apps-3i8k"
    }
  ],
  "count": 5,
  "next_page": 2,
  "observed_at_ms": 1798476412097,
  "page": 1,
  "per_page": 5,
  "tag": null,
  "top": null,
  "username": "aws-builders"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `articles[].id` | Unique integer identifier for the article on dev.to. |
| `articles[].title` | The headline title of the published article. |
| `articles[].description` | Short teaser or excerpt summarizing the article content. |
| `articles[].url` | Full web URL to the published post on dev.to. |
| `articles[].published_at` | Publication timestamp formatted in ISO 8601 UTC. |
| `articles[].reading_time_minutes` | Estimated reading duration represented as an integer number of minutes. |
| `articles[].reactions_count` | Total count of user reactions received by the article. |
| `articles[].tags[]` | Individual topic tag assigned to the article, excluding the hash prefix. |
| `articles[].author.username` | The dev.to handle of the user who authored the post. |
| `next_page` | Page number for the next batch of results, present when a full page of articles was returned. |

### Notes

- Filter tags must be provided without the leading '#' symbol (e.g., 'rust' instead of '#rust').
- Pagination is controlled by 'page' (starts at 1) and 'per_page' (up to 100, defaults to 30); 'next_page' is set when additional pages exist.
- Unused tags or unknown usernames will return an empty 'articles' array rather than an error.
- This endpoint does not include full article markdown or HTML; use [dev-to/get-article](get-article.md) with the article 'id' to read the full body.
- Data comes from DEV Community and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dev-to/list-articles.json`](../../../catalog/models/dev-to/list-articles.json) · Store page: https://www.sandbase.ai/model/dev-to/list-articles
