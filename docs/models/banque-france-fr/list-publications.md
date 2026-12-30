# Banque de France List Publications API: pricing, parameters and code examples

`banque-france-fr/list-publications` · data API · Banque de France · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/banque-de-france.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=banque-france-fr%2Flist-publications#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Monitoring recent Banque de France research papers, financial stability reports, and macroeconomic publications.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=banque-france-fr%2Flist-publications#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=banque-france-fr%2Flist-publications#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "banque-france-fr/list-publications"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('banque-france-fr/list-publications', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("banque-france-fr/list-publications", {});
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
	result, err := c.Run(ctx, "banque-france-fr/list-publications", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/banque-france-fr/list-publications` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 0-based pagination index (default 0).  |
| `limit` | number |  | Maximum publications to return from the page (default 12).  |
| `query` | string |  | Optional case-insensitive substring filter applied to publication title, category, and themes on the fetched page.  |
| `language` | string |  | Portal language: en (default) or fr.  |

## Details

This endpoint returns a paginated list of official Banque de France publications, including working papers, blog posts, and economic analyses. Requests accept optional parameters for portal language, zero-based page index, limit per page, and keyword filters.

### Use cases

- Tracking newly released macroeconomic research and working papers from Banque de France economists.
- Filtering central bank releases by specific financial themes such as bank exposure, credit, or market crises.
- Discovering publication slugs to retrieve full article contents and metadata.
- Maintaining an index of official French central bank reports and policy updates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/banque-france-fr/list-publications" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `language` | string | No | Portal language: en (default) or fr. |
| `limit` | number | No | Maximum publications to return from the page (default 12). |
| `page` | number | No | 0-based pagination index (default 0). |
| `query` | string | No | Optional case-insensitive substring filter applied to publication title, category, and themes on the fetched page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "has_next_page": true,
  "items": [
    {
      "category": "Economic and financial publications - Blog post",
      "published_date": "28th of December 2026",
      "slug": "how-have-markets-revised-their-perception-war-iran",
      "themes": [
        "Crisis"
      ],
      "title": "How have markets revised their perception of the war in Iran?",
      "url": "https://www.banque-france.fr/en/publications-and-statistics/publications/how-have-markets-revised-their-perception-war-iran"
    }
  ],
  "language": "en",
  "page": 0,
  "source_url": "https://www.banque-france.fr/en/publications-and-statistics/publications",
  "total_on_page": 12
}
```

### Response fields

| Field | Meaning |
|---|---|
| `has_next_page` | Boolean indicating whether additional publication pages are available. |
| `items[].title` | The headline title of the publication. |
| `items[].category` | Publication type and classification, such as a working paper or blog post. |
| `items[].published_date` | Human-readable release date string, such as '28th of December 2026'. |
| `items[].slug` | URL-safe unique identifier for the publication. |
| `items[].themes[]` | List of topic tags associated with the publication, such as 'Banks' or 'Crisis'. |
| `items[].url` | Direct URL to the publication on the Banque de France website. |
| `language` | Language code of the retrieved publications, either 'en' or 'fr'. |
| `page` | Zero-based index of the current page. |
| `total_on_page` | Total number of publication items returned on the current page. |

### Notes

- Pagination uses a 0-based index via `page` and returns up to 12 items by default unless altered by `limit`.
- The optional `query` parameter applies a case-insensitive substring filter across the title, category, and themes on the fetched page.
- Publication identifiers from `items[].slug` can be passed to [banque-france-fr/get-publication](get-publication.md) to fetch the complete publication text.
- Data comes from Banque de France and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/banque-france-fr/list-publications.json`](../../../catalog/models/banque-france-fr/list-publications.json) · Store page: https://www.sandbase.ai/model/banque-france-fr/list-publications
