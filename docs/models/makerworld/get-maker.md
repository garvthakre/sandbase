# MakerWorld Maker Profile API: pricing, parameters and code examples

`makerworld/get-maker` · data API · MakerWorld · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/makerworld.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=makerworld%2Fget-maker#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When a design card or search result gave you a maker uid.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=makerworld%2Fget-maker#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=makerworld%2Fget-maker#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "makerworld/get-maker", "uid": 3599505738}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('makerworld/get-maker', {'uid': 3599505738})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("makerworld/get-maker", {
  "uid": 3599505738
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
	result, err := c.Run(ctx, "makerworld/get-maker", sandbase.Params{
		"uid": 3599505738,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/makerworld/get-maker` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `uid` | number | yes | Maker uid, e.g. 3599505738.  |

## Details

This API returns a maker's complete public profile using their numeric user ID. The response includes account metadata, level, follower counts, aggregate print and download statistics, earned badges, and featured designs.

### Use cases

- Display creator biography, level, and stats on a 3D model product page.
- Track maker performance metrics such as total design downloads, print counts, and followers.
- Verify creator reputation by inspecting official status, certification, and earned platform badges.
- Retrieve featured and pinned design IDs to showcase a creator's highlighted portfolio.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/makerworld/get-maker" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"uid": 3599505738}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `uid` | number | Yes | Maker uid, e.g. 3599505738. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "avatar": "https://public-cdn.bblmw.com/avatar/3599505738/2025-01-06_bea807ce70a77.webp",
  "badges": [
    {
      "description": "Earn this badge when visit MakerWorld more than 20 days in last 30days UTC time",
      "id": 9,
      "title": "MakerWorld Guardian"
    }
  ],
  "bio": "3d Printing ",
  "bio_translated": null,
  "boost_gained": 277,
  "certificated": false,
  "collection_count": 67598,
  "design_count": 15,
  "design_download_count": 48743,
  "design_print_count": 38567,
  "download_count": 231205,
  "fan_count": 2181,
  "featured_design_count": 0,
  "featured_designs": [
    {
      "cover": "https://makerworld.bblmw.com/makerworld/model/US8db7d8dc498cc2/design/2159bba3cd5a8f55.png",
      "id": 3327604,
      "is_exclusive": true,
      "slug": "soap-holder-self-draining-ribbed-organizer",
      "title": "Soap Holder - Self Draining Ribbed Organizer",
      "url": "https://makerworld.com/en/models/3327604-soap-holder-self-draining-ribbed-organizer"
    }
  ],
  "follow_count": 2,
  "handle": "3d.man",
  "is_official": false,
  "level": 21,
  "like_count": 19100,
  "links": [
    "https://www.tiktok.com/@3d.man29"
  ],
  "name": "3D Man",
  "observed_at_ms": 1798333156644,
  "pinned_design_ids": [
    3327604
  ],
  "print_profile_download_count": 96126,
  "print_profile_print_count": 63880,
  "public_print_profile_count": 0,
  "uid": 3599505738,
  "url": "https://makerworld.com/en/@3d.man",
  "win_contest_count": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `uid` | Unique numeric identifier for the maker. |
| `handle` | Unique URL handle for the creator profile. |
| `name` | Display name of the maker. |
| `level` | Current platform level achieved by the creator. |
| `fan_count` | Total number of followers for this creator. |
| `design_download_count` | Total number of times designs published by this maker have been downloaded. |
| `badges[].title` | Name of an award or achievement badge earned by the creator. |
| `featured_designs[].id` | Numeric identifier of a model featured on the maker's profile. |
| `pinned_design_ids[]` | Numeric model identifiers pinned to the top of the maker's profile. |
| `observed_at_ms` | Unix timestamp in milliseconds when the profile snapshot was captured. |

### Notes

- Only numeric `uid` values are accepted; creator handles cannot be passed directly into this endpoint.
- Use [makerworld/search-makers](search-makers.md) to look up a creator's `uid` if you only have their name or handle.
- Detailed model data for IDs found in `featured_designs` or `pinned_design_ids` can be retrieved using [makerworld/get-model](get-model.md).
- Data comes from MakerWorld and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/makerworld/get-maker.json`](../../../catalog/models/makerworld/get-maker.json) · Store page: https://www.sandbase.ai/model/makerworld/get-maker
