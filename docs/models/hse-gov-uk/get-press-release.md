# UK Health and Safety Executive Press Release Details API: pricing, parameters and code examples

`hse-gov-uk/get-press-release` · data API · UK Health and Safety Executive · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/uk-health-and-safety-executive.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hse-gov-uk%2Fget-press-release#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Retrieving the complete text and publication metadata of a specific HSE press release or prosecution notice.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hse-gov-uk%2Fget-press-release#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hse-gov-uk%2Fget-press-release#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hse-gov-uk/get-press-release", "id": 8963}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hse-gov-uk/get-press-release', {'id': 8963})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hse-gov-uk/get-press-release", {
  "id": 8963
});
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
	result, err := c.Run(ctx, "hse-gov-uk/get-press-release", sandbase.Params{
		"id": 8963,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hse-gov-uk/get-press-release` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | number |  | WordPress post ID (e.g. 8941).  |
| `url` | string |  | Full press.hse.gov.uk article URL.  |
| `slug` | string |  | Press release slug (e.g. landlord-sentenced-after-failing-to-carry-out-annual-gas-safety-checks).  |

## Details

This API retrieves the complete content and publication details for an individual UK Health and Safety Executive (HSE) press release. Requests accept a single identifier: a numeric post ID, an article slug, or a full article URL. It returns the full article body text, excerpt, canonical URL, and modification timestamps.

### Use cases

- Ingesting full HSE prosecution reports and penalty amounts into corporate risk monitoring systems.
- Displaying specific regulatory enforcement notices inside internal workplace safety portals.
- Conducting legal research on historical health and safety enforcement actions and sentencing outcomes.
- Resolving HSE article URLs to structured text and publication dates for compliance audits.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hse-gov-uk/get-press-release" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": 8963}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | number | No | WordPress post ID (e.g. 8941). |
| `slug` | string | No | Press release slug (e.g. landlord-sentenced-after-failing-to-carry-out-annual-gas-safety-checks). |
| `url` | string | No | Full press.hse.gov.uk article URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "body_text": "Wayne Tideswell, 62, fell approximately 13 feet through defective grate into empty storage tank\nDespite his injuries he managed to raise alarm using his smar...",
  "excerpt": "Wayne Tideswell, 62, fell approximately 13 feet through defective grate into empty storage tank Despite his injuries he managed to raise alarm using his smar...",
  "id": 8963,
  "modified_at": "2026-12-23T13:32:49",
  "published_at": "2026-12-23T13:32:49",
  "slug": "united-utilities-fined-600000-after-man-fell-into-storage-tank-and-raised-alarm-with-smart-watch",
  "title": "United Utilities fined £600,000 after man fell into storage tank and raised alarm with smart watch",
  "url": "https://press.hse.gov.uk/2026/12/23/united-utilities-fined-600000-after-man-fell-into-storage-tank-and-raised-alarm-with-smart-watch/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique numeric WordPress post ID for the press release. |
| `title` | Full headline of the press release. |
| `slug` | URL slug identifying the press release. |
| `url` | Canonical web address of the article on press.hse.gov.uk. |
| `excerpt` | Brief summary or opening snippet of the press release. |
| `body_text` | Full text of the press release, including incident summaries, quotes, and legal outcomes. |
| `published_at` | Publication timestamp in ISO 8601 format (YYYY-MM-DDTHH:MM:SS). |
| `modified_at` | Last update timestamp in ISO 8601 format (YYYY-MM-DDTHH:MM:SS). |

### Notes

- Provide exactly one lookup parameter per request: `id`, `slug`, or `url`.
- To discover available IDs and slugs for recent announcements, use [hse-gov-uk/list-press-releases](list-press-releases.md).
- Timestamps in `published_at` and `modified_at` are provided in ISO 8601 format without explicit UTC offset indicators.
- Data comes from UK Health and Safety Executive and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hse-gov-uk/get-press-release.json`](../../../catalog/models/hse-gov-uk/get-press-release.json) · Store page: https://www.sandbase.ai/model/hse-gov-uk/get-press-release
