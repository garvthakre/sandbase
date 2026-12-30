# Instagram Story Details API: pricing, parameters and code examples

`instagram/story` · data API · Instagram · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/instagram.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=instagram%2Fstory#inspect)

**Price:** variable (reference: $0.0022) · **Modes:** sync

Get media files, author details, posting time, and stickers from an active Instagram story using its link or numeric ID.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.0022**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=instagram%2Fstory#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=instagram%2Fstory#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "instagram/story", "url": "https://www.instagram.com/stories/nasa/4029751009399397766/"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('instagram/story', {'url': 'https://www.instagram.com/stories/nasa/4029751009399397766/'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("instagram/story", {
  "url": "https://www.instagram.com/stories/nasa/4029751009399397766/"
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
	result, err := c.Run(ctx, "instagram/story", sandbase.Params{
		"url": "https://www.instagram.com/stories/nasa/4029751009399397766/",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/instagram/story` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | The story's link, such as https://www.instagram.com/stories/nasa/4029751009399397766/, or its numeric id alone. Short share links (instagram.com/s/...) are not accepted and are refused with no charge. A story stays…  |

## Details

This endpoint retrieves media assets, timestamps, author metadata, and interactive stickers placed on an active Instagram story. It requires either the direct story web link or its numeric identifier as input. Stories remain accessible only during their standard 24-hour availability window.

### Use cases

- Archive media assets and overlay elements from brand stories before expiration.
- Track influencer sticker links and tagged account mentions across active campaigns.
- Inspect competitor story content and posting schedules in real time.
- Collect interactive poll and link sticker placements from public profile stories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/instagram/story" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.instagram.com/stories/nasa/4029751009399397766/"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | The story's link, such as https://www.instagram.com/stories/nasa/4029751009399397766/, or its numeric id alone. Short share links (instagram.com/s/...) are not accepted and are refused with no charge. A story stays available for 24 hours after it is posted. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": null,
  "found": false,
  "reason": "not_found"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data` | Story information object containing media and metadata, or null when unavailable. |
| `found` | Boolean flag indicating whether the requested story was located and active. |
| `reason` | Error explanation code such as not_found when the story cannot be retrieved. |

### Notes

- Accepts standard story URLs such as instagram.com/stories/username/id/ or standalone numeric story IDs.
- Rejects short share links formatted as instagram.com/s/... without processing.
- Stories expire and become unavailable 24 hours after being posted.
- Returns found as false with reason set to not_found if the story has expired or does not exist.

### Pricing

Billed at the data source's reported cost for the call, at most $0.0022 per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/instagram/story.json`](../../../catalog/models/instagram/story.json) · Store page: https://www.sandbase.ai/model/instagram/story
