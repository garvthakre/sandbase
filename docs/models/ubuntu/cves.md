# Ubuntu Security Notices and CVE Tracker Cves API: pricing, parameters and code examples

`ubuntu/cves` · data API · Ubuntu Security Notices and CVE Tracker · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ubuntu-security-notices-and-cve-tracker.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ubuntu%2Fcves#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search Ubuntu security vulnerabilities, CVSS scores, and fixing USNs by package, release, priority, or status to evaluate patch availability.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ubuntu%2Fcves#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ubuntu%2Fcves#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ubuntu/cves", "package": "openssh"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ubuntu/cves', {'package': 'openssh'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ubuntu/cves", {
  "package": "openssh"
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
	result, err := c.Run(ctx, "ubuntu/cves", sandbase.Params{
		"package": "openssh",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ubuntu/cves` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted ubuntu.com/security/cves list or cves.json URL (q, package, version, status, priority, order, sort_by, offset apply). Explicit fields win.  |
| `sort` | string |  | Sort by publication (default) or last change.  |
| `limit` | number |  | Results per page, default 10 (Ubuntu's maximum is 20).  |
| `order` | string |  | Default newest.  |
| `query` | string |  | Text matched against the CVE id and descriptions.  |
| `cursor` | string |  | next_cursor of a previous page.  |
| `status` | array |  | Package statuses to match (any).  |
| `package` | string |  | Source package name, e.g. openssh, linux, nginx.  |
| `release` | string |  | Ubuntu release as a codename (noble, jammy, focal) or version (24.04, 22.04); also accepts labels like 'Ubuntu 24.04 LTS'.  |
| `priority` | array |  | Ubuntu priorities to match (any).  |
| `exact_package` | boolean |  | Keep only CVEs listing exactly this package, with the given status on the given release. Default true.  |

## Details

This API searches the Ubuntu CVE tracker and returns matching security vulnerabilities along with their priority, CVSS scores, descriptions, fixing Ubuntu Security Notices (USNs), and per-release package patch statuses. It accepts filters such as package name, CVE identifier, keyword query, Ubuntu release version or codename, package status, and priority level. You can also query it using a direct Ubuntu CVE list or cves.json URL.

### Use cases

- List unpatched CVEs marked as 'needed' for a specific package on an active Ubuntu release.
- Monitor newly published high or critical priority vulnerabilities affecting Ubuntu systems.
- Check whether a specific software component is marked as not-affected, deferred, or pending across different Ubuntu versions.
- Audit historical vulnerabilities and their corresponding USN fix announcements for package dependencies.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ubuntu/cves" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"package": "openssh"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | next_cursor of a previous page. |
| `exact_package` | boolean | No | Keep only CVEs listing exactly this package, with the given status on the given release. Default true. |
| `limit` | number | No | Results per page, default 10 (Ubuntu's maximum is 20). |
| `order` | string | No | Default newest. |
| `package` | string | No | Source package name, e.g. openssh, linux, nginx. |
| `priority` | array<string> | No | Ubuntu priorities to match (any). |
| `query` | string | No | Text matched against the CVE id and descriptions. |
| `release` | string | No | Ubuntu release as a codename (noble, jammy, focal) or version (24.04, 22.04); also accepts labels like 'Ubuntu 24.04 LTS'. |
| `sort` | string | No | Sort by publication (default) or last change. |
| `status` | array<string> | No | Package statuses to match (any). |
| `url` | string | No | A pasted ubuntu.com/security/cves list or cves.json URL (q, package, version, status, priority, order, sort_by, offset apply). Explicit fields win. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "next_cursor": "10",
  "notice": "Ubuntu security notices and CVE data by Canonical Ltd. (https://ubuntu.com/security), also published under CC BY-SA 4.0 at https://security-metadata.canonica...",
  "observed_at_ms": 1798478065064,
  "results": [
    {
      "cvss": {
        "v3_score": 8.1,
        "v3_severity": "HIGH",
        "v3_vector": "CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H",
        "v4_vector": null
      },
      "description": "sshd in OpenSSH before 10.6p2 on Linux, when musl libc is used without PAM,\nlacks a workaround for a password authentication bypass (related to\nmisinterpreta...",
      "id": "CVE-2026-123158",
      "notices": [],
      "packages": [
        {
          "name": "openssh",
          "statuses": [
            {
              "component": null,
              "detail": null,
              "pocket": "security",
              "release": "upstream",
              "release_version": null,
              "status": "needs-triage"
            }
          ]
        }
      ],
      "priority": "high",
      "published": "2026-11-05T16:17:00",
      "status": "active",
      "updated_at": "2026-11-18T10:00:56.901056+00:00",
      "url": "https://ubuntu.com/security/CVE-2026-123158"
    }
  ],
  "source_url": "https://ubuntu.com/security/cves.json?limit=20&offset=0&package=openssh",
  "upstream_total": 126
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of CVE records returned in the current response page. |
| `next_cursor` | Pagination cursor token to pass into subsequent requests to retrieve the next page of results. |
| `results[].id` | The common vulnerability and exposure identifier, such as CVE-2026-123158. |
| `results[].priority` | The severity priority assigned by Ubuntu, such as critical, high, medium, or low. |
| `results[].cvss.v3_score` | The CVSS version 3 base score as a floating-point number from 0.0 to 10.0, or null if unassigned. |
| `results[].description` | Text summary describing the security flaw and how it manifests. |
| `results[].packages[].name` | The Ubuntu source package name associated with the vulnerability. |
| `results[].packages[].statuses[].release` | The target Ubuntu series codename (such as jammy or focal) or 'upstream'. |
| `results[].packages[].statuses[].status` | The patch state for the release, such as needed, needs-triage, pending, deferred, released, or not-affected. |
| `upstream_total` | The total number of matching CVEs found by the upstream Ubuntu tracker. |

### Notes

- Pagination is handled using the 'cursor' parameter with the value from 'next_cursor'; the 'limit' parameter defaults to 10 and cannot exceed 20.
- The 'exact_package' parameter defaults to true to filter out substring package matches (like rust-openssl when searching for openssl).
- Ubuntu releases can be provided as numeric versions (e.g., '22.04') or series codenames (e.g., 'jammy').
- To look up full details for a single vulnerability or specific security advisory, refer to [ubuntu/cve](cve.md) or [ubuntu/notice](notice.md).
- Data comes from Ubuntu Security Notices and CVE Tracker and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ubuntu/cves.json`](../../../catalog/models/ubuntu/cves.json) · Store page: https://www.sandbase.ai/model/ubuntu/cves
