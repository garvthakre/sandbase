# Patchstack WordPress vulnerability database Latest Advisories API: pricing, parameters and code examples

`patchstack/latest-advisories` · data API · Patchstack WordPress vulnerability database · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/patchstack-wordpress-vulnerability-database.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=patchstack%2Flatest-advisories#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get the latest WordPress vulnerability advisories for plugins, themes, and core. Filter by actively exploited status and paginate across page numbers.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=patchstack%2Flatest-advisories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=patchstack%2Flatest-advisories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "patchstack/latest-advisories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('patchstack/latest-advisories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("patchstack/latest-advisories", {});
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
	result, err := c.Run(ctx, "patchstack/latest-advisories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/patchstack/latest-advisories` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page, 1 to 25.  |
| `exploited_only` | boolean |  | Only advisories flagged as exploited in the wild.  |

## Details

This API returns the latest WordPress vulnerability advisories disclosed by Patchstack for plugins, themes, and WordPress core, ordered from newest to oldest. It accepts optional parameters to filter for actively exploited vulnerabilities and to paginate through recent results.

### Use cases

- Monitor newly disclosed WordPress plugin and theme vulnerabilities on a daily or weekly basis.
- Identify active zero-day threats by filtering the disclosure feed for vulnerabilities exploited in the wild.
- Track required security updates and patched release versions across installed WordPress extensions.
- Ingest WordPress ecosystem security advisories before official CVE IDs are assigned by NVD.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/patchstack/latest-advisories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `exploited_only` | boolean | No | Only advisories flagged as exploited in the wild. |
| `page` | number | No | Page, 1 to 25. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "exploited_only": false,
  "next_page": 2,
  "observed_at_ms": 1798475192594,
  "page": 1,
  "results": [
    {
      "advisory_slug": "wordpress-yith-woocommerce-gift-cards-plugin-4-40-0-broken-access-control-vulnerability-2",
      "affected_versions": "< 4.40.0",
      "cve_id": null,
      "cvss_score": 4.3,
      "disclosed_at": "2026-12-28T16:16:18Z",
      "fixed_in": "4.40.0",
      "is_exploited": false,
      "kind": "plugin",
      "patch_priority": 1,
      "product_name": "YITH WooCommerce Gift Cards",
      "product_slug": "yith-woocommerce-gift-cards",
      "reported_at": "2026-11-26T12:00:09Z",
      "severity": "medium",
      "title": "Broken Access Control vulnerability",
      "url": "https://patchstack.com/database/wordpress/plugin/yith-woocommerce-gift-cards/vulnerability/wordpress-yith-woocommerce-gift-cards-plugin-4-40-0-broken-access-...",
      "virtual_patch": false,
      "vulnerability_type": "Broken Access Control"
    }
  ],
  "source_url": "https://vdp.patchstack.com/api/database/home?platform=wordpress",
  "total": 500,
  "total_capped": true,
  "total_pages": 25
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].advisory_slug` | The unique identifier slug for the specific security advisory. |
| `results[].product_slug` | The official plugin or theme slug as registered in the WordPress ecosystem. |
| `results[].kind` | The component type affected by the advisory, such as plugin, theme, or core. |
| `results[].cve_id` | The standard CVE identifier, or null if a CVE has not yet been allocated. |
| `results[].cvss_score` | The CVSS vulnerability severity score, ranging from 0.0 to 10.0. |
| `results[].affected_versions` | Version constraint string indicating which software versions contain the vulnerability. |
| `results[].fixed_in` | The version number that resolves the security vulnerability. |
| `results[].is_exploited` | Boolean flag indicating whether active exploitation has been observed in the wild. |
| `results[].disclosed_at` | The UTC timestamp in ISO 8601 format when the advisory was publicly published. |
| `results[].virtual_patch` | Boolean flag indicating whether a virtual patch is available for the vulnerability. |

### Notes

- Results return 20 advisories per page, with pagination limited to a maximum of 25 pages (500 total entries).
- Set `exploited_only` to true to restrict results solely to advisories flagged as actively exploited.
- For historical records or specific components, use [patchstack/product-vulnerabilities](product-vulnerabilities.md) or find specific entries using [patchstack/search-advisories](search-advisories.md).
- Data comes from Patchstack WordPress vulnerability database and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/patchstack/latest-advisories.json`](../../../catalog/models/patchstack/latest-advisories.json) · Store page: https://www.sandbase.ai/model/patchstack/latest-advisories
