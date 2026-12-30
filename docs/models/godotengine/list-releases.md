# Godot Engine List Releases API: pricing, parameters and code examples

`godotengine/list-releases` · data API · Godot Engine · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/godot-engine.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=godotengine%2Flist-releases#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

To check latest stable, RC, beta, or historical Godot Engine release versions.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=godotengine%2Flist-releases#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=godotengine%2Flist-releases#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "godotengine/list-releases"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('godotengine/list-releases', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("godotengine/list-releases", {});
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
	result, err := c.Run(ctx, "godotengine/list-releases", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/godotengine/list-releases` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `flavor` | string |  | Optional release flavor filter ('stable', 'rc', 'beta', 'dev').  |
| `series` | string |  | Optional version prefix filter (e.g. '4.8', '4.4', '3.6').  |

## Details

This API returns official Godot Engine releases with their version numbers, publication dates, and links to downloads, announcements, and changelogs. Requests can optionally filter results by release flavor, version series prefix, and result count limits. If no parameters are provided, the API returns the most recent releases across all channels.

### Use cases

- Detecting the latest stable Godot release to trigger updates in an engine manager or launcher.
- Retrieving announcement article URLs and interactive changelogs for automated release notes feeds.
- Listing historical minor releases within a specific version branch such as 3.6 or 4.4.
- Tracking development snapshots and release candidates for automated compatibility testing.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/godotengine/list-releases" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `flavor` | string | No | Optional release flavor filter ('stable', 'rc', 'beta', 'dev'). |
| `limit` | number | No | Limit. |
| `series` | string | No | Optional version prefix filter (e.g. '4.8', '4.4', '3.6'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "items": [
    {
      "changelog_url": "https://godotengine.github.io/godot-interactive-changelog/#4.9-dev1",
      "download_url": "https://godotengine.org/download/archive/4.9-dev1",
      "news_url": "https://godotengine.org/article/dev-snapshot-godot-4-9-dev-1/",
      "release_date": "23 December 2026",
      "version": "4.9-dev1"
    }
  ],
  "total_matched": 374
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of release records returned in the current response. |
| `total_matched` | Total number of releases matching the applied filters across the full archive. |
| `items[]` | List of release entries matching the query criteria. |
| `items[].version` | Release version string including the build flavor tag (e.g., '4.8-stable' or '4.9-dev1'). |
| `items[].release_date` | Publication date of the release formatted as day, month name, and year. |
| `items[].download_url` | URL pointing to the official Godot archive page hosting binaries for this release. |
| `items[].news_url` | URL of the official Godot blog post announcing the release. |
| `items[].changelog_url` | URL linking to the interactive changelog anchor for this specific version. |

### Notes

- The `flavor` filter accepts 'stable', 'rc', 'beta', or 'dev' to isolate specific build categories.
- The `series` filter accepts major and minor version prefixes such as '4.8' or '3.6'.
- To read full announcement articles and ecosystem updates beyond release posts, use [godotengine/list-news](list-news.md).
- Data comes from Godot Engine and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/godotengine/list-releases.json`](../../../catalog/models/godotengine/list-releases.json) · Store page: https://www.sandbase.ai/model/godotengine/list-releases
