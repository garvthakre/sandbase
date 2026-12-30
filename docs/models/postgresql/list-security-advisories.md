# PostgreSQL List Security Advisories API: pricing, parameters and code examples

`postgresql/list-security-advisories` · data API · PostgreSQL · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/postgresql.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=postgresql%2Flist-security-advisories#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

To look up PostgreSQL CVEs, affected/fixed versions, CVSS scores, or security vulnerability history.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=postgresql%2Flist-security-advisories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=postgresql%2Flist-security-advisories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "postgresql/list-security-advisories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('postgresql/list-security-advisories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("postgresql/list-security-advisories", {});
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
	result, err := c.Run(ctx, "postgresql/list-security-advisories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/postgresql/list-security-advisories` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cve` | string |  | Optional exact CVE identifier filter (e.g. 'CVE-2026-120154').  |
| `limit` | number |  | Maximum advisories to return (default 25).  |
| `query` | string |  | Optional case-insensitive keyword filter on CVE, component, or description.  |
| `affected_version` | string |  | Optional major version filter matching affected_versions (e.g. '17').  |

## Details

This API returns PostgreSQL security advisories and CVE records, including severity scores, affected components, and patched versions. Requests accept optional filters for specific CVE IDs, affected major release branches, free-text search queries, and custom return limits.

### Use cases

- Checking if a specific PostgreSQL major version is subject to known security advisories.
- Retrieving the CVSS v3 score, vector, and technical description for a given CVE identifier.
- Identifying the exact maintenance release versions that resolve a specific vulnerability.
- Searching the vulnerability catalog for specific keywords or affected database components.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/postgresql/list-security-advisories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `affected_version` | string | No | Optional major version filter matching affected_versions (e.g. '17'). |
| `cve` | string | No | Optional exact CVE identifier filter (e.g. 'CVE-2026-120154'). |
| `limit` | number | No | Maximum advisories to return (default 25). |
| `query` | string | No | Optional case-insensitive keyword filter on CVE, component, or description. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "advisories": [
    {
      "affected_versions": [
        "18"
      ],
      "announcement_url": "https://www.postgresql.org/about/news/postgresql-187-1712-1616-1520-1425-and-19-rc-2-released-3442/",
      "component": "core server",
      "cve": "CVE-2026-120154",
      "cve_url": "https://www.postgresql.org/support/security/CVE-2026-120154/",
      "cvss_v3_score": 4.3,
      "cvss_v3_vector": "AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:N/A:N",
      "description": "PostgreSQL INSERT ... ON CONFLICT can read rows despite row security policies",
      "fixed_versions": [
        "18.7"
      ]
    }
  ],
  "count": 25,
  "total_advisories": 118
}
```

### Response fields

| Field | Meaning |
|---|---|
| `advisories[]` | A list of security advisory entries matching the search parameters. |
| `advisories[].cve` | The unique CVE identifier assigned to the vulnerability. |
| `advisories[].cvss_v3_score` | The numeric CVSS v3 base severity score, ranging from 0.0 to 10.0. |
| `advisories[].cvss_v3_vector` | The standard CVSS v3 metric vector string representing attack characteristics. |
| `advisories[].affected_versions[]` | PostgreSQL major version numbers impacted by the vulnerability. |
| `advisories[].fixed_versions[]` | Specific point release versions where the vulnerability was resolved. |
| `advisories[].component` | The PostgreSQL subsystem or component affected by the issue, such as core server. |
| `advisories[].description` | A brief summary describing the nature and mechanism of the vulnerability. |
| `count` | The number of advisory records returned in the current response. |
| `total_advisories` | The total number of advisories matching the criteria across the entire database. |

### Notes

- The default response returns up to 25 advisories unless modified by the 'limit' parameter.
- The 'affected_version' parameter matches against major versions (for example, '17') rather than patch releases.
- Keyword searches via 'query' are case-insensitive and match against CVE IDs, components, and description text.
- To verify current release status and lifecycle dates for fixed branches, cross-reference with [postgresql/list-versions](list-versions.md).
- Data comes from PostgreSQL and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/postgresql/list-security-advisories.json`](../../../catalog/models/postgresql/list-security-advisories.json) · Store page: https://www.sandbase.ai/model/postgresql/list-security-advisories
