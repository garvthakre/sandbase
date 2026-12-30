# Telecom Regulatory Authority of India List Press Releases API: pricing, parameters and code examples

`trai-gov-in/list-press-releases` · data API · Telecom Regulatory Authority of India · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/telecom-regulatory-authority-of-india.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=trai-gov-in%2Flist-press-releases#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Monitoring TRAI press releases, network quality reports, and telecom announcements in India.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=trai-gov-in%2Flist-press-releases#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=trai-gov-in%2Flist-press-releases#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "trai-gov-in/list-press-releases"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('trai-gov-in/list-press-releases', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("trai-gov-in/list-press-releases", {});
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
	result, err := c.Run(ctx, "trai-gov-in/list-press-releases", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/trai-gov-in/list-press-releases` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum items to return (default 20).  |
| `query` | string |  | Optional keyword filter across title and division.  |

## Details

This API retrieves press releases published by the Telecom Regulatory Authority of India (TRAI), including release dates, titles, and links to official PDF files. It accepts an optional keyword string to filter releases by title or division, alongside a parameter to control the maximum number of results returned.

### Use cases

- Tracking monthly telecom subscription and market share reports released by TRAI.
- Monitoring mobile network quality assessment drives across specific Indian cities and districts.
- Archiving official press release PDF announcements for telecom regulatory compliance.
- Automating news feeds and alerts for regulatory announcements in the Indian telecommunications sector.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/trai-gov-in/list-press-releases" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum items to return (default 20). |
| `query` | string | No | Optional keyword filter across title and division. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "date": "24/12/2026",
      "division": null,
      "pdf_url": "https://www.trai.gov.in/sites/default/files/2026-12/PR_No176of2026.pdf",
      "title": "TRAI Assesses Mobile Network Quality Across Khordha District, Odisha."
    }
  ],
  "returned": 20,
  "total_matched": 30,
  "url": "https://www.trai.gov.in/notifications/press-release"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of press release records matching the request. |
| `items[].date` | Publication date of the press release, formatted as DD/MM/YYYY. |
| `items[].division` | Name of the TRAI administrative division that published the release, or null if unassigned. |
| `items[].pdf_url` | Direct URL pointing to the full press release document in PDF format. |
| `items[].title` | Official headline or title of the press release. |
| `returned` | Total count of press release items returned in the current response. |
| `total_matched` | Total number of press releases matching the filter criteria across all pages. |
| `url` | Source URL on the official TRAI portal corresponding to the listing. |

### Notes

- The limit parameter controls the number of results and defaults to 20 when omitted.
- The query parameter performs a keyword match against both the release title and division fields.
- Publication dates are returned as DD/MM/YYYY strings rather than ISO 8601 timestamps.
- To access statutory rules or enforcement orders rather than press statements, refer to [trai-gov-in/list-regulations](list-regulations.md) and [trai-gov-in/list-directions](list-directions.md).
- Data comes from Telecom Regulatory Authority of India and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/trai-gov-in/list-press-releases.json`](../../../catalog/models/trai-gov-in/list-press-releases.json) · Store page: https://www.sandbase.ai/model/trai-gov-in/list-press-releases
