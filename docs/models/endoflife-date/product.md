# endoflife.date Product API: pricing, parameters and code examples

`endoflife-date/product` · data API · endoflife.date · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/endoflife-date.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=endoflife-date%2Fproduct#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Answer lifecycle questions across a product's versions: which versions are still supported, when a version reaches end of life, the current LTS, the latest patch release.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=endoflife-date%2Fproduct#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=endoflife-date%2Fproduct#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "endoflife-date/product", "product": "python"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('endoflife-date/product', {'product': 'python'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("endoflife-date/product", {
  "product": "python"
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
	result, err := c.Run(ctx, "endoflife-date/product", sandbase.Params{
		"product": "python",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/endoflife-date/product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | An endoflife.date product page such as `https://endoflife.date/python`; exclusive with `product`.  |
| `product` | string |  | Product name or alias as on endoflife.date, e.g. `python`, `nodejs`, `ubuntu`. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]*$.  |

## Details

This API returns lifecycle and support details for a specific software or hardware product across all its release cycles. It requires either a product name or alias in the `product` parameter, or a full page URL in the `url` parameter.

### Use cases

- Identify which release versions of a product are currently supported or have reached end of life.
- Look up the latest patch version and release notes link for a specific version branch.
- Verify whether a specific release branch is designated as Long-Term Support (LTS).
- Map installed software packages to external package URL (purl) identifiers for dependency tracking.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/endoflife-date/product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product": "python"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `product` | string | No | Product name or alias as on endoflife.date, e.g. `python`, `nodejs`, `ubuntu`. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]*$. |
| `url` | string | No | An endoflife.date product page such as `https://endoflife.date/python`; exclusive with `product`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "aliases": [],
  "category": "lang",
  "icon_url": "https://cdn.jsdelivr.net/npm/simple-icons/icons/python.svg",
  "identifiers": [
    {
      "id": "pkg:generic/python",
      "type": "purl"
    }
  ],
  "label": "Python",
  "labels": {
    "discontinued": null,
    "eoas": "Active Support",
    "eoes": null,
    "eol": "Security Support"
  },
  "last_modified": "2026-12-09T00:07:15+00:00",
  "name": "python",
  "release_policy_url": "https://devguide.python.org/versions/",
  "releases": [
    {
      "codename": null,
      "custom": {
        "pep": "PEP-0790"
      },
      "discontinued_from": null,
      "eoas_from": "2028-10-09",
      "eoes_from": null,
      "eol_from": "2031-10-31",
      "is_discontinued": null,
      "is_eoas": false,
      "is_eoes": null,
      "is_eol": false,
      "is_lts": false,
      "is_maintained": true,
      "label": "3.15",
      "latest": {
        "date": "2026-12-08",
        "link": "https://www.python.org/downloads/release/python-3153/",
        "version": "3.15.3"
      },
      "lts_from": null,
      "name": "3.15",
      "release_date": "2026-10-09"
    }
  ],
  "tags": [
    "lang"
  ],
  "url": "https://endoflife.date/python",
  "version_command": "python --version\n\n# or alternatively\npython3 --version"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | Canonical product identifier slug used across the service. |
| `identifiers[].id` | Standardized package or component identifier string, such as a package URL (purl). |
| `last_modified` | ISO 8601 timestamp with timezone offset showing when the product record was last modified. |
| `releases[].name` | Version identifier or release branch name, such as 3.15. |
| `releases[].release_date` | Initial release date of the version cycle formatted as YYYY-MM-DD. |
| `releases[].eol_from` | Date when security support or end of life begins formatted as YYYY-MM-DD, or null if unset. |
| `releases[].is_eol` | Boolean flag indicating whether the release cycle has passed its end-of-life date. |
| `releases[].is_maintained` | Boolean flag indicating whether the release cycle currently receives bug or security fixes. |
| `releases[].latest.version` | Version string of the latest available patch release within the cycle. |

### Notes

- The `product` and `url` parameters are mutually exclusive; supply only one per request.
- Product aliases automatically resolve to the canonical product record.
- To list available product slugs, use [endoflife-date/products](products.md), or retrieve a specific version cycle directly using [endoflife-date/release](release.md).
- Data comes from endoflife.date and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/endoflife-date/product.json`](../../../catalog/models/endoflife-date/product.json) · Store page: https://www.sandbase.ai/model/endoflife-date/product
