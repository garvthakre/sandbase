# Service-Public.fr Administrative News API: pricing, parameters and code examples

`service-public-gouv-fr/list-news` · data API · Service-Public.fr · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/service-public-fr.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=service-public-gouv-fr%2Flist-news#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Monitoring recent French government policy announcements, benefit dates, tax updates, and administrative rule changes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=service-public-gouv-fr%2Flist-news#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=service-public-gouv-fr%2Flist-news#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "service-public-gouv-fr/list-news"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('service-public-gouv-fr/list-news', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("service-public-gouv-fr/list-news", {});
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
	result, err := c.Run(ctx, "service-public-gouv-fr/list-news", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/service-public-gouv-fr/list-news` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum news items to return (default 10).  |
| `query` | string |  | Optional keyword filter across news titles and categories.  |
| `category` | string |  | Optional category badge filter (e.g. Aide financière, Logement).  |

## Details

This API retrieves recent French administrative news and regulatory announcements published on Service-Public.fr. It accepts optional filters for thematic category, text search keywords, and the maximum number of items to return. The endpoint outputs a list of news articles with their titles, identifiers, publication dates, and source URLs.

### Use cases

- Track updates to French welfare benefits, tax brackets, and fiscal deadlines.
- Monitor official regulatory changes affecting housing, employment, and consumer law.
- Display a feed of French government notices within a civic portal or compliance dashboard.
- Alert legal or HR teams to newly announced administrative procedures and decrees.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/service-public-gouv-fr/list-news" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Optional category badge filter (e.g. Aide financière, Logement). |
| `limit` | number | No | Maximum news items to return (default 10). |
| `query` | string | No | Optional keyword filter across news titles and categories. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "category": "Emploi-retraite - DPE - Consommation",
      "id": "A18706",
      "published_label": "Publié le 16 décembre 2026",
      "title": "Ce qui change en janvier 2027",
      "url": "https://www.service-public.gouv.fr/particuliers/actualites/A18706"
    }
  ],
  "returned": 10,
  "total_matched": 23,
  "url": "https://www.service-public.gouv.fr/particuliers/actualites"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items` | List of administrative news articles matching the request criteria. |
| `items[].category` | Topic or domain tags assigned to the article, such as Consommation or Logement. |
| `items[].id` | Unique alphanumeric identifier assigned to the news article on Service-Public.fr. |
| `items[].published_label` | Human-readable French publication date string formatted as 'Publié le [day] [month] [year]'. |
| `items[].title` | Headline of the news article. |
| `items[].url` | Direct URL to the complete article on service-public.gouv.fr. |
| `returned` | Count of news items included in the current response. |
| `total_matched` | Total number of news articles matching the specified query or category filters. |
| `url` | Source URL of the news index page filtered on Service-Public.fr. |

### Notes

- The `limit` parameter controls the number of returned articles and defaults to 10.
- Text queries via `query` match against both article titles and categories.
- Dates are returned as localized French strings in `published_label` rather than ISO timestamps.
- To look up detailed administrative steps related to an announcement, use [service-public-gouv-fr/search-procedures](search-procedures.md).
- Data comes from Service-Public.fr and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/service-public-gouv-fr/list-news.json`](../../../catalog/models/service-public-gouv-fr/list-news.json) · Store page: https://www.sandbase.ai/model/service-public-gouv-fr/list-news
