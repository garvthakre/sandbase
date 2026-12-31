# Agenzia delle Entrate Regulatory RSS Feed API: pricing, parameters and code examples

`agenziaentrate-gov-it/list-normativa-rss` · data API · Agenzia delle Entrate · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/agenzia-delle-entrate.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=agenziaentrate-gov-it%2Flist-normativa-rss#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

To get the latest official Italian tax guidance, rulings, and regulatory publications.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=agenziaentrate-gov-it%2Flist-normativa-rss#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=agenziaentrate-gov-it%2Flist-normativa-rss#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "agenziaentrate-gov-it/list-normativa-rss"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('agenziaentrate-gov-it/list-normativa-rss', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("agenziaentrate-gov-it/list-normativa-rss", {});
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
	result, err := c.Run(ctx, "agenziaentrate-gov-it/list-normativa-rss", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/agenziaentrate-gov-it/list-normativa-rss` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Max items to return (default 20).  |
| `query` | string |  | Optional case-insensitive substring filter on title or description.  |

## Details

This API retrieves items from the official Agenzia delle Entrate Normativa e Prassi RSS feed, including Italian tax rulings, circulars, and official guidance. It accepts an optional maximum item count and an optional text query to filter items by title or description.

### Use cases

- Monitor newly published circulars and administrative provisions issued by the Italian tax authority.
- Filter official rulings and interpelli responses matching specific tax legislation keywords.
- Track publication dates of regulatory decrees and guidance for Italian tax compliance deadlines.
- Ingest direct links to official PDF publications and documents into internal legal research databases.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/agenziaentrate-gov-it/list-normativa-rss" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Max items to return (default 20). |
| `query` | string | No | Optional case-insensitive substring filter on title or description. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "feed": "normativa",
  "items": [
    {
      "description": null,
      "pub_date": "Thu, 24 Dec 2026 00:00:00 GMT",
      "title": "Disposizioni di attuazione dell’articolo 16 del decreto legislativo 10 dicembre 2025, n. 194, concernenti le modalità di trasmissione all’Agenzia delle entra...",
      "url": "https://www.agenziaentrate.gov.it/portale/documents/20143/10506762/Provvedimento_447623_2026/fa10d084-b9b3-4a41-4127-a09f8be07c09"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of feed items returned in the response. |
| `feed` | The identifier of the feed being queried, represented here as 'normativa'. |
| `items` | A list containing the retrieved regulatory and guidance publications. |
| `items[].title` | The headline or subject of the regulatory document or ruling. |
| `items[].url` | The direct URL to the document or resolution on the Agenzia delle Entrate portal. |
| `items[].pub_date` | The publication timestamp formatted as an RFC 822 date string in GMT. |
| `items[].description` | The text summary of the publication, which is null if no summary was provided in the feed. |

### Notes

- The 'limit' parameter defaults to 20 if not specified in the request body.
- The 'query' parameter filters items by case-insensitive substring matches against the title or description fields.
- To retrieve general institutional updates instead of regulatory guidance, use [agenziaentrate-gov-it/list-news-rss](list-news-rss.md), or fetch specific structured documents via [agenziaentrate-gov-it/list-regulatory-docs](list-regulatory-docs.md).
- Data comes from Agenzia delle Entrate and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/agenziaentrate-gov-it/list-normativa-rss.json`](../../../catalog/models/agenziaentrate-gov-it/list-normativa-rss.json) · Store page: https://www.sandbase.ai/model/agenziaentrate-gov-it/list-normativa-rss
