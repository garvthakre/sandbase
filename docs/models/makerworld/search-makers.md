# MakerWorld Maker Search API: pricing, parameters and code examples

`makerworld/search-makers` · data API · MakerWorld · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/makerworld.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=makerworld%2Fsearch-makers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To resolve a maker name to a uid for get_maker.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=makerworld%2Fsearch-makers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=makerworld%2Fsearch-makers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "makerworld/search-makers", "keyword": "bambu"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('makerworld/search-makers', {'keyword': 'bambu'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("makerworld/search-makers", {
  "keyword": "bambu"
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
	result, err := c.Run(ctx, "makerworld/search-makers", sandbase.Params{
		"keyword": "bambu",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/makerworld/search-makers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `offset` | number |  | Offset.  |
| `keyword` | string | yes | Keyword.  |

## Details

This API searches MakerWorld creator profiles by display name or handle and returns a paginated list of matching maker summaries. It accepts a text keyword along with optional limit and offset parameters. Each result contains creator identifiers, verification status, account level, and engagement metrics such as follower and download counts.

### Use cases

- Resolving a maker's display name or handle to their numeric UID for detailed profile lookups.
- Searching for verified or high-volume 3D model creators by keyword.
- Powering creator search and autocomplete features in 3D printing applications.
- Benchmarking creator follower, like, and download statistics against search queries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/makerworld/search-makers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "bambu", "limit": 5}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | Keyword. |
| `limit` | number | No | Limit. |
| `offset` | number | No | Offset. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 5,
  "keyword": "bambu",
  "limit": 5,
  "next_offset": 5,
  "observed_at_ms": 1798333160593,
  "offset": 0,
  "results": [
    {
      "avatar": "https://public-cdn.bblmw.com/avatar/3775313024/2024-01-04_787b090ab2c8d.jpg",
      "certificated": true,
      "created_at": "2022-07-05T02:43:45Z",
      "design_count": 0,
      "download_count": 0,
      "fan_count": 1526,
      "follow_count": 2,
      "handle": "BambuFilament",
      "level": 18,
      "like_count": 0,
      "name": "Bambu Filament",
      "public_print_profile_count": 0,
      "uid": 3775313024,
      "url": "https://makerworld.com/en/@BambuFilament"
    }
  ],
  "total": 158
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].uid` | Unique numeric identifier of the maker. |
| `results[].handle` | Unique account handle for the maker, used in profile URLs. |
| `results[].name` | Display name of the maker. |
| `results[].certificated` | Boolean indicating whether the maker has a verified account. |
| `results[].level` | Platform level assigned to the maker account. |
| `results[].fan_count` | Total number of followers subscribed to the maker. |
| `results[].download_count` | Total number of model downloads across all designs published by the maker. |
| `results[].created_at` | Account creation date and time in UTC ISO 8601 format. |
| `next_offset` | Cursor value to supply as the offset parameter in the subsequent request to fetch the next page. |
| `total` | Total number of makers matching the provided keyword. |

### Notes

- Paginate through results by passing the returned `next_offset` value as the `offset` parameter in subsequent requests.
- Use the `uid` from the results to retrieve full profile data with [makerworld/get-maker](get-maker.md).
- Results return an empty `results` array when no creators match the provided `keyword`.
- Data comes from MakerWorld and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/makerworld/search-makers.json`](../../../catalog/models/makerworld/search-makers.json) · Store page: https://www.sandbase.ai/model/makerworld/search-makers
