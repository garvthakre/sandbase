# DVIDS US Defense Public Media Archive List Feature Releases API: pricing, parameters and code examples

`dvidshub/list-feature-releases` · data API · DVIDS US Defense Public Media Archive · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dvids-us-defense-public-media-archive.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dvidshub%2Flist-feature-releases#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Get public defense media releases published under a DVIDS feature slug. Filter assets by media type and limit the returned result count.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dvidshub%2Flist-feature-releases#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dvidshub%2Flist-feature-releases#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dvidshub/list-feature-releases", "feature_slug": "SECDEFHegseth"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dvidshub/list-feature-releases', {'feature_slug': 'SECDEFHegseth'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dvidshub/list-feature-releases", {
  "feature_slug": "SECDEFHegseth"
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
	result, err := c.Run(ctx, "dvidshub/list-feature-releases", sandbase.Params{
		"feature_slug": "SECDEFHegseth",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dvidshub/list-feature-releases` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of items to return (default 20, max 100).  |
| `media_type` | string |  | Optional filter to restrict returned items to one media type.  |
| `feature_slug` | string | yes | DVIDS feature slug (e.g. 'SECDEFHegseth').  |

## Details

This API retrieves public defense media releases published under a specific DVIDS feature collection slug. It requires a feature slug and accepts optional parameters to limit result counts and filter by media type.

### Use cases

- Monitor public military news and visual assets tied to designated official campaigns or leadership initiatives.
- Aggregate media coverage related to a specific Defense Department special topic into external portals.
- Filter and download high-resolution imagery published under an active DVIDS feature collection.
- Track updates across featured events without scraping the underlying DVIDS RSS feeds.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dvidshub/list-feature-releases" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"feature_slug": "SECDEFHegseth"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `feature_slug` | string | Yes | DVIDS feature slug (e.g. 'SECDEFHegseth'). |
| `limit` | number | No | Maximum number of items to return (default 20, max 100). |
| `media_type` | string | No | Optional filter to restrict returned items to one media type. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "feature_slug": "SECDEFHegseth",
  "feed_title": "DVIDS Search RSS Feed: feature",
  "items": [
    {
      "asset_id": "10178339",
      "asset_type": "image",
      "author": "PO2 Alec Kramer",
      "description": "Sailors and officers assigned to Navy Medicine Readiness and Training Command Bethesda attend a command holiday social at Walter Reed National Military Medic...",
      "guid": "image:10178339",
      "published_at": "Mon, 28 Dec 2026 07:56:21 -0500",
      "thumbnail_url": null,
      "title": "NMRTC Bethesda Celebrates the Holiday Season During a Holiday Social",
      "url": "https://www.dvidshub.net/image/10178339/nmrtc-bethesda-celebrates-holiday-season-during-holiday-social"
    }
  ],
  "source_url": "https://www.dvidshub.net/rss/feature/SECDEFHegseth",
  "total": 20
}
```

### Response fields

| Field | Meaning |
|---|---|
| `feature_slug` | The unique identifier of the DVIDS feature collection requested. |
| `feed_title` | The title of the originating DVIDS RSS feed. |
| `source_url` | The original DVIDS RSS feed URL used to retrieve the media items. |
| `total` | The number of media release items returned in the current response. |
| `items[].asset_id` | The unique numeric ID assigned to the media asset by DVIDS. |
| `items[].asset_type` | The type of media asset, such as 'image' or 'news'. |
| `items[].author` | The name or military title of the individual who produced or filed the asset. |
| `items[].published_at` | The publication date and time formatted as an RFC 2822 timestamp. |
| `items[].url` | The direct web link to the media item on the DVIDS portal. |

### Notes

- The 'limit' parameter accepts an integer up to 100 and defaults to 20 when omitted.
- You can restrict returned assets to a single format using the 'media_type' parameter (such as 'news' or 'image').
- To retrieve items by unit or general keyword instead of a feature slug, use [dvidshub/list-unit-releases](list-unit-releases.md) or [dvidshub/list-by-tag](list-by-tag.md).
- Data comes from DVIDS US Defense Public Media Archive and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dvidshub/list-feature-releases.json`](../../../catalog/models/dvidshub/list-feature-releases.json) · Store page: https://www.sandbase.ai/model/dvidshub/list-feature-releases
