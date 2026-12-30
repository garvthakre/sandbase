# Copart Lot Images API: pricing, parameters and code examples

`copart/lot-images` · data API · Copart · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/copart.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=copart%2Flot-images#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_lots or lot; the listing carries only one thumbnail.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=copart%2Flot-images#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=copart%2Flot-images#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "copart/lot-images", "lot_number": "51042006"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('copart/lot-images', {'lot_number': '51042006'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("copart/lot-images", {
  "lot_number": "51042006"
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
	result, err := c.Run(ctx, "copart/lot-images", sandbase.Params{
		"lot_number": "51042006",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/copart/lot-images` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lot_number` | string | yes | Pattern: ^[0-9]{5,10}$.  |

## Details

This API retrieves all published photos, 360-degree views, and videos for a specific Copart salvage lot. It accepts a lot number and returns direct CDN links for thumbnails, full-size images, and high-resolution files alongside classification metadata. Use this endpoint when you need visual assets beyond the single thumbnail provided by lot search endpoints.

### Use cases

- Building an interactive photo gallery for a vehicle details page.
- Fetching high-resolution condition images to inspect vehicle damage prior to bidding.
- Extracting 360-degree exterior views to render virtual walkarounds.
- Archiving full image sets for historical salvage auction records.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/copart/lot-images" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"lot_number": "51042006"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `lot_number` | string | Yes | Pattern: ^[0-9]{5,10}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 14,
  "lot_number": "51042006",
  "media": [
    {
      "full_url": "https://cs.copart.com/v1/AUTH_svc.pdoc00001/ids-c-prod-lpp/0426/3ab3960910bc4e55a9fd5504aae8badc_ful.jpg",
      "group": "EXTERIOR_360",
      "high_res_url": null,
      "is_video": false,
      "label": null,
      "sequence": 35,
      "thumbnail_url": "https://cs.copart.com/v1/AUTH_svc.pdoc00001/ids-c-prod-lpp/0426/3ab3960910bc4e55a9fd5504aae8badc_thb.jpg",
      "type_code": "EXT360"
    }
  ],
  "observed_at_ms": 1798476100880
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of media items returned for the lot. |
| `lot_number` | The Copart lot identifier string matching the request. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the media records were captured. |
| `media[].group` | The category of the media item, such as IMAGE or EXTERIOR_360. |
| `media[].type_code` | A short code representing the image type, such as IMG or EXT360. |
| `media[].sequence` | The display order integer for arranging the media files in a gallery. |
| `media[].label` | A short perspective or damage indicator code, such as DSFA for driver side front angle, or null if unassigned. |
| `media[].is_video` | Boolean flag indicating whether the media item is a video file. |
| `media[].thumbnail_url` | Direct URL to the low-resolution thumbnail version of the asset on Copart's CDN. |
| `media[].high_res_url` | Direct URL to the maximum-resolution version of the asset, or null if unavailable. |

### Notes

- The lot_number parameter must be a numeric string between 5 and 10 digits in length.
- If the lot number does not exist or has no published media, the request returns a not_found error.
- Use this endpoint after discovering inventory via [copart/search-lots](search-lots.md) or looking up details via [copart/lot](lot.md), as those endpoints only include a single primary thumbnail.
- Data comes from Copart and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/copart/lot-images.json`](../../../catalog/models/copart/lot-images.json) · Store page: https://www.sandbase.ai/model/copart/lot-images
