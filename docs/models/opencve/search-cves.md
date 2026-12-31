# OpenCVE Vulnerability Search API: pricing, parameters and code examples

`opencve/search-cves` · data API · OpenCVE · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/opencve.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=opencve%2Fsearch-cves#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Searching recent or historical CVEs with CVSS, EPSS, KEV, and affected vendor/product tags.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=opencve%2Fsearch-cves#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=opencve%2Fsearch-cves#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "opencve/search-cves"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('opencve/search-cves', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("opencve/search-cves", {});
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
	result, err := c.Run(ctx, "opencve/search-cves", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/opencve/search-cves` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cvss` | string |  | Optional CVSS severity filter.  |
| `page` | number |  | Page number (default 1).  |
| `limit` | number |  | Maximum number of CVEs to return from the page (default 20, max 50).  |
| `query` | string |  | Optional keyword search (e.g. 'openssl', 'nginx', 'rce').  |
| `vendor` | string |  | Optional vendor slug filter (e.g. 'microsoft', 'openssl').  |
| `product` | string |  | Optional product slug filter.  |
| `weakness` | string |  | Optional CWE filter (e.g. 'CWE-79', 'CWE-506').  |

## Details

This API searches public CVE records from OpenCVE by keywords, affected vendors, products, CWE identifiers, and CVSS severity levels. It returns a paginated list of vulnerabilities with summary descriptions, severity ratings, exploitation status, and affected software tags. All search filters are optional.

### Use cases

- Find recent high or critical severity vulnerabilities affecting specific software products.
- Monitor newly published CVEs associated with a particular vendor slug.
- Search for vulnerabilities related to specific CWE weaknesses such as path traversal or cross-site scripting.
- Track vulnerabilities flagged in the CISA Known Exploited Vulnerabilities (KEV) catalog.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/opencve/search-cves" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cvss` | string | No | Optional CVSS severity filter. |
| `limit` | number | No | Maximum number of CVEs to return from the page (default 20, max 50). |
| `page` | number | No | Page number (default 1). |
| `product` | string | No | Optional product slug filter. |
| `query` | string | No | Optional keyword search (e.g. 'openssl', 'nginx', 'rce'). |
| `vendor` | string | No | Optional vendor slug filter (e.g. 'microsoft', 'openssl'). |
| `weakness` | string | No | Optional CWE filter (e.g. 'CWE-79', 'CWE-506'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "items": [
    {
      "cve_id": "CVE-2026-160823",
      "cvss": "CVSS 4.0 · 6.3 Medium",
      "description": "Maloja before 3.2.13 contains a weak pseudo-random number generator vulnerability in Audioscrobbler.generate_key() that allows unauthenticated attackers to p...",
      "epss": null,
      "kev": "KEV · Not listed",
      "products": [],
      "title": "Maloja before 3.2.13 Predictable Audioscrobbler Session Keys via Weak PRNG",
      "updated_at": "Dec 28, 2026",
      "url": "https://app.opencve.io/cve/CVE-2026-160823",
      "vendors": []
    }
  ],
  "page": 1,
  "product": null,
  "query": null,
  "source_url": "https://app.opencve.io/cve/?",
  "vendor": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of CVE records returned in the current response page. |
| `page` | The current page number of the search results. |
| `items[].cve_id` | The standard CVE identifier string, such as CVE-2026-160823. |
| `items[].title` | A brief summary title of the vulnerability and affected component. |
| `items[].cvss` | The CVSS version, numeric base score, and qualitative severity rating, formatted as a combined string. |
| `items[].epss` | The Exploit Prediction Scoring System score, or null if unassigned. |
| `items[].kev` | The Known Exploited Vulnerabilities listing status from CISA. |
| `items[].vendors[]` | Names of vendors affected by the vulnerability. |
| `items[].products[]` | Names of specific products affected by the vulnerability. |
| `items[].updated_at` | The date the CVE record was last updated, formatted as 'Mon DD, YYYY'. |

### Notes

- Results are paginated using the 'page' parameter, with the 'limit' parameter controlling the page size up to a maximum of 50 items (default is 20).
- To find valid vendor slugs for filtering, use the [opencve/search-vendors](search-vendors.md) endpoint.
- To view full technical details for an individual vulnerability returned in this list, query [opencve/get-cve](get-cve.md) using the 'cve_id'.
- Data comes from OpenCVE and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/opencve/search-cves.json`](../../../catalog/models/opencve/search-cves.json) · Store page: https://www.sandbase.ai/model/opencve/search-cves
