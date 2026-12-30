# U.S. CPSC (cpsc.gov) Latest Recalls API: pricing, parameters and code examples

`cpsc/latest-recalls` · data API · U.S. CPSC (cpsc.gov) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/u-s-cpsc-cpsc-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cpsc%2Flatest-recalls#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Check which recalls were announced most recently without filters.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cpsc%2Flatest-recalls#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cpsc%2Flatest-recalls#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cpsc/latest-recalls"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cpsc/latest-recalls', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cpsc/latest-recalls", {});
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
	result, err := c.Run(ctx, "cpsc/latest-recalls", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cpsc/latest-recalls` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Return at most this many of the feed's items (newest first).  |

## Details

This endpoint returns the latest consumer product recall notices published by the U.S. Consumer Product Safety Commission (CPSC) in reverse chronological order. Each entry includes the notice title, publication date, hazard summary, and direct URL to the full announcement. It accepts an optional parameter to restrict the maximum number of items returned.

### Use cases

- Displaying a live stream of recent product safety recalls on an internal risk dashboard.
- Monitoring daily recall announcements to identify affected inventory or retail listings.
- Triggering alert notifications whenever a new consumer safety hazard is published.
- Extracting recall URLs to fetch complete notice records and remedy details.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cpsc/latest-recalls" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Return at most this many of the feed's items (newest first). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 40,
  "feed_count": 40,
  "feed_title": "Recall List",
  "observed_at_ms": 1798441372224,
  "recalls": [
    {
      "published": "2026-12-17",
      "summary": "The swing’s seats in the playground equipment can detach, posing a risk of serious injury from fall hazard.",
      "title": "American Play Recalls Vuly Play Children’s Playground Equipment Due to Risk of Serious Injury from Fall Hazard",
      "url": "https://www.cpsc.gov/Recalls/2027/American-Play-Recalls-Vuly-Play-Childrens-Playground-Equipment-Due-to-Risk-of-Serious-Injury-from-Fall-Hazard"
    }
  ],
  "source_url": "https://www.cpsc.gov/Newsroom/CPSC-RSS-Feed/Recalls-RSS"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of recall items returned in the current response. |
| `feed_count` | The total number of items available in the source recall feed. |
| `feed_title` | The title identifier of the recall feed, such as 'Recall List'. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the feed was retrieved. |
| `recalls[]` | An array containing the latest recall notices, sorted newest first. |
| `recalls[].published` | The publication date of the recall notice in YYYY-MM-DD format. |
| `recalls[].summary` | A brief description explaining the product hazard and related safety risks. |
| `recalls[].title` | The full title of the recall notice, typically specifying the manufacturer, product, and defect. |
| `recalls[].url` | The URL to the official CPSC webpage for the recall notice. |
| `source_url` | The URL of the CPSC RSS feed providing the recall list. |

### Notes

- Set the optional `limit` parameter to cap the number of items returned from the feed.
- Pass a `recalls[].url` value to [cpsc/get-recall](get-recall.md) to retrieve the full recall announcement and remedy instructions.
- For historical records or targeted searches by date or category, use [cpsc/list-recalls](list-recalls.md).
- Data comes from U.S. CPSC (cpsc.gov) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cpsc/latest-recalls.json`](../../../catalog/models/cpsc/latest-recalls.json) · Store page: https://www.sandbase.ai/model/cpsc/latest-recalls
