# Supreme Court of India List Press Releases API: pricing, parameters and code examples

`sci-gov-in/list-press-releases` · data API · Supreme Court of India · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/supreme-court-of-india.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sci-gov-in%2Flist-press-releases#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Monitoring Supreme Court of India announcements, conferences, and official press releases.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sci-gov-in%2Flist-press-releases#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sci-gov-in%2Flist-press-releases#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sci-gov-in/list-press-releases"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sci-gov-in/list-press-releases', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sci-gov-in/list-press-releases", {});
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
	result, err := c.Run(ctx, "sci-gov-in/list-press-releases", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sci-gov-in/list-press-releases` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum press releases to return (default 10, max 50).  |
| `query` | string |  | Optional case-insensitive keyword filter.  |

## Details

This API returns official press releases published by the Supreme Court of India, providing headline titles and official web links. Requests accept an optional keyword query for filtering and an optional limit to control result volume.

### Use cases

- Tracking official announcements, events, and ceremonial functions held by the court.
- Alerting legal reporters and media desks to newly published public statements from the judiciary.
- Monitoring digital infrastructure updates and administrative initiatives such as eCommittee launches.
- Indexing public communications and international diplomatic engagements involving the Chief Justice.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sci-gov-in/list-press-releases" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum press releases to return (default 10, max 50). |
| `query` | string | No | Optional case-insensitive keyword filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 8,
  "items": [
    {
      "title": "GROUNDBREAKING CEREMONY FOR LAWYERS’ CHAMBERS AND FACILITIES FOR ARBITRATION AND MEDIATION",
      "url": "https://www.sci.gov.in/groundbreaking-ceremony-for-lawyers-chambers-and-facilities-for-arbitration-and-mediation/"
    }
  ],
  "total_count": 8
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of press release items returned in this response. |
| `items` | A list of retrieved press release entries. |
| `items[].title` | The title or headline of the official press release. |
| `items[].url` | The direct URL to the complete press release page on the Supreme Court website. |
| `total_count` | The total number of press releases matching the request criteria. |

### Notes

- The `limit` parameter defaults to 10 and accepts a maximum value of 50.
- The `query` parameter performs a case-insensitive text match against press release content.
- For administrative announcements and routine court circulars, see [sci-gov-in/list-notices](list-notices.md).
- Data comes from Supreme Court of India and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sci-gov-in/list-press-releases.json`](../../../catalog/models/sci-gov-in/list-press-releases.json) · Store page: https://www.sandbase.ai/model/sci-gov-in/list-press-releases
