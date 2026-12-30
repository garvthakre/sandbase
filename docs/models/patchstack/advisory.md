# Patchstack WordPress vulnerability database Advisory API: pricing, parameters and code examples

`patchstack/advisory` · data API · Patchstack WordPress vulnerability database · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/patchstack-wordpress-vulnerability-database.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=patchstack%2Fadvisory#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a Patchstack advisory URL or slug and need its full details.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=patchstack%2Fadvisory#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=patchstack%2Fadvisory#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "patchstack/advisory", "advisory_slug": "wordpress-automatic-plugin-3-92-0-unauthenticated-arbitrary-sql-execution-vulnerability", "product_slug": "wp-automatic"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('patchstack/advisory', {'advisory_slug': 'wordpress-automatic-plugin-3-92-0-unauthenticated-arbitrary-sql-execution-vulnerability', 'product_slug': 'wp-automatic'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("patchstack/advisory", {
  "advisory_slug": "wordpress-automatic-plugin-3-92-0-unauthenticated-arbitrary-sql-execution-vulnerability",
  "product_slug": "wp-automatic"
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
	result, err := c.Run(ctx, "patchstack/advisory", sandbase.Params{
		"advisory_slug": "wordpress-automatic-plugin-3-92-0-unauthenticated-arbitrary-sql-execution-vulnerability",
		"product_slug": "wp-automatic",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/patchstack/advisory` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Pasted patchstack.com database URL. An advisory page (/database/wordpress/plugin/<slug>/vulnerability/<advisory>); a product page answers invalid_input pointing to product_vulnerabilities.  |
| `kind` | string |  | plugin (default), theme, or core for WordPress itself.  |
| `product_slug` | string |  | Lowercase slug as on WordPress.org, e.g. contact-form-7, elementor, astra.  |
| `advisory_slug` | string |  | advisory_slug from search, latest, product or CVE results.  |

## Details

This API retrieves full vulnerability advisory details from the Patchstack database for WordPress core, plugins, and themes. It requires either a direct Patchstack advisory URL or a combination of a product slug and advisory slug. Returned data includes CVE identifiers, CVSS metrics, affected versions, fix versions, exploitation status, and required privileges.

### Use cases

- Look up specific vulnerability details using slugs obtained from [patchstack/search-advisories](search-advisories.md).
- Check whether an identified WordPress plugin vulnerability is actively exploited in the wild.
- Determine the minimum version required to patch a known security issue in a WordPress component.
- Parse full advisory metrics and CVSS vectors directly from a pasted Patchstack web URL.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/patchstack/advisory" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"advisory_slug": "wordpress-automatic-plugin-3-92-0-unauthenticated-arbitrary-sql-execution-vulnerability", "product_slug": "wp-automatic"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `advisory_slug` | string | No | advisory_slug from search, latest, product or CVE results. |
| `kind` | string | No | plugin (default), theme, or core for WordPress itself. |
| `product_slug` | string | No | Lowercase slug as on WordPress.org, e.g. contact-form-7, elementor, astra. |
| `url` | string | No | Pasted patchstack.com database URL. An advisory page (/database/wordpress/plugin/<slug>/vulnerability/<advisory>); a product page answers invalid_input pointing to product_vulnerabilities. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "advisory_slug": "wordpress-automatic-plugin-3-92-0-unauthenticated-arbitrary-sql-execution-vulnerability",
  "affected_versions": "<= 3.92.0",
  "credit": {
    "name": "Rafie Muhammad (Patchstack)",
    "url": "https://patchstack.com/"
  },
  "cve_id": "CVE-2024-27956",
  "cve_ids": [
    "CVE-2024-27956"
  ],
  "cvss_score": 9.9,
  "cvss_vector": "CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:H/A:L",
  "description": "Unauthenticated Arbitrary SQL Execution vulnerability discovered by Rafie Muhammad (Patchstack) in WordPress Plugin Automatic (versions <= 3.92.0)",
  "disclosed_at": "2024-03-13T16:38:13Z",
  "fixed_in": "3.92.1",
  "ghsa_id": null,
  "is_exploited": true,
  "observed_at_ms": 1798477927503,
  "owasp": "A3: Injection",
  "patch_priority": 3,
  "patchstack_id": "aeab56860169",
  "patchstack_sourced": true,
  "product": {
    "has_vdp": false,
    "kind": "plugin",
    "name": "Automatic",
    "product_url": null,
    "slug": "wp-automatic",
    "vendor": null
  },
  "published_at": "2024-03-13T16:38:44Z",
  "references": [],
  "reported_at": "2024-02-25T12:25:38Z",
  "required_privilege": "Unauthenticated",
  "severity": "critical",
  "title": "WordPress Automatic plugin <= 3.92.0 - Unauthenticated Arbitrary SQL Execution vulnerability",
  "url": "https://patchstack.com/database/wordpress/plugin/wp-automatic/vulnerability/wordpress-automatic-plugin-3-92-0-unauthenticated-arbitrary-sql-execution-vulnera...",
  "virtual_patch": true,
  "vulnerability_type": "SQL Injection"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `advisory_slug` | The unique URL-safe identifier for the specific vulnerability advisory. |
| `affected_versions` | String indicating the range of component releases impacted by this vulnerability, such as '<= 3.92.0'. |
| `fixed_in` | The version string of the release that resolves the vulnerability, or null if unpatched. |
| `cve_id` | The primary Common Vulnerabilities and Exposures identifier assigned to the issue, formatted as 'CVE-YYYY-NNNNN'. |
| `cvss_score` | The CVSS vulnerability severity score on a scale from 0.0 to 10.0. |
| `cvss_vector` | The complete CVSS v3.1 vector string specifying attack metrics and impacts. |
| `is_exploited` | Boolean flag indicating whether active exploitation in the wild has been observed. |
| `required_privilege` | The minimum user authorization level needed to execute the vulnerability, such as 'Unauthenticated'. |
| `virtual_patch` | Boolean flag showing whether a virtual patch rule is available for the vulnerability. |
| `product.slug` | The lowercase WordPress.org slug representing the plugin, theme, or core asset. |

### Notes

- You can identify the advisory by providing either the 'url' parameter or both 'product_slug' and 'advisory_slug'.
- Passing a Patchstack product index URL instead of an advisory page URL returns an 'invalid_input' error pointing to [patchstack/product-vulnerabilities](product-vulnerabilities.md).
- The 'kind' parameter defaults to 'plugin' if not specified, with valid options being 'plugin', 'theme', or 'core'.
- Data comes from Patchstack WordPress vulnerability database and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/patchstack/advisory.json`](../../../catalog/models/patchstack/advisory.json) · Store page: https://www.sandbase.ai/model/patchstack/advisory
