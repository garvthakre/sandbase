# National Laboratory of the Rockies List Publications API: pricing, parameters and code examples

`nlr/list-publications` · data API · National Laboratory of the Rockies · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/national-laboratory-of-the-rockies.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nlr%2Flist-publications#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Listing recent NLR / NREL technical reports and downloadable PDFs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nlr%2Flist-publications#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nlr%2Flist-publications#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nlr/list-publications"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nlr/list-publications', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nlr/list-publications", {});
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
	result, err := c.Run(ctx, "nlr/list-publications", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nlr/list-publications` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum publications to return (default 20, max 100).  |
| `query` | string |  | Optional case-insensitive keyword filter on publication title or citation.  |

## Details

This API returns recent technical reports, fact sheets, and direct PDF document links from the National Laboratory of the Rockies research database. It accepts an optional keyword query to filter by title or citation, as well as an optional result limit parameter. When called with an empty request body, it returns the most recent default set of publications.

### Use cases

- Locating direct PDF download links for recent laboratory technical reports.
- Searching published laboratory research by specific energy domain keywords.
- Indexing new laboratory fact sheets and technical citations into an internal bibliography.
- Displaying recent research publication updates on an institutional dashboard.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nlr/list-publications" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum publications to return (default 20, max 100). |
| `query` | string | No | Optional case-insensitive keyword filter on publication title or citation. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "citation": "NLR Technical Report (2026)",
      "pdf_url": "https://docs.nlr.gov/docs/fy26osti/91898.pdf",
      "title": "2025 U.S. Geothermal Market Report"
    }
  ],
  "source_url": "https://www.nlr.gov/research/publications",
  "total": 8
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items` | List of publication records matching the request. |
| `items[].citation` | Citation string indicating the publication type and release year. |
| `items[].pdf_url` | Direct URL pointing to the downloadable PDF file for the publication. |
| `items[].title` | The formal title of the technical report or publication. |
| `source_url` | The web URL of the publications directory where these items are hosted. |
| `total` | The total count of publication items returned in the response array. |

### Notes

- The limit parameter controls the number of returned publications, defaulting to 20 with a maximum value of 100.
- The query parameter performs a case-insensitive keyword search against both the publication title and citation fields.
- For broader keyword queries across laboratory web pages rather than reports only, refer to [nlr/search-site](search-site.md).
- Data comes from National Laboratory of the Rockies and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nlr/list-publications.json`](../../../catalog/models/nlr/list-publications.json) · Store page: https://www.sandbase.ai/model/nlr/list-publications
