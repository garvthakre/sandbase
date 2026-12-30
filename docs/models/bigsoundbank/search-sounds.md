# BigSoundBank Search Sounds API: pricing, parameters and code examples

`bigsoundbank/search-sounds` · data API · BigSoundBank · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bigsoundbank.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bigsoundbank%2Fsearch-sounds#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find free, no-attribution sound effects for a video, game or podcast: "car door slam", "city street ambience", the newest uploads, or everything in a UCS category such as DOOR.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bigsoundbank%2Fsearch-sounds#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bigsoundbank%2Fsearch-sounds#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bigsoundbank/search-sounds"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bigsoundbank/search-sounds', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bigsoundbank/search-sounds", {});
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
	result, err := c.Run(ctx, "bigsoundbank/search-sounds", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bigsoundbank/search-sounds` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A bigsoundbank.com/search URL; supplies its q, CatID, tri, type, mode, duree, frequence and page unless those inputs are given.  |
| `sort` | string |  | Default popular.  |
| `query` | string |  | Keywords, 1-2 English nouns work best (door, rain, engine).  |
| `category` | string |  | UCS category code: a top-level one such as DOOR, AMB, VEH, WATR or a subcategory such as DOORWood or VEHDoor (see suggested_categories and each sound's categories). Pattern: ^[A-Za-z]+$.  |
| `channels` | string |  | Channels.  |
| `duration` | string |  | Length bucket.  |
| `sound_type` | string |  | The site's Type class. single is one clean isolated sound (the right pick for an isolated effect such as a footstep, a door or a prop); soundscape is an ambience; foley is NOT a subject but the site's production-method…  |
| `sample_rate` | number |  | Sample rate.  |
| `continuation` | string |  | Cursor from a previous call (the next page number).  |

## Details

This API searches BigSoundBank's catalog of CC0 sound effects and audio ambiences. It supports keyword queries, Universal Category System (UCS) category codes, and filters for duration, channel count, sound type, and sample rate. Results return sound metadata, category tags, duration, licensing details, and direct MP3 preview URLs.

### Use cases

- Find royalty-free sound effects such as door slams or footsteps for video and game projects.
- Browse ambient background soundscapes using specific UCS category codes like AMB or WATR.
- Filter for short, isolated sound clips using the single sound type to populate UI audio libraries.
- Retrieve preformatted attribution strings and MP3 preview links for in-app audio search interfaces.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bigsoundbank/search-sounds" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | UCS category code: a top-level one such as DOOR, AMB, VEH, WATR or a subcategory such as DOORWood or VEHDoor (see suggested_categories and each sound's categories). Pattern: ^[A-Za-z]+$. |
| `channels` | string | No | Channels. |
| `continuation` | string | No | Cursor from a previous call (the next page number). |
| `duration` | string | No | Length bucket. |
| `query` | string | No | Keywords, 1-2 English nouns work best (door, rain, engine). |
| `sample_rate` | number | No | Sample rate. |
| `sort` | string | No | Default popular. |
| `sound_type` | string | No | The site's Type class. single is one clean isolated sound (the right pick for an isolated effect such as a footstep, a door or a prop); soundscape is an ambience; foley is NOT a subject but the site's production-method class for imitated sounds performed with a foley technique (coconut-shell hooves, steps in a tray of gravel or snow), a few dozen sounds in all, so do not use it to find footsteps, cloth or props: search those by query or UCS category (footsteps are FEET / FEETHmn) with single. |
| `url` | string | No | A bigsoundbank.com/search URL; supplies its q, CatID, tri, type, mode, duree, frequence and page unless those inputs are given. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": null,
  "channels": null,
  "count": 40,
  "duration": null,
  "observed_at_ms": 1798475515787,
  "page": 1,
  "page_size": 40,
  "query": null,
  "sample_rate": null,
  "sort": "popular",
  "sound_type": null,
  "sounds": [
    {
      "attribution": "\"Ouverture Ringtone - iPhone\", BigSoundBank.com (https://bigsoundbank.com/ouverture-ringtone-iphone-s1699.html), CC0 1.0",
      "categories": [
        "COMCell"
      ],
      "creator": null,
      "description": "Original ringtone \"Ouverture\" of the Apple iPhone.",
      "download_url": null,
      "duration_seconds": 31,
      "format": null,
      "id": 1699,
      "license": {
        "attribution_required": false,
        "code": "CC0-1.0",
        "commercial_use": true,
        "label": "CC0 (public domain): Free and royalty-free",
        "name": "Creative Commons CC0 1.0 Universal (also offered as WTFPL or a public domain dedication)",
        "terms_url": "https://bigsoundbank.com/licenses.html",
        "url": "https://creativecommons.org/publicdomain/zero/1.0/"
      },
      "page_url": "https://bigsoundbank.com/ouverture-ringtone-iphone-s1699.html",
      "preview_url": "https://bigsoundbank.com/UPLOAD/mp3/1699.mp3",
      "sample_rate": null,
      "tags": null,
      "title": "Ouverture Ringtone - iPhone"
    }
  ],
  "source_url": "https://bigsoundbank.com/search",
  "suggested_categories": [],
  "total": 3584,
  "total_pages": 90
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | The total number of sounds matching the query and filter criteria. |
| `page` | The current page number of the search results. |
| `sounds[].id` | The unique numeric identifier for the sound. |
| `sounds[].title` | The display name of the sound effect. |
| `sounds[].description` | A text summary describing the sound recording. |
| `sounds[].categories[]` | Universal Category System (UCS) category code assigned to the sound, such as COMCell. |
| `sounds[].duration_seconds` | The total length of the audio track in seconds. |
| `sounds[].preview_url` | Direct URL to stream or preview the audio file in MP3 format. |
| `sounds[].attribution` | A pre-formatted attribution credit string referencing the sound title, source URL, and CC0 1.0 license. |
| `sounds[].license.code` | The standardized license identifier, such as CC0-1.0. |

### Notes

- Pagination delivers 40 results per page; pass the next page number into the continuation parameter to retrieve subsequent pages.
- The sound_type parameter accepts single for isolated clips, soundscape for background ambiences, and foley for physical studio imitations.
- To retrieve detailed metadata including tags, creator information, and multi-format download URLs, use [bigsoundbank/get-sound](get-sound.md) with the sound's numeric id.
- Data comes from BigSoundBank and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bigsoundbank/search-sounds.json`](../../../catalog/models/bigsoundbank/search-sounds.json) · Store page: https://www.sandbase.ai/model/bigsoundbank/search-sounds
