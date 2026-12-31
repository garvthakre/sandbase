# MDN Web Docs Browser Compatibility Data API: pricing, parameters and code examples

`developer-mozilla/get-browser-compat` · data API · MDN Web Docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mdn-web-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=developer-mozilla%2Fget-browser-compat#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get browser support matrices, implementation flags, and standardization status for web features by providing an MDN browser compatibility data key.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=developer-mozilla%2Fget-browser-compat#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=developer-mozilla%2Fget-browser-compat#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "developer-mozilla/get-browser-compat", "bcd_key": "api.WebSocketStream"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('developer-mozilla/get-browser-compat', {'bcd_key': 'api.WebSocketStream'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("developer-mozilla/get-browser-compat", {
  "bcd_key": "api.WebSocketStream"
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
	result, err := c.Run(ctx, "developer-mozilla/get-browser-compat", sandbase.Params{
		"bcd_key": "api.WebSocketStream",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/developer-mozilla/get-browser-compat` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `bcd_key` | string | yes | Dotted BCD key. Namespace roots (`api`, `css.properties`, `javascript.builtins`) are rejected because they return whole trees of many megabytes; give a feature such as `api.WebSocket` or `css.properties.display`.…  |

## Details

This API retrieves browser compatibility data for a specific MDN Browser Compatibility Data (BCD) key. It accepts a dotted feature key and returns support matrices across various browser engines, including version history, implementation flags, and standardization status. The response also includes metadata on the current releases of all evaluated browsers.

### Use cases

- Verify browser version support for a web API discovered via get-document.
- Check whether a CSS property or JavaScript method requires experimental runtime flags.
- Identify if a specific web platform feature is deprecated or on the standard track.
- Determine minimum supported browser versions across desktop, mobile, and server runtimes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/developer-mozilla/get-browser-compat" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"bcd_key": "api.WebSocketStream"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `bcd_key` | string | Yes | Dotted BCD key. Namespace roots (`api`, `css.properties`, `javascript.builtins`) are rejected because they return whole trees of many megabytes; give a feature such as `api.WebSocket` or `css.properties.display`. Pattern: ^[A-Za-z0-9_@$-]+(\.[A-Za-z0-9_@$-]+)+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "bcd_timestamp": "2026-12-28T00:01:30.445Z",
  "bcd_version": "8.1.14",
  "browsers": [
    {
      "current_release_date": "2026-12-08",
      "current_version": "159",
      "id": "chrome",
      "name": "Chrome",
      "type": "desktop"
    }
  ],
  "feature_count": 6,
  "features": [
    {
      "description": null,
      "key": "api.WebSocketStream",
      "mdn_url": "/en-US/docs/Web/API/WebSocketStream",
      "spec_urls": [],
      "status": {
        "deprecated": false,
        "experimental": true,
        "standard_track": false
      },
      "support": [
        {
          "alternative_name": null,
          "browser": "chrome",
          "flags": [],
          "impl_url": null,
          "notes": [],
          "partial_implementation": false,
          "prefix": null,
          "release_date": "2024-04-16",
          "version_added": "124",
          "version_last": null,
          "version_removed": null
        }
      ],
      "tags": [],
      "url": "https://developer.mozilla.org/en-US/docs/Web/API/WebSocketStream"
    }
  ],
  "observed_at_ms": 1798442789837,
  "query": "api.WebSocketStream",
  "source_url": "https://bcd.developer.mozilla.org/bcd/api/v0/current/api.WebSocketStream.json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `bcd_version` | Semantic version string of the MDN Browser Compatibility Data dataset used for the response. |
| `browsers[].id` | Unique string identifier for the target browser runtime, such as 'chrome' or 'deno'. |
| `browsers[].current_version` | Latest stable release version string recorded for the specified browser. |
| `features[].key` | Full dotted BCD identifier for the specific feature or sub-feature. |
| `features[].status.experimental` | Boolean flag indicating whether the feature is considered experimental and subject to change. |
| `features[].support[].browser` | Identifier matching a browser entry to associate implementation status. |
| `features[].support[].version_added` | Browser version string in which the feature was first introduced, or null if unsupported. |
| `features[].support[].flags[].name` | Name of the configuration or runtime command-line flag needed to enable the feature. |
| `source_url` | Full URL to the raw upstream JSON dataset representing the queried feature key. |

### Notes

- The bcd_key parameter requires a dotted path to a specific feature and rejects top-level namespace roots like `api` or `css.properties`.
- Resolve compatibility keys extracted from documentation endpoints like [developer-mozilla/get-document](get-document.md) to check browser matrices.
- Arrays such as flags, notes, and spec_urls return empty lists when there are no special implementation requirements or specifications attached to the feature.
- Data comes from MDN Web Docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/developer-mozilla/get-browser-compat.json`](../../../catalog/models/developer-mozilla/get-browser-compat.json) · Store page: https://www.sandbase.ai/model/developer-mozilla/get-browser-compat
