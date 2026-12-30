# Asian Development Bank List Publications API: pricing, parameters and code examples

`adb/list-publications` · data API · Asian Development Bank · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/asian-development-bank.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=adb%2Flist-publications#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Monitoring newly published ADB economic reports, country diagnostics, and policy briefs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=adb%2Flist-publications#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=adb%2Flist-publications#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "adb/list-publications"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('adb/list-publications', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("adb/list-publications", {});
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
	result, err := c.Run(ctx, "adb/list-publications", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/adb/list-publications` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of publications to return (default 10).  |
| `query` | string |  | Optional case-insensitive keyword filter matched against title and description.  |

## Details

This API retrieves recent Asian Development Bank research reports, policy papers, and economic briefs. It accepts an optional keyword string to filter entries and an optional limit number to cap the number of records returned. Both parameters are optional, so an empty request body returns the latest publications.

### Use cases

- Tracking new country economic diagnostics and macroeconomic assessments across Asia and the Pacific.
- Alerting policy analysts to newly issued trade, climate, and infrastructure briefs.
- Filtering publications by sector keywords such as digital finance or urban development.
- Aggregating official ADB report summaries and web links into an internal research portal.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/adb/list-publications" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of publications to return (default 10). |
| `query` | string | No | Optional case-insensitive keyword filter matched against title and description. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "feed_url": "https://www.adb.org/rss/publications",
  "items": [
    {
      "description": "This brief examines how Georgia can use trade policy to support its green transition and meet new climate-related requirements in export markets.",
      "published_at": "2026-12-28",
      "title": "Trade and Climate Initiatives in Georgia",
      "url": "https://www.adb.org/publications/trade-climate-initiatives-georgia"
    }
  ],
  "total_in_feed": 10
}
```

### Response fields

| Field | Meaning |
|---|---|
| `feed_url` | The web URL of the publication feed. |
| `items[]` | List of publication records matching the request. |
| `items[].title` | The title or headline of the publication. |
| `items[].description` | A brief summary or excerpt describing the publication contents. |
| `items[].published_at` | The publication date in YYYY-MM-DD format. |
| `items[].url` | The direct URL to the publication page on the ADB website. |
| `total_in_feed` | The total number of publications returned in the response. |

### Notes

- The limit parameter controls the maximum number of items returned and defaults to 10.
- The query parameter performs a case-insensitive match against both publication titles and descriptions.
- If no publications match the provided query, items returns an empty list and total_in_feed is 0.
- To access official press releases and institutional updates instead of research papers, refer to [adb/list-news](list-news.md).
- Data comes from Asian Development Bank and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/adb/list-publications.json`](../../../catalog/models/adb/list-publications.json) · Store page: https://www.sandbase.ai/model/adb/list-publications
