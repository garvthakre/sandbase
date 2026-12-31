# OpenCVE Vulnerability Details API: pricing, parameters and code examples

`opencve/get-cve` · data API · OpenCVE · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/opencve.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=opencve%2Fget-cve#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Look up vulnerability records by CVE ID. Get CVSS severity ratings, EPSS exploit prediction scores, CWE classifications, and security reference links.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=opencve%2Fget-cve#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=opencve%2Fget-cve#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "opencve/get-cve", "cve_id": "CVE-2024-3094"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('opencve/get-cve', {'cve_id': 'CVE-2024-3094'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("opencve/get-cve", {
  "cve_id": "CVE-2024-3094"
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
	result, err := c.Run(ctx, "opencve/get-cve", sandbase.Params{
		"cve_id": "CVE-2024-3094",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/opencve/get-cve` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cve_id` | string | yes | CVE identifier (e.g. 'CVE-2024-3094') or OpenCVE CVE URL.  |

## Details

This API retrieves detailed vulnerability records for a single Common Vulnerabilities and Exposures (CVE) identifier. It takes a CVE ID or an OpenCVE URL and returns its severity rating, exploit prediction scores, weakness classifications, and reference links.

### Use cases

- Checking CVSS severity and EPSS probability metrics for a newly reported vulnerability.
- Verifying whether a vulnerability is tracked in the CISA Known Exploited Vulnerabilities (KEV) catalog.
- Retrieving external security advisories and proof-of-concept links for remediation research.
- Mapping a vulnerability identifier to its associated Common Weakness Enumeration (CWE) categories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/opencve/get-cve" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"cve_id": "CVE-2024-3094"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cve_id` | string | Yes | CVE identifier (e.g. 'CVE-2024-3094') or OpenCVE CVE URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "cve_id": "CVE-2024-3094",
  "cvss": "CVSS 3.1 · 10 Critical",
  "cwes": [
    "CWE-506"
  ],
  "description": "Malicious code was discovered in the upstream tarballs of xz, starting with version 5.6.0. Through a series of complex obfuscations, the liblzma build proces...",
  "epss": "EPSS 90.9%",
  "exploits": "Exploits · 7",
  "kev": "KEV · Not listed",
  "published_at": "Mar 29, 2024",
  "references": [
    "http://www.openwall.com/lists/oss-security/2024/03/29/10"
  ],
  "source_url": "https://app.opencve.io/cve/CVE-2024-3094"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `cve_id` | The standard CVE identifier. |
| `cvss` | The CVSS version, numeric score, and severity level formatted as a single string. |
| `cwes[]` | List of associated Common Weakness Enumeration identifiers. |
| `description` | Detailed textual explanation of the vulnerability and its attack vectors. |
| `epss` | The Exploit Prediction Scoring System probability formatted as a percentage string. |
| `exploits` | The count of known public exploits formatted as a descriptive string. |
| `kev` | Listing status within the CISA Known Exploited Vulnerabilities catalog. |
| `published_at` | The original vulnerability publication date in Mon DD, YYYY format. |
| `references[]` | External advisory, patch, and disclosure URLs related to the CVE. |
| `source_url` | The direct web URL for the vulnerability record on OpenCVE. |

### Notes

- The cve_id parameter accepts either a standard identifier (such as CVE-2024-3094) or a full OpenCVE page URL.
- Metric fields like cvss, epss, and exploits return human-readable text strings rather than raw numeric values.
- To locate vulnerability IDs by keyword, vendor, or product, use [opencve/search-cves](search-cves.md).
- Data comes from OpenCVE and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/opencve/get-cve.json`](../../../catalog/models/opencve/get-cve.json) · Store page: https://www.sandbase.ai/model/opencve/get-cve
