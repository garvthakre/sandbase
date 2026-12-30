# Patchstack WordPress vulnerability database Product Vulnerabilities API: pricing, parameters and code examples

`patchstack/product-vulnerabilities` · data API · Patchstack WordPress vulnerability database · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/patchstack-wordpress-vulnerability-database.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=patchstack%2Fproduct-vulnerabilities#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You know a WordPress plugin or theme slug, or have a patchstack.com product or advisory URL, and need its vulnerability history or whether a version is affected.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=patchstack%2Fproduct-vulnerabilities#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=patchstack%2Fproduct-vulnerabilities#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "patchstack/product-vulnerabilities", "slug": "contact-form-7"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('patchstack/product-vulnerabilities', {'slug': 'contact-form-7'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("patchstack/product-vulnerabilities", {
  "slug": "contact-form-7"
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
	result, err := c.Run(ctx, "patchstack/product-vulnerabilities", sandbase.Params{
		"slug": "contact-form-7",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/patchstack/product-vulnerabilities` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Pasted patchstack.com database URL. A product page, or one of its advisory pages (then advisory carries that advisory in full).  |
| `kind` | string |  | plugin (default), theme, or core for WordPress itself.  |
| `slug` | string |  | Lowercase slug as on WordPress.org, e.g. contact-form-7, elementor, astra.  |
| `limit` | number |  | Most advisories to return, newest first (WordPress core has over 300).  |

## Details

This API retrieves Patchstack vulnerability advisories and product metadata for a specific WordPress plugin, theme, or WordPress core. It accepts a WordPress.org slug or a direct patchstack.com product or advisory URL and returns advisories sorted newest first. When queried with an advisory URL, it also returns the full details of that targeted advisory.

### Use cases

- Check if an installed WordPress plugin version is affected by known security vulnerabilities.
- Monitor active exploit status and virtual patch availability across themes or plugins.
- Retrieve historical CVE records and CVSS ratings for a specific WordPress extension.
- Extract plugin metadata including active install count, latest release version, and patched status.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/patchstack/product-vulnerabilities" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "contact-form-7"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `kind` | string | No | plugin (default), theme, or core for WordPress itself. |
| `limit` | number | No | Most advisories to return, newest first (WordPress core has over 300). |
| `slug` | string | No | Lowercase slug as on WordPress.org, e.g. contact-form-7, elementor, astra. |
| `url` | string | No | Pasted patchstack.com database URL. A product page, or one of its advisory pages (then advisory carries that advisory in full). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "advisories": [
    {
      "advisory_slug": "wordpress-contact-form-7-plugin-6-2-5-unauthenticated-non-public-post-title-url-and-author-email-disclosure-vulnerability",
      "affected_versions": "< 6.2.5",
      "cve_id": "CVE-2026-120406",
      "cvss_score": 3.7,
      "disclosed_at": "2026-11-18T06:00:07Z",
      "fixed_in": "6.2.5",
      "is_exploited": false,
      "kind": "plugin",
      "patch_priority": 1,
      "product_name": "Contact Form 7",
      "product_slug": "contact-form-7",
      "reported_at": null,
      "severity": "low",
      "title": "Unauthenticated Non-Public Post Title, URL and Author Email Disclosure vulnerability",
      "url": "https://patchstack.com/database/wordpress/plugin/contact-form-7/vulnerability/wordpress-contact-form-7-plugin-6-2-5-unauthenticated-non-public-post-title-url...",
      "virtual_patch": false,
      "vulnerability_type": "Sensitive Data Exposure"
    }
  ],
  "advisory": null,
  "count": 10,
  "observed_at_ms": 1798477926471,
  "product": {
    "active_installs": 10000000,
    "has_vdp": false,
    "kind": "plugin",
    "last_updated": "2026-12-27T07:39:00Z",
    "latest_version": "6.2.7",
    "name": "Contact Form 7",
    "patched_count": 10,
    "patchstack_url": "https://patchstack.com/database/wordpress/plugin/contact-form-7/vulnerabilities",
    "product_url": null,
    "slug": "contact-form-7",
    "unpatched_count": 0,
    "vendor": null,
    "virtual_patch_count": 5
  },
  "truncated": false
}
```

### Response fields

| Field | Meaning |
|---|---|
| `advisories[].title` | The title describing the specific vulnerability advisory. |
| `advisories[].cve_id` | The assigned standard CVE identifier, such as CVE-2026-120406. |
| `advisories[].cvss_score` | The numeric CVSS risk score evaluated on a standard 0.0 to 10.0 scale. |
| `advisories[].affected_versions` | The version range of the software vulnerable to the flaw, such as '< 6.2.5'. |
| `advisories[].fixed_in` | The version release string containing the fix, or null if unpatched. |
| `advisories[].is_exploited` | Boolean flag indicating whether the vulnerability is actively exploited in the wild. |
| `advisories[].virtual_patch` | Boolean flag showing whether a Patchstack virtual patch rule exists for the issue. |
| `product.active_installs` | The estimated number of active WordPress installations running the product. |
| `product.latest_version` | The most recent release version available for the product. |
| `product.unpatched_count` | The total number of currently unpatched vulnerabilities recorded for the product. |

### Notes

- Identify targets either by setting 'slug' with 'kind' (set to 'plugin', 'theme', or 'core') or by passing a direct 'url'.
- Use the 'limit' parameter to restrict the number of returned advisories up to the total count.
- Passing an advisory-specific URL populates the top-level 'advisory' field; for broader searches by text or CVE, see [patchstack/search-advisories](search-advisories.md) or [patchstack/cve-advisories](cve-advisories.md).
- Data comes from Patchstack WordPress vulnerability database and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/patchstack/product-vulnerabilities.json`](../../../catalog/models/patchstack/product-vulnerabilities.json) · Store page: https://www.sandbase.ai/model/patchstack/product-vulnerabilities
