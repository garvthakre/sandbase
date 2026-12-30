# Can I use Get Feature Resources API: pricing, parameters and code examples

`caniuse/get-feature-resources` · data API · Can I use · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/can-i-use.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=caniuse%2Fget-feature-resources#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Inspect specifications, polyfills, articles, and known browser issues for a Can I use feature ID.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=caniuse%2Fget-feature-resources#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=caniuse%2Fget-feature-resources#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "caniuse/get-feature-resources", "feature_id": "css-grid"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('caniuse/get-feature-resources', {'feature_id': 'css-grid'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("caniuse/get-feature-resources", {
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
	result, err := c.Run(ctx, "caniuse/get-feature-resources", sandbase.Params{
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

Same call via the path form: `POST /v1/api/caniuse/get-feature-resources` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Pasted caniuse.com feature URL.  |
| `feature_id` | string |  | Can I use feature ID (e.g. css-grid).  |

## Details

This API returns curated external documentation, polyfills, and known browser implementation bugs for a Can I use feature. It requires either a feature identifier (such as `css-grid`) or a full Can I use feature URL.

### Use cases

- Locating official W3C or WHATWG specifications for a given web platform feature.
- Finding existing polyfills to provide fallbacks for unsupported browsers.
- Checking reported browser bugs and layout quirks before deploying a modern CSS or JavaScript feature.
- Gathering community reference links and documentation to display in developer tooling.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/caniuse/get-feature-resources" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"feature_id": "css-grid"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `feature_id` | string | No | Can I use feature ID (e.g. css-grid). |
| `url` | string | No | Pasted caniuse.com feature URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "bugs": [
    {
      "description": "Edge 18 and below has various problems supporting `calc()` within grid properties ([18676405](https://developer.microsoft.com/en-us/microsoft-edge/platform/i..."
    }
  ],
  "feature_id": "css-grid",
  "links": [
    {
      "host": "w3.org",
      "tags": [
        "ref"
      ],
      "title": "Specification",
      "url": "https://www.w3.org/TR/css-grid-1/"
    }
  ],
  "url": "https://caniuse.com/css-grid"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `feature_id` | The unique identifier slug for the Can I use feature. |
| `url` | The canonical URL of the feature page on caniuse.com. |
| `bugs[]` | List of known browser issues, quirks, and tracking repositories associated with the feature. |
| `bugs[].description` | Text summary of the browser bug, often containing Markdown-formatted links to vendor issue trackers. |
| `links[]` | List of curated external reference links, documentation, and polyfills. |
| `links[].title` | The title or display name of the external resource. |
| `links[].url` | The full destination URL for the external resource. |
| `links[].host` | The domain name hosting the external resource. |
| `links[].tags[]` | Classification labels assigned to the link, such as 'ref' for specifications or 'polyfill' for fallbacks. |

### Notes

- Requests accept either `feature_id` or `url` to identify the feature.
- If you need browser support matrix tables rather than third-party resources, call [caniuse/get-feature](get-feature.md).
- To look up the correct identifier slug for a feature, use [caniuse/search-features](search-features.md).
- Data comes from Can I use and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/caniuse/get-feature-resources.json`](../../../catalog/models/caniuse/get-feature-resources.json) · Store page: https://www.sandbase.ai/model/caniuse/get-feature-resources
