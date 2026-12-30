# Atlassian Marketplace Versions API: pricing, parameters and code examples

`marketplace-atlassian/versions` · data API · Atlassian Marketplace · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/atlassian-marketplace.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=marketplace-atlassian%2Fversions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Release history for a known app_id (or app_key).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=marketplace-atlassian%2Fversions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=marketplace-atlassian%2Fversions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "marketplace-atlassian/versions", "app_id": "1210933"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('marketplace-atlassian/versions', {'app_id': '1210933'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("marketplace-atlassian/versions", {
  "app_id": "1210933"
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
	result, err := c.Run(ctx, "marketplace-atlassian/versions", sandbase.Params{
		"app_id": "1210933",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/marketplace-atlassian/versions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Versions per page, 1-50; default 10.  |
| `app_id` | string |  | Numeric app id, e.g. 1223326 (addonId in search results). Pattern: ^[0-9]{1,12}$.  |
| `cursor` | string |  | Opaque cursor from a previous page's next_cursor. Pattern: ^[A-Za-z0-9=_-]+$.  |
| `app_key` | string |  | App key, e.g. appsplus-broken-links-confluence. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]{0,200}$.  |
| `hosting` | string |  | cloud (default), server or data_center.  |

## Details

Returns the release history for an Atlassian Marketplace app under a specific hosting type, sorted newest first. It requires either a numeric `app_id` or string `app_key`, and accepts optional filters for hosting platform and page size.

### Use cases

- Track recent app updates and security-related scope modifications across releases.
- Audit version release frequency and developer maintenance cadence over time.
- Verify build numbers and version compatibility when troubleshooting deployment issues.
- Extract release notes and change summaries to populate internal software catalogs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/marketplace-atlassian/versions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"app_id": "1210933"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `app_id` | string | No | Numeric app id, e.g. 1223326 (addonId in search results). Pattern: ^[0-9]{1,12}$. |
| `app_key` | string | No | App key, e.g. appsplus-broken-links-confluence. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]{0,200}$. |
| `cursor` | string | No | Opaque cursor from a previous page's next_cursor. Pattern: ^[A-Za-z0-9=_-]+$. |
| `hosting` | string | No | cloud (default), server or data_center. |
| `limit` | number | No | Versions per page, 1-50; default 10. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "app_id": "1210933",
  "hosting": "cloud",
  "next_cursor": "16001001340",
  "observed_at_ms": 1798477939727,
  "source_url": "https://marketplace.atlassian.com/apps/1210933/draw-io-diagrams-uml-bpmn-aws-erd-flowcharts/version-history?hosting=cloud",
  "total_count": 132,
  "versions": [
    {
      "build_number": "17001001070",
      "payment_model": "PAID_VIA_ATLASSIAN",
      "release_notes": "Minor version update",
      "release_summary": "Minor version update",
      "released_at": "2026-12-23T13:41:43.537439376Z",
      "version": "8.1.0"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `app_id` | Numeric identifier for the app. |
| `hosting` | Hosting environment for the queried version history, such as cloud, server, or data_center. |
| `next_cursor` | Pagination cursor to pass as the cursor parameter in the next request. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the version data was retrieved. |
| `total_count` | Total number of releases available for the specified app and hosting option. |
| `versions[].build_number` | Unique internal build identifier string for the specific release. |
| `versions[].payment_model` | Billing model associated with the release, such as PAID_VIA_ATLASSIAN. |
| `versions[].released_at` | Timestamp of the release in ISO 8601 UTC format. |
| `versions[].version` | Public semantic version label assigned to the release. |
| `versions[].release_notes` | Detailed changelog for the version, which may contain raw text or HTML markup. |

### Notes

- Specify either `app_id` or `app_key` to identify the app; discover IDs using [marketplace-atlassian/search](search.md).
- Results default to the `cloud` hosting platform; pass `server` or `data_center` to view alternate release lines.
- Pagination is handled by passing the returned `next_cursor` string into the `cursor` request parameter, with a page limit between 1 and 50.
- Detailed app metadata, descriptions, and current status can be looked up using [marketplace-atlassian/app](app.md).
- Data comes from Atlassian Marketplace and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/marketplace-atlassian/versions.json`](../../../catalog/models/marketplace-atlassian/versions.json) · Store page: https://www.sandbase.ai/model/marketplace-atlassian/versions
