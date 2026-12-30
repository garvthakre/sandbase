# WordPress.org Plugin & Theme Registry Get Core Releases API: pricing, parameters and code examples

`wordpress/get-core-releases` · data API · WordPress.org Plugin & Theme Registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wordpress-org-plugin-theme-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wordpress%2Fget-core-releases#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Checking the latest stable WordPress Core version, security branches, download ZIP URLs, and runtime PHP/MySQL requirements.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wordpress%2Fget-core-releases#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wordpress%2Fget-core-releases#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wordpress/get-core-releases"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wordpress/get-core-releases', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wordpress/get-core-releases", {});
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
	result, err := c.Run(ctx, "wordpress/get-core-releases", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wordpress/get-core-releases` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `locale` | string |  | Optional WordPress locale code (e.g. 'en_US', 'fr_FR').  |

## Details

This endpoint returns available WordPress Core release packages, upgrade offers, and minimum runtime requirements such as PHP and MySQL versions. It accepts an optional locale parameter to fetch localized packages. When no parameters are provided, it returns default English release data.

### Use cases

- Detecting the latest stable WordPress Core version to trigger site upgrade notifications.
- Fetching direct ZIP archive URLs for automated server provisioning and container deployment.
- Checking minimum PHP and MySQL version requirements before executing a core update.
- Listing active maintenance and security update branches for automated patch management.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wordpress/get-core-releases" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `locale` | string | No | Optional WordPress locale code (e.g. 'en_US', 'fr_FR'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "latest_version": "7.2",
  "offers": [
    {
      "download": "https://downloads.wordpress.org/release/wordpress-7.2.zip",
      "locale": "en_US",
      "mysql_version": "5.5.5",
      "php_version": "7.4",
      "response": "upgrade",
      "version": "7.2"
    }
  ],
  "returned": 27,
  "url": "https://api.wordpress.org/core/version-check/1.7/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `latest_version` | The latest stable release version number of WordPress Core. |
| `offers[]` | List of available update offers and release packages. |
| `offers[].version` | WordPress Core version string for this specific release package. |
| `offers[].download` | Direct URL to download the WordPress Core release ZIP archive. |
| `offers[].locale` | Language locale code for the package, such as en_US. |
| `offers[].php_version` | Minimum required PHP version string necessary to run this core release. |
| `offers[].mysql_version` | Minimum required MySQL version string necessary to run this core release. |
| `offers[].response` | Recommended update action type for the package, such as upgrade or autoupdate. |
| `returned` | Total count of release offers returned in the response array. |
| `url` | Upstream source URL queried for this version check response. |

### Notes

- The locale parameter accepts standard language and region codes such as en_US or fr_FR.
- The response includes both major manual upgrade packages and automatic minor patch releases across supported maintenance branches.
- To check extension metadata and compatibility alongside core updates, see [wordpress/get-plugin](get-plugin.md) and [wordpress/get-theme](get-theme.md).
- Data comes from WordPress.org Plugin & Theme Registry and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wordpress/get-core-releases.json`](../../../catalog/models/wordpress/get-core-releases.json) · Store page: https://www.sandbase.ai/model/wordpress/get-core-releases
