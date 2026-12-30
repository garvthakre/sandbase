# Ubuntu Security Notices and CVE Tracker Cve API: pricing, parameters and code examples

`ubuntu/cve` · data API · Ubuntu Security Notices and CVE Tracker · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ubuntu-security-notices-and-cve-tracker.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ubuntu%2Fcve#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You need to know whether a CVE is fixed in Ubuntu, in which release and package version, or why it is still open.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ubuntu%2Fcve#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ubuntu%2Fcve#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ubuntu/cve", "cve_id": "CVE-2021-44228"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ubuntu/cve', {'cve_id': 'CVE-2021-44228'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ubuntu/cve", {
  "cve_id": "CVE-2021-44228"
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
	result, err := c.Run(ctx, "ubuntu/cve", sandbase.Params{
		"cve_id": "CVE-2021-44228",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ubuntu/cve` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | ubuntu.com/security/CVE-... page or cves/CVE-....json URL.  |
| `cve_id` | string |  | CVE id, e.g. CVE-2024-6387. Pattern: ^\s*[Cc][Vv][Ee]-[0-9]{4}-[0-9]{4,19}\s*$.  |
| `package` | string |  | Only this source package's statuses (exact name).  |
| `release` | string |  | Ubuntu release as a codename (noble, jammy, focal) or version (24.04, 22.04); also accepts labels like 'Ubuntu 24.04 LTS'.  |

## Details

This API retrieves detailed security tracking information for a specific Common Vulnerabilities and Exposures (CVE) identifier from the Ubuntu CVE tracker. It returns the Ubuntu priority, CVSS metrics, descriptive notes, mitigation steps, related Ubuntu Security Notices (USNs), and the patch status across Ubuntu releases and repository pockets for affected source packages. Requests require either a standard CVE ID or an Ubuntu security advisory URL, with optional parameters to filter by package or release.

### Use cases

- Determine the exact package version that patches a specific vulnerability on an active Ubuntu server.
- Verify whether an open CVE is currently deferred, ignored, or pending triage for a specific Ubuntu release.
- Retrieve associated Ubuntu Security Notice (USN) identifiers to track official security announcements.
- Extract upstream patch commits and reference links to evaluate workarounds and fixes for unpatched packages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ubuntu/cve" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"cve_id": "CVE-2021-44228"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cve_id` | string | No | CVE id, e.g. CVE-2024-6387. Pattern: ^\s*[Cc][Vv][Ee]-[0-9]{4}-[0-9]{4,19}\s*$. |
| `package` | string | No | Only this source package's statuses (exact name). |
| `release` | string | No | Ubuntu release as a codename (noble, jammy, focal) or version (24.04, 22.04); also accepts labels like 'Ubuntu 24.04 LTS'. |
| `url` | string | No | ubuntu.com/security/CVE-... page or cves/CVE-....json URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "notice": "Ubuntu security notices and CVE data by Canonical Ltd. (https://ubuntu.com/security), also published under CC BY-SA 4.0 at https://security-metadata.canonica...",
  "observed_at_ms": 1798478054262,
  "result": {
    "bugs": [],
    "cvss": {
      "v3_score": 10,
      "v3_severity": "CRITICAL",
      "v3_vector": "CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H",
      "v4_vector": null
    },
    "description": "Apache Log4j2 2.0-beta9 through 2.15.0 (excluding security releases 2.12.2,\n2.12.3, and 2.3.1) JNDI features used in configuration, log messages, and\nparamet...",
    "id": "CVE-2021-44228",
    "mitigation": null,
    "notes": [
      {
        "author": "mdeslaur",
        "note": "apache-log4j1.2 contains a similar issue in a non-default\nconfiguration, and it was assigned CVE-2021-4104, see that CVE for\ninformation about apache-log4j1.2"
      }
    ],
    "notices": [
      {
        "id": "USN-5192-1",
        "published": "2021-12-14T13:39:20.973277",
        "title": "Apache Log4j 2 vulnerability",
        "url": "https://ubuntu.com/security/notices/USN-5192-1"
      }
    ],
    "packages": [
      {
        "name": "apache-log4j2",
        "statuses": [
          {
            "component": null,
            "detail": "2.10.0-2ubuntu0.1",
            "pocket": "security",
            "release": "bionic",
            "release_version": "18.04",
            "status": "released"
          }
        ]
      }
    ],
    "patches": [
      {
        "package": "apache-log4j2",
        "patches": [
          "upstream: https://github.com/apache/logging-log4j2/commit/c77b3cb39312b83b053d23a2158b99ac7de44dd3"
        ]
      }
    ],
    "priority": "high",
    "published": "2021-12-10T00:00:00",
    "references": [
      "https://wiki.ubuntu.com/SecurityTeam/KnowledgeBase/Log4Shell"
    ],
    "status": "active",
    "ubuntu_description": null,
    "updated_at": "2025-08-25T23:42:52.988006+00:00",
    "url": "https://ubuntu.com/security/CVE-2021-44228"
  },
  "source_url": "https://ubuntu.com/security/cves/CVE-2021-44228.json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `result.id` | The standard CVE identifier, such as CVE-2021-44228. |
| `result.priority` | The Ubuntu security team's assessed priority level for the vulnerability (e.g., high, medium, low). |
| `result.cvss.v3_score` | The numeric CVSS v3 base score ranging from 0.0 to 10.0. |
| `result.cvss.v3_vector` | The complete CVSS v3 vector string detailing attack complexity, vectors, and impacts. |
| `result.notices[].id` | The identifier of an associated Ubuntu Security Notice that resolves the CVE. |
| `result.packages[].name` | The exact source package name tracked for this vulnerability. |
| `result.packages[].statuses[].release` | The Ubuntu release series codename, such as focal, bionic, or jammy. |
| `result.packages[].statuses[].status` | The package triage status in the specified release (e.g., released, needed, pending, deferred, or not-affected). |
| `result.packages[].statuses[].detail` | The package version string containing the fix if released, or additional status detail. |
| `result.packages[].statuses[].pocket` | The package archive pocket where the status applies, such as security, esm-infra, or esm-apps. |

### Notes

- You can identify the vulnerability using either `cve_id` (case-insensitive CVE pattern) or by supplying an Ubuntu security page link via `url`.
- Use the `package` and `release` query parameters to limit the nested `packages` list to a single source package or distribution codename/version.
- To search for multiple vulnerabilities or list CVEs across releases, use [ubuntu/cves](cves.md), and fetch full advisory details using [ubuntu/notice](notice.md).
- Data comes from Ubuntu Security Notices and CVE Tracker and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ubuntu/cve.json`](../../../catalog/models/ubuntu/cve.json) · Store page: https://www.sandbase.ai/model/ubuntu/cve
