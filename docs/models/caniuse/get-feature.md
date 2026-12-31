# Can I use Feature Compatibility API: pricing, parameters and code examples

`caniuse/get-feature` · data API · Can I use · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/can-i-use.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=caniuse%2Fget-feature#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Check browser compatibility, Baseline status, and adoption share for a specific feature_id or caniuse.com URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=caniuse%2Fget-feature#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=caniuse%2Fget-feature#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "caniuse/get-feature", "feature_id": "css-grid"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('caniuse/get-feature', {'feature_id': 'css-grid'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("caniuse/get-feature", {
  "feature_id": "css-grid"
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
	result, err := c.Run(ctx, "caniuse/get-feature", sandbase.Params{
		"feature_id": "css-grid",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/caniuse/get-feature` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Pasted caniuse.com feature URL (e.g. https://caniuse.com/css-grid).  |
| `feature_id` | string |  | Can I use feature ID (e.g. css-grid, flexbox, webgpu).  |
| `include_all_versions` | boolean |  | Include the full per-version support matrix for every browser. Defaults to false.  |

## Details

The Can I use Get Feature API returns browser compatibility details, web platform Baseline status, specification links, and global usage metrics for a specific web feature. It accepts either a feature identifier slug or a full caniuse.com URL, with an optional flag to include granular per-version browser support arrays.

### Use cases

- Verify whether a web platform feature meets Baseline requirements before adopting it in production.
- Calculate the percentage of global web traffic that natively supports a specific CSS or JavaScript capability.
- Determine the first version of major mobile and desktop browsers that supported a given API.
- Retrieve known implementation bugs, flags, and specification links for automated developer tooling.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/caniuse/get-feature" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"feature_id": "css-grid"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `feature_id` | string | No | Can I use feature ID (e.g. css-grid, flexbox, webgpu). |
| `include_all_versions` | boolean | No | Include the full per-version support matrix for every browser. Defaults to false. |
| `url` | string | No | Pasted caniuse.com feature URL (e.g. https://caniuse.com/css-grid). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "baseline_high_date": "2020-04-17",
  "baseline_low_date": "2017-10-17",
  "baseline_status": "high",
  "browsers": [
    {
      "browser": "and_chr",
      "first_supported_version": "159",
      "full_support_versions_count": 1,
      "latest_support": "y",
      "latest_version": "159",
      "partial_support_versions_count": 0,
      "total_versions_count": 1,
      "versions": null
    }
  ],
  "bug_count": 3,
  "categories": [
    "CSS"
  ],
  "date_published": "2011-04-12",
  "description": "Method of using a grid concept to lay out content, providing a mechanism for authors to divide available space for layout into columns and rows using a set o...",
  "id": "css-grid",
  "keywords": [
    "grids"
  ],
  "link_count": 6,
  "max_usage_percent": 99.9042,
  "notes": "See also support for [subgrids](#feat=css-subgrid)",
  "notes_by_num": [
    {
      "num": "1",
      "text": "Enabled in Chrome through the \"experimental Web Platform features\" flag in chrome://flags"
    }
  ],
  "spec_url": "https://www.w3.org/TR/css-grid-1/",
  "status": "cr",
  "title": "CSS Grid Layout (level 1)",
  "url": "https://caniuse.com/css-grid",
  "usage_percent": 97.445
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique feature identifier slug (e.g., 'css-grid'). |
| `baseline_status` | The Web Platform Baseline maturity tier, such as 'high' or 'low'. |
| `baseline_high_date` | The date when the feature reached high Baseline status, formatted as YYYY-MM-DD. |
| `usage_percent` | The percentage of global browser traffic that currently supports the feature. |
| `browsers[].browser` | The short code representing the browser engine or platform (e.g., 'and_chr' for Chrome on Android). |
| `browsers[].first_supported_version` | The earliest version string of the browser that introduced support for the feature. |
| `browsers[].latest_support` | The support status flag for the browser's most recent release (e.g., 'y' for supported). |
| `notes_by_num[].text` | Explanatory text describing browser-specific quirks, flags, or partial implementation details corresponding to a note reference number. |
| `spec_url` | The direct URL to the official W3C or WHATWG specification for the feature. |

### Notes

- You can locate feature identifiers using [caniuse/search-features](search-features.md) before calling this endpoint.
- You can supply either `feature_id` or `url`; both resolve to the same underlying feature record.
- Setting `include_all_versions` to `true` populates the `browsers[].versions` field, which otherwise defaults to `null`.
- To analyze geographic adoption instead of global percentages, use [caniuse/get-region-usage](get-region-usage.md).
- Data comes from Can I use and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/caniuse/get-feature.json`](../../../catalog/models/caniuse/get-feature.json) · Store page: https://www.sandbase.ai/model/caniuse/get-feature
