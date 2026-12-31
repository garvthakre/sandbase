# Supreme Court of India Notices and Circulars API: pricing, parameters and code examples

`sci-gov-in/list-notices` · data API · Supreme Court of India · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/supreme-court-of-india.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sci-gov-in%2Flist-notices#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Checking Supreme Court registry notices, administrative circulars, practice directions, and advisories.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sci-gov-in%2Flist-notices#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sci-gov-in%2Flist-notices#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sci-gov-in/list-notices"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sci-gov-in/list-notices', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sci-gov-in/list-notices", {});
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
	result, err := c.Run(ctx, "sci-gov-in/list-notices", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sci-gov-in/list-notices` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum notices to return (default 25, max 100).  |
| `query` | string |  | Optional case-insensitive keyword filter across notice titles.  |

## Details

Returns official notices, practice directions, administrative circulars, and advisories published by the Supreme Court of India registry. The API accepts an optional result limit and a text query to filter notices by title keywords. Each item includes the title of the circular and a direct URL to the full PDF document.

### Use cases

- Track administrative court schedule changes, such as facility closures or registry operational hours.
- Monitor updates to procedural rules and practice directions governing how cases and adjournments are handled.
- Archive official Supreme Court notices and circulars automatically into internal document repositories.
- Search for specific court orders regarding internal record management or administrative proceedings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sci-gov-in/list-notices" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum notices to return (default 25, max 100). |
| `query` | string | No | Optional case-insensitive keyword filter across notice titles. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "items": [
    {
      "document_url": "https://cdnbbsr.s3waas.gov.in/s3ec0490f1f4972d133619a60c30f3559e/uploads/2026/12/2026122316.pdf",
      "title": "Regarding closure of gates from 24.12.2026 to 03.01.2027"
    }
  ],
  "total_count": 110
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of notice items returned in the current response. |
| `total_count` | The total number of available notices matching the query across all pages. |
| `items` | A list containing the notice and circular records. |
| `items[].title` | The official subject heading or title describing the contents of the notice. |
| `items[].document_url` | Direct HTTPS link to download the official notice as a PDF file. |

### Notes

- The `limit` parameter defaults to 25 and cannot exceed a maximum of 100 results per request.
- The `query` parameter performs a case-insensitive substring match against the notice titles.
- To access official judicial decisions rather than administrative circulars, use [sci-gov-in/list-latest-orders](list-latest-orders.md), or track public announcements via [sci-gov-in/list-press-releases](list-press-releases.md).
- Data comes from Supreme Court of India and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sci-gov-in/list-notices.json`](../../../catalog/models/sci-gov-in/list-notices.json) · Store page: https://www.sandbase.ai/model/sci-gov-in/list-notices
