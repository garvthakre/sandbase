# FDIC Official Portal Financial Institution Letters API: pricing, parameters and code examples

`fdic/list-fils` · data API · FDIC Official Portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fdic-official-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fdic%2Flist-fils#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Tracking new FDIC supervisory guidance, rulemaking notices, reporting forms, and compliance directives addressed to insured institutions.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fdic%2Flist-fils#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fdic%2Flist-fils#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fdic/list-fils"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fdic/list-fils', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fdic/list-fils", {});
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
	result, err := c.Run(ctx, "fdic/list-fils", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fdic/list-fils` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `limit` | number |  | Limit.  |
| `query` | string |  | Query.  |

## Details

This API retrieves FDIC Financial Institution Letters (FILs) published for insured financial institutions, sorted with the newest releases first. It accepts optional parameters for search keywords, item limits, and page offset. Use this data to track supervisory guidance, regulatory relief notifications, and reporting updates.

### Use cases

- Monitor newly published FDIC compliance instructions and supervisory guidance.
- Track emergency regulatory relief announcements following natural disasters.
- Search historical institution letters for updates to specific reporting manuals and examination standards.
- Feed automated alerts into bank governance, risk, and compliance (GRC) systems.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fdic/list-fils" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `page` | number | No | Page. |
| `query` | string | No | Query. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "items": [
    {
      "categories": [
        "Regulatory Relief"
      ],
      "path": "/news/financial-institution-letters/2026/supervisory-relief-help-financial-institutions-and-19",
      "published_at": "2026-12-18",
      "published_label": "Dec 18, 2026",
      "release_number": "FIL-82-2026",
      "title": "Supervisory Relief to Help Financial Institutions and Facilitate Recovery for the Pueblo of Zuni in New Mexico Affected by Severe Storms and Flooding",
      "url": "https://www.fdic.gov/news/financial-institution-letters/2026/supervisory-relief-help-financial-institutions-and-19"
    }
  ],
  "page": 0,
  "source_url": "https://www.fdic.gov/news/financial-institution-letters?items_per_page=10"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of Financial Institution Letters returned in the current response page. |
| `page` | The zero-based page index of the current results set. |
| `source_url` | The original FDIC portal web URL corresponding to the requested query and page parameters. |
| `items[].release_number` | The official FDIC document identifier, formatted as FIL-number-year (such as FIL-82-2026). |
| `items[].title` | The official title and subject summary of the Financial Institution Letter. |
| `items[].published_at` | The publication date of the letter in ISO-8601 format (YYYY-MM-DD). |
| `items[].published_label` | The human-readable publication date string formatted as Mon DD, YYYY. |
| `items[].categories[]` | Topical classification tags assigned to the letter, such as Regulatory Relief or Laws and Regulations. |
| `items[].url` | The full HTTPS URL pointing to the letter page on the FDIC official website. |
| `items[].path` | The relative URL path component for the letter on the FDIC website. |

### Notes

- Pagination uses zero-based indexing via the `page` parameter alongside the `limit` parameter to control batch sizes.
- The optional `query` string parameter performs keyword filtering against letter titles and FDIC descriptions.
- To retrieve full letter details, text, and attachments, use the [fdic/get-fil](get-fil.md) endpoint with the release identifier or URL path.
- Data comes from FDIC Official Portal and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fdic/list-fils.json`](../../../catalog/models/fdic/list-fils.json) · Store page: https://www.sandbase.ai/model/fdic/list-fils
