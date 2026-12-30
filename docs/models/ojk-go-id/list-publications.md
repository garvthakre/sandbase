# Indonesia Financial Services Authority List Publications API: pricing, parameters and code examples

`ojk-go-id/list-publications` · data API · Indonesia Financial Services Authority · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/indonesia-financial-services-authority.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ojk-go-id%2Flist-publications#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding OJK banking snapshots, Islamic finance reports, and regulatory roadmaps.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ojk-go-id%2Flist-publications#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ojk-go-id%2Flist-publications#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ojk-go-id/list-publications"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ojk-go-id/list-publications', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ojk-go-id/list-publications", {});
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
	result, err := c.Run(ctx, "ojk-go-id/list-publications", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ojk-go-id/list-publications` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum items to return (default 10).  |
| `query` | string |  | Optional keyword filter across publication titles.  |
| `language` | string |  | Language edition: id (default) or en.  |

## Details

This API lists official publications, supervisory reports, and financial roadmaps published by the Indonesia Financial Services Authority (OJK). It returns publication titles, publication dates, and direct links to the official OJK website. Requests take optional parameters for keyword filtering, language selection, and result limits.

### Use cases

- Tracking releases of Indonesian Islamic banking snapshot reports.
- Searching for published supervisory frameworks and capital market roadmaps.
- Verifying lists of registered professional certification institutions (LSP).
- Monitoring new financial services research and regulatory guidelines for compliance reviews.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ojk-go-id/list-publications" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `language` | string | No | Language edition: id (default) or en. |
| `limit` | number | No | Maximum items to return (default 10). |
| `query` | string | No | Optional keyword filter across publication titles. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "date": "12 November 2026",
      "title": "Snapshot Perbankan Syariah Indonesia September 2026",
      "url": "https://www.ojk.go.id/id/berita-dan-kegiatan/publikasi/Pages/Snapshot-Perbankan-Syariah-Indonesia-September-2026.aspx"
    }
  ],
  "language": "id",
  "returned": 10,
  "total_matched": 10,
  "url": "https://www.ojk.go.id/id/berita-dan-kegiatan/publikasi/Default.aspx"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of publication records matching the search criteria. |
| `items[].date` | Publication date formatted as day, localized month name, and year. |
| `items[].title` | Official title of the publication. |
| `items[].url` | Direct URL to the publication page on the OJK website. |
| `language` | Language code of the publication feed, either 'id' or 'en'. |
| `returned` | Number of publication items included in the response. |
| `total_matched` | Total number of publications matching the request parameters. |
| `url` | Source URL of the OJK publication index page accessed for the query. |

### Notes

- The 'language' parameter defaults to 'id' (Indonesian) and can be set to 'en' (English).
- The 'limit' parameter controls the maximum number of items returned, with a default of 10.
- For news announcements and official media statements rather than formal publications, query [ojk-go-id/list-press-releases](list-press-releases.md).
- Data comes from Indonesia Financial Services Authority and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ojk-go-id/list-publications.json`](../../../catalog/models/ojk-go-id/list-publications.json) · Store page: https://www.sandbase.ai/model/ojk-go-id/list-publications
