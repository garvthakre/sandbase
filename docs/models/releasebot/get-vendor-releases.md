# Releasebot Software Release Notes Get Vendor Releases API: pricing, parameters and code examples

`releasebot/get-vendor-releases` · data API · Releasebot Software Release Notes · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/releasebot-software-release-notes.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=releasebot%2Fget-vendor-releases#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading structured release notes, version numbers, summaries, and official changelog URLs for a specific vendor like 1password, anthropic, or openai.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=releasebot%2Fget-vendor-releases#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=releasebot%2Fget-vendor-releases#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "releasebot/get-vendor-releases", "vendor": "1password"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('releasebot/get-vendor-releases', {'vendor': '1password'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("releasebot/get-vendor-releases", {
  "vendor": "1password"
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
	result, err := c.Run(ctx, "releasebot/get-vendor-releases", sandbase.Params{
		"vendor": "1password",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/releasebot/get-vendor-releases` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of releases to return (default 15).  |
| `vendor` | string | yes | Vendor slug (e.g. 1password, anthropic, openai) or full releasebot.io/updates/<vendor> URL.  |

## Details

This API retrieves tracked software products and a reverse-chronological feed of release notes for a specified vendor. It requires a vendor slug or releasebot profile URL, with an optional limit parameter to control the number of returned releases.

### Use cases

- Monitor changelogs and software version updates across all tools published by a specific vendor.
- Display recent software release summaries and release dates in internal developer dashboards.
- Automate alerting when a vendor publishes a new patch or major version release.
- Aggregate direct links to official vendor changelog sources for compliance and audit tracking.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/releasebot/get-vendor-releases" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"vendor": "1password"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of releases to return (default 15). |
| `vendor` | string | Yes | Vendor slug (e.g. 1password, anthropic, openai) or full releasebot.io/updates/<vendor> URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "products": [
    {
      "name": "1Password Browser",
      "release_count": 66,
      "slug": "1password-browser",
      "source_url": "https://releases.1password.com/b5x/stable/"
    }
  ],
  "release_total": 257,
  "releases": [
    {
      "product_name": "Developers",
      "release_date": "2026-12-17T00:00:00",
      "slug": "1password-cli-33516",
      "source_url": "https://releases.1password.com/developers",
      "summary": "Developers releases 1Password CLI 2.44.0 with provisioning configuration, user management for provisioned accounts, faster environment commands, and updated ...",
      "title": "1Password CLI",
      "version": "2.44.0"
    }
  ],
  "url": "https://releasebot.io/updates/1password",
  "vendor_name": "1Password",
  "vendor_slug": "1password"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `vendor_name` | The display name of the software vendor. |
| `vendor_slug` | The normalized identifier slug for the vendor. |
| `release_total` | The total number of tracked releases recorded for this vendor. |
| `products[].name` | The name of a specific product tracked under the vendor. |
| `products[].release_count` | The total count of releases tracked for that individual product. |
| `products[].source_url` | The URL pointing to the product's official external changelog or release page. |
| `releases[].product_name` | The name of the product associated with the release entry. |
| `releases[].release_date` | The date and time the release was published, formatted as an ISO 8601 string. |
| `releases[].version` | The version string or tag assigned to the release. |
| `releases[].summary` | A short text summary describing the updates, improvements, or fixes in the release. |

### Notes

- The vendor parameter accepts either a simple slug (such as '1password' or 'openai') or a full URL in the format releasebot.io/updates/<vendor>.
- The limit parameter controls the maximum number of release entries returned in the releases array, defaulting to 15.
- To discover software offerings across broader classifications or explore alternative tools, consider using [releasebot/list-categories](list-categories.md) or [releasebot/get-category](get-category.md).
- Data comes from Releasebot Software Release Notes and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/releasebot/get-vendor-releases.json`](../../../catalog/models/releasebot/get-vendor-releases.json) · Store page: https://www.sandbase.ai/model/releasebot/get-vendor-releases
