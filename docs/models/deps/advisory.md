# deps.dev Advisory API: pricing, parameters and code examples

`deps/advisory` · data API · deps.dev · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/deps-dev.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=deps%2Fadvisory#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Expand an advisory id from `version.advisory_ids` or `dependencies`: what it is, how severe, which versions are affected and which fix it.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=deps%2Fadvisory#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=deps%2Fadvisory#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "deps/advisory", "id": "GHSA-gc5v-m9x4-r6x2"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('deps/advisory', {'id': 'GHSA-gc5v-m9x4-r6x2'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("deps/advisory", {
  "id": "GHSA-gc5v-m9x4-r6x2"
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
	result, err := c.Run(ctx, "deps/advisory", sandbase.Params{
		"id": "GHSA-gc5v-m9x4-r6x2",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/deps/advisory` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string | yes | Advisory id as deps.dev keys it, normally a GHSA id (`GHSA-gc5v-m9x4-r6x2`).  |

## Details

The deps.dev Advisory API retrieves complete security vulnerability details for a given advisory identifier, typically a GHSA ID. It returns advisory metadata including title, description, CVSS scores, related CVE aliases, disclosure timestamps, and lists of affected and unaffected package versions. The endpoint requires a single advisory ID string.

### Use cases

- Look up full vulnerability context using advisory IDs returned by the package version or dependency endpoints.
- Determine the exact fixed version of a package to remediate a detected vulnerability.
- Map platform-specific GHSA identifiers to common industry aliases like CVE or PYSEC IDs.
- Evaluate security risk based on CVSS v3 metrics and severity ratings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/deps/advisory" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "GHSA-gc5v-m9x4-r6x2"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | Yes | Advisory id as deps.dev keys it, normally a GHSA id (`GHSA-gc5v-m9x4-r6x2`). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "aliases": [
    "CVE-2026-25645"
  ],
  "cvss3_score": 4.4,
  "description": "### Impact\nThe `requests.utils.extract_zipped_paths()` utility function uses a predictable filename when extracting files from zip archives into the system t...",
  "disclosed_at": 1774457788,
  "github_severity": "MODERATE",
  "id": "GHSA-gc5v-m9x4-r6x2",
  "indexed_at": 1798461048,
  "observed_at_ms": 1798475300167,
  "packages": [
    {
      "affected_ranges": "{[0.0.0.dev0:2.33.0)}",
      "affected_version_count": 155,
      "affected_versions": [
        "2.32.5"
      ],
      "name": "requests",
      "raw_affected": "Introduced: 0, Fixed: 2.33.0",
      "system": "PYPI",
      "unaffected_version_count": 6,
      "unaffected_versions": [
        "2.34.2"
      ],
      "url": "https://deps.dev/pypi/requests"
    }
  ],
  "reference_urls": [
    "https://github.com/github/advisory-database/blob/main/advisories/github-reviewed/2026/03/GHSA-gc5v-m9x4-r6x2/GHSA-gc5v-m9x4-r6x2.json"
  ],
  "severity": "UNKNOWN",
  "source": "OSV",
  "source_advisory_url": "https://osv.dev/vulnerability/GHSA-gc5v-m9x4-r6x2",
  "source_url": "https://deps.dev/_/advisory/osv/GHSA-gc5v-m9x4-r6x2",
  "title": "Requests has Insecure Temp File Reuse in its extract_zipped_paths() utility function",
  "url": "https://deps.dev/advisory/osv/GHSA-gc5v-m9x4-r6x2"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The primary identifier for the advisory as indexed by deps.dev, such as a GitHub Security Advisory ID. |
| `aliases[]` | Alternative cross-referenced identifiers for the same vulnerability, including CVE and ecosystem-specific IDs. |
| `cvss3_score` | The Common Vulnerability Scoring System (CVSS) version 3 base score, represented as a decimal number up to 10.0. |
| `disclosed_at` | The public disclosure timestamp of the advisory, expressed in Unix epoch seconds. |
| `github_severity` | The qualitative severity level assigned by GitHub, such as MODERATE or HIGH. |
| `packages[].name` | The name of the software package affected by the advisory. |
| `packages[].system` | The package ecosystem to which the affected package belongs, such as PYPI or NPM. |
| `packages[].affected_ranges` | The string representation of the version range intervals impacted by the vulnerability. |
| `packages[].unaffected_versions[]` | Specific version strings that are verified not to be vulnerable, including patched releases. |
| `reference_urls[]` | External URLs related to the advisory, including source code repositories, commits, and database records. |

### Notes

- The `id` parameter expects an advisory identifier as indexed by deps.dev, usually starting with `GHSA-`; invalid or unknown IDs return a `not_found` error.
- You can extract advisory IDs to query this endpoint from the `version.advisory_ids` list in [deps/version](version.md) or from [deps/dependencies](dependencies.md).
- Timestamps are split across formats: `disclosed_at` and `indexed_at` are in Unix epoch seconds, while `observed_at_ms` is in milliseconds.
- Data comes from deps.dev and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/deps/advisory.json`](../../../catalog/models/deps/advisory.json) · Store page: https://www.sandbase.ai/model/deps/advisory
