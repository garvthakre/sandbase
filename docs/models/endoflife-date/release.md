# endoflife.date Release API: pricing, parameters and code examples

`endoflife-date/release` · data API · endoflife.date · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/endoflife-date.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=endoflife-date%2Frelease#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Answer a single-version question such as "is Python 3.9 still supported?" or "when does Ubuntu 22.04 reach end of life?".

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=endoflife-date%2Frelease#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=endoflife-date%2Frelease#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "endoflife-date/release", "release": "3.9"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('endoflife-date/release', {'release': '3.9'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("endoflife-date/release", {
  "release": "3.9"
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
	result, err := c.Run(ctx, "endoflife-date/release", sandbase.Params{
		"release": "3.9",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/endoflife-date/release` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | An endoflife.date product page such as `https://endoflife.date/python`; exclusive with `product`.  |
| `product` | string |  | Product name or alias, e.g. `python`. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]*$.  |
| `release` | string | yes | Release cycle name exactly as endoflife.date lists it (`3.9`, `22.04`, `6+`), or `latest`. Pattern: ^[A-Za-z0-9][A-Za-z0-9._+-]*$.  |

## Details

This API returns lifecycle and support status for a single release cycle of a product, or its newest cycle if requested with `latest`. It requires a release cycle name alongside either a product name or a direct endoflife.date product URL.

### Use cases

- Check if an installed runtime or library version has passed its end-of-life date.
- Determine when active support ends for an operating system release to plan migration schedules.
- Verify whether a target release is designated as Long Term Support (LTS).
- Look up the latest patch version and download link for a currently deployed version branch.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/endoflife-date/release" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product": "python", "release": "3.9"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `product` | string | No | Product name or alias, e.g. `python`. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]*$. |
| `release` | string | Yes | Release cycle name exactly as endoflife.date lists it (`3.9`, `22.04`, `6+`), or `latest`. Pattern: ^[A-Za-z0-9][A-Za-z0-9._+-]*$. |
| `url` | string | No | An endoflife.date product page such as `https://endoflife.date/python`; exclusive with `product`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "product": "python",
  "release": {
    "codename": null,
    "custom": {
      "pep": "PEP-0596"
    },
    "discontinued_from": null,
    "eoas_from": "2022-05-17",
    "eoes_from": null,
    "eol_from": "2025-10-31",
    "is_discontinued": null,
    "is_eoas": true,
    "is_eoes": null,
    "is_eol": true,
    "is_lts": false,
    "is_maintained": false,
    "label": "3.9",
    "latest": {
      "date": "2025-10-31",
      "link": "https://www.python.org/downloads/release/python-3925/",
      "version": "3.9.25"
    },
    "lts_from": null,
    "name": "3.9",
    "release_date": "2020-10-05"
  },
  "requested": "3.9",
  "url": "https://endoflife.date/python"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `product` | The normalized identifier of the queried product. |
| `release.name` | The release cycle identifier as tracked by endoflife.date. |
| `release.release_date` | The initial launch date of the release cycle in YYYY-MM-DD format. |
| `release.eol_from` | The end-of-life date in YYYY-MM-DD format, or null if not applicable or unknown. |
| `release.is_eol` | Boolean indicating whether the release cycle has reached end of life. |
| `release.is_lts` | Boolean indicating whether the release cycle is designated as Long Term Support. |
| `release.is_maintained` | Boolean indicating whether the release cycle currently receives security or bug fixes. |
| `release.latest.version` | The latest published version string within this release cycle. |
| `release.latest.date` | The release date of the latest patch release in YYYY-MM-DD format. |

### Notes

- You must provide either `product` or `url`, as they are mutually exclusive.
- Set the `release` parameter to `latest` to fetch the most recent cycle without specifying a version number.
- Dates are formatted as ISO 8601 strings (`YYYY-MM-DD`), and unsupported or unknown milestone dates return `null`.
- To view all release cycles for a product at once, use [endoflife-date/product](product.md).
- Data comes from endoflife.date and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/endoflife-date/release.json`](../../../catalog/models/endoflife-date/release.json) · Store page: https://www.sandbase.ai/model/endoflife-date/release
