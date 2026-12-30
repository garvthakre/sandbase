# Indonesia Financial Services Authority List Press Releases API: pricing, parameters and code examples

`ojk-go-id/list-press-releases` · data API · Indonesia Financial Services Authority · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/indonesia-financial-services-authority.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ojk-go-id%2Flist-press-releases#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Monitoring Indonesian financial regulation, POJK announcements, banking stability updates, and enforcement actions.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ojk-go-id%2Flist-press-releases#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ojk-go-id%2Flist-press-releases#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ojk-go-id/list-press-releases"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ojk-go-id/list-press-releases', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ojk-go-id/list-press-releases", {});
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
	result, err := c.Run(ctx, "ojk-go-id/list-press-releases", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ojk-go-id/list-press-releases` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum items to return (default 10).  |
| `query` | string |  | Optional keyword filter across release titles.  |
| `language` | string |  | Language edition: en (default) or id.  |

## Details

This API returns a list of official press releases published by the Indonesia Financial Services Authority (OJK). It accepts optional parameters to filter by title keyword, select the language edition, and adjust the result limit.

### Use cases

- Tracking official announcements and circulars regarding new POJK regulations.
- Monitoring regulatory enforcement actions and sanctions against Indonesian financial entities.
- Aggregating official statements on banking and capital market stability.
- Building automated compliance alerts for Indonesian financial sector news.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ojk-go-id/list-press-releases" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `language` | string | No | Language edition: en (default) or id. |
| `limit` | number | No | Maximum items to return (default 10). |
| `query` | string | No | Optional keyword filter across release titles. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "date": "December 23, 2026",
      "title": "Press Release: OJK Sanctions Three Securities Companies and Eight Parties Related to DSSA Transactions",
      "url": "https://www.ojk.go.id/en/berita-dan-kegiatan/siaran-pers/Pages/OJK-Sanctions-Three-Securities-Companies-and-Eight-Parties-Related-to-DSSA-Transactions.aspx"
    }
  ],
  "language": "en",
  "returned": 10,
  "total_matched": 10,
  "url": "https://www.ojk.go.id/en/berita-dan-kegiatan/siaran-pers/Default.aspx"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of press release records matching the query parameters. |
| `items[].date` | Publication date of the press release, formatted as Month Day, Year. |
| `items[].title` | Full headline or title of the press release. |
| `items[].url` | Direct URL to the press release article on the OJK website. |
| `language` | Language code of the returned releases, either "en" or "id". |
| `returned` | Count of items returned in the current response. |
| `total_matched` | Total count of records matching the query criteria. |
| `url` | Web address of the source OJK listing page for the requested language. |

### Notes

- Set the `language` parameter to "en" for English or "id" for Indonesian releases.
- Results can be filtered by title keywords using the `query` parameter.
- The `limit` parameter caps the number of results and defaults to 10.
- To retrieve the complete text of an individual announcement, use [ojk-go-id/get-release](get-release.md).
- Data comes from Indonesia Financial Services Authority and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ojk-go-id/list-press-releases.json`](../../../catalog/models/ojk-go-id/list-press-releases.json) · Store page: https://www.sandbase.ai/model/ojk-go-id/list-press-releases
