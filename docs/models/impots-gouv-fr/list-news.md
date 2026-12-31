# impots.gouv.fr News and Announcements API: pricing, parameters and code examples

`impots-gouv-fr/list-news` · data API · impots.gouv.fr · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/impots-gouv-fr.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=impots-gouv-fr%2Flist-news#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Monitoring recent French tax deadlines, regulatory changes, and DGFiP announcements.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=impots-gouv-fr%2Flist-news#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=impots-gouv-fr%2Flist-news#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "impots-gouv-fr/list-news"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('impots-gouv-fr/list-news', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("impots-gouv-fr/list-news", {});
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
	result, err := c.Run(ctx, "impots-gouv-fr/list-news", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/impots-gouv-fr/list-news` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based news page number.  |
| `limit` | number |  | Maximum number of news items to return.  |

## Details

This API retrieves recent official tax news, notices, and regulatory announcements from the French tax administration (DGFiP) published on impots.gouv.fr. It accepts optional pagination parameters to control the page index and the number of results returned per request.

### Use cases

- Tracking upcoming French income and corporate tax filing deadlines.
- Monitoring announcements for government financial aids, grants, and tax credits.
- Alerting accounting and payroll teams to new regulatory directives from the DGFiP.
- Aggregating French public finance updates into internal legal and compliance feeds.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/impots-gouv-fr/list-news" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of news items to return. |
| `page` | number | No | 1-based news page number. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "page": 1,
  "results": [
    {
      "published_date": null,
      "summary": "Si vous êtes éligible, connectez-vous pour effectuer votre demande De quoi ai-je besoin ? de votre dernier avis d'impôt sur les revenus de 2024 (établi en 20...",
      "title": "Demande d'aide de 100 € pour les travailleurs « grands rouleurs »",
      "url": "https://cfspart.impots.gouv.fr/ict-zu-api/front/"
    }
  ],
  "total_pages": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `page` | The current 1-based page number returned in the response. |
| `total_pages` | The total number of result pages available, or null if not provided. |
| `results` | A list of news articles and official DGFiP announcements. |
| `results[].title` | The headline or title of the news announcement. |
| `results[].summary` | A short summary or excerpt providing context about the news item. |
| `results[].url` | The external web URL pointing to the announcement or relevant service page. |
| `results[].published_date` | The publication date of the announcement, or null if not specified. |

### Notes

- Pagination is 1-based via the `page` query parameter, paired with the `limit` parameter to set page size.
- Certain metadata attributes, such as `published_date` and `total_pages`, may return `null` depending on source availability.
- To retrieve individual article details or full advisory documents, use [impots-gouv-fr/get-article](get-article.md).
- Data comes from impots.gouv.fr and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/impots-gouv-fr/list-news.json`](../../../catalog/models/impots-gouv-fr/list-news.json) · Store page: https://www.sandbase.ai/model/impots-gouv-fr/list-news
