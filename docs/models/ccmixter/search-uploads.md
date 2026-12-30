# ccMixter Search Uploads API: pricing, parameters and code examples

`ccmixter/search-uploads` · data API · ccMixter · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ccmixter.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ccmixter%2Fsearch-uploads#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find music beds, loops, stems or vocals that allow your use (pass commercial_use: true to drop every non-commercial licence), then read attribution and file links.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ccmixter%2Fsearch-uploads#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ccmixter%2Fsearch-uploads#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ccmixter/search-uploads"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ccmixter/search-uploads', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ccmixter/search-uploads", {});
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
	result, err := c.Run(ctx, "ccmixter/search-uploads", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ccmixter/search-uploads` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A ccmixter.org/api/query URL; its tags, reqtags, type, lic, search, user, sort, ord, limit and offset are read. Explicit inputs override it.  |
| `sort` | string |  | newest (default), oldest, rank (ccMixter's popularity rank), score (ratings), num_scores (number of ratings), remixes (most remixed), num_playlists or name (A to Z).  |
| `tags` | array |  | Tags every result must have, e.g. ["acappella"], ["stem", "instrumental"], ["sample"] or a tempo bucket such as ["bpm_110_115"] (5-BPM buckets, three digits below 100: bpm_090_095).  |
| `user` | string |  | Only uploads by this ccMixter login name, e.g. JeffSpeed68.  |
| `limit` | number |  | Uploads per page, 1 to 10 (default 10). ccMixter fails on larger pages and on pages past about 32 KB; an oversized page is retried smaller (10, 5, 3, 2, 1).  |
| `query` | string |  | Words to search for in titles, artists and descriptions (all words must match).  |
| `license` | array |  | Licences to include (any of them); every version counts (BY 2.5, 3.0 and 4.0).  |
| `any_tags` | array |  | Tags of which at least one must match, e.g. ["jazz", "funk"]. Cannot be combined with several licences or commercial_use.  |
| `continuation` | string |  | Cursor from a previous call's continuation.  |
| `commercial_use` | boolean |  | true keeps only licences that allow commercial use (by, by-sa, cc0), dropping BY-NC, NC-Sampling+ and Sampling+.  |

## Details

This API returns metadata, file links, and licensing details for Creative Commons audio uploads hosted on ccMixter, including stems, a cappellas, samples, and remixes. It accepts optional filters such as text queries, mandatory or optional tags, creator usernames, specific licenses, or a commercial-use flag. Results provide track durations, BPM, attribution strings, and file download links without returning raw audio bytes.

### Use cases

- Find instrumental tracks cleared for commercial video production by filtering with commercial_use set to true.
- Search for vocal stems or a cappellas within a specific tempo range using BPM bucket tags.
- List remixes and audio samples published by a specific ccMixter user handle.
- Obtain preformatted attribution credits and file download URLs for Creative Commons audio used in multimedia projects.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ccmixter/search-uploads" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `any_tags` | array<string> | No | Tags of which at least one must match, e.g. ["jazz", "funk"]. Cannot be combined with several licences or commercial_use. |
| `commercial_use` | boolean | No | true keeps only licences that allow commercial use (by, by-sa, cc0), dropping BY-NC, NC-Sampling+ and Sampling+. |
| `continuation` | string | No | Cursor from a previous call's continuation. |
| `license` | array<string> | No | Licences to include (any of them); every version counts (BY 2.5, 3.0 and 4.0). |
| `limit` | number | No | Uploads per page, 1 to 10 (default 10). ccMixter fails on larger pages and on pages past about 32 KB; an oversized page is retried smaller (10, 5, 3, 2, 1). |
| `query` | string | No | Words to search for in titles, artists and descriptions (all words must match). |
| `sort` | string | No | newest (default), oldest, rank (ccMixter's popularity rank), score (ratings), num_scores (number of ratings), remixes (most remixed), num_playlists or name (A to Z). |
| `tags` | array<string> | No | Tags every result must have, e.g. ["acappella"], ["stem", "instrumental"], ["sample"] or a tempo bucket such as ["bpm_110_115"] (5-BPM buckets, three digits below 100: bpm_090_095). |
| `url` | string | No | A ccmixter.org/api/query URL; its tags, reqtags, type, lic, search, user, sort, ord, limit and offset are read. Explicit inputs override it. |
| `user` | string | No | Only uploads by this ccMixter login name, e.g. JeffSpeed68. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "filters": {
    "any_tags": [],
    "commercial_use": false,
    "license": [],
    "sort": "newest",
    "tags": [],
    "user": null
  },
  "limit": 10,
  "observed_at_ms": 1798475639995,
  "offset": 0,
  "query": null,
  "results": [
    {
      "attribution": "\"restful and blue\" by softmartin featuring matthew_c_wright. Available at ccMixter.org https://ccmixter.org/files/softmartin/71622. Under CC BY 4.0 license h...",
      "bpm": null,
      "creator": {
        "name": "martinsea",
        "url": "https://ccmixter.org/people/softmartin",
        "username": "softmartin"
      },
      "description": "the sonorous piano from \" Restful Piano-Distant Trees,\" here split, spliced, chopped and changed.\nAll sounds -- except the bass and the chock -- derive from ...",
      "download_note": "ccMixter files are hotlink-protected: download_url answers 403 without a ccmixter.org referer. Open page_url to play or download.",
      "download_url": "https://ccmixter.org/content/softmartin/softmartin_-_restful_and_blue.mp3",
      "duration_seconds": 219,
      "featuring": "matthew_c_wright",
      "files": [
        {
          "channels": "stereo",
          "download_url": "https://ccmixter.org/content/softmartin/softmartin_-_restful_and_blue.mp3",
          "duration_seconds": 219,
          "filesize_bytes": 4134831,
          "format": "mp3",
          "label": "mp3",
          "media_type": "audio",
          "mime_type": "audio/mpeg",
          "name": "softmartin_-_restful_and_blue.mp3",
          "sample_rate": 44100
        }
      ],
      "filesize_bytes": 4134831,
      "format": "mp3",
      "id": 71622,
      "license": {
        "attribution_required": true,
        "ccplus": true,
        "code": "by",
        "commercial_use_allowed": true,
        "modification_allowed": true,
        "name": "CC BY 4.0",
        "note": "Commercial use allowed, with attribution.",
        "site_name": "Attribution (4.0)",
        "url": "https://creativecommons.org/licenses/by/4.0/",
        "version": "4.0"
      },
      "nsfw": false,
      "page_url": "https://ccmixter.org/files/softmartin/71622",
      "preview_url": "https://ccmixter.org/content/softmartin/softmartin_-_restful_and_blue.mp3",
      "sample_rate": 44100,
      "site_tags": [
        "media"
      ],
      "tags": [
        "instrumental"
      ],
      "title": "restful and blue",
      "uploaded_at": "2026-12-28T06:53:00"
    }
  ],
  "source_url": "https://ccmixter.org/api/query?f=json&limit=10"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].id` | The unique integer identifier of the ccMixter upload. |
| `results[].title` | The title of the uploaded track or audio work. |
| `results[].license.commercial_use_allowed` | Boolean indicating whether the applied Creative Commons license permits commercial use. |
| `results[].attribution` | A ready-to-paste attribution string naming the creators, license, and original upload URL. |
| `results[].bpm` | The tempo of the audio in beats per minute, or null if unassigned. |
| `results[].duration_seconds` | The duration of the audio track in seconds. |
| `results[].files[].download_url` | Direct URL to download the individual audio file or archive. |
| `results[].files[].filesize_bytes` | The size of the individual file measured in bytes. |

### Notes

- Audio file links in download_url reject requests lacking a ccmixter.org referer header with a 403 Forbidden status; use page_url for browser downloads.
- The limit parameter accepts values from 1 to 10 items per page, and subsequent pages can be fetched using the continuation token.
- To filter by tempo in tags, supply 5-BPM range buckets such as bpm_110_115 or zero-padded values like bpm_090_095 for tempos below 100.
- To retrieve details for a specific upload by its ID, use [ccmixter/get-upload](get-upload.md).
- Data comes from ccMixter and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ccmixter/search-uploads.json`](../../../catalog/models/ccmixter/search-uploads.json) · Store page: https://www.sandbase.ai/model/ccmixter/search-uploads
