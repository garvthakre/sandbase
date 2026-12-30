# Ubuntu Security Notices and CVE Tracker Notice API: pricing, parameters and code examples

`ubuntu/notice` · data API · Ubuntu Security Notices and CVE Tracker · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ubuntu-security-notices-and-cve-tracker.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ubuntu%2Fnotice#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a USN or LSN id (or its URL) and need which packages and versions fix it on which Ubuntu releases.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ubuntu%2Fnotice#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ubuntu%2Fnotice#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ubuntu/notice", "notice_id": "USN-5197-1"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ubuntu/notice', {'notice_id': 'USN-5197-1'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ubuntu/notice", {
  "notice_id": "USN-5197-1"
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
	result, err := c.Run(ctx, "ubuntu/notice", sandbase.Params{
		"notice_id": "USN-5197-1",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ubuntu/notice` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | ubuntu.com/security/notices/USN-... page or its .json URL.  |
| `release` | string |  | Ubuntu release as a codename (noble, jammy, focal) or version (24.04, 22.04); also accepts labels like 'Ubuntu 24.04 LTS'.  |
| `notice_id` | string |  | USN-7182-1, LSN-0100-1 or 7182-1.  |

## Details

This API retrieves detailed security information for a single Ubuntu Security Notice (USN) or Livepatch notice (LSN). It returns the vulnerability summary, full description, update instructions, covered Ubuntu releases, patched source and binary packages, and associated CVEs. Requests require either a notice identifier or a canonical Ubuntu notice URL, with an optional filter for a specific Ubuntu release.

### Use cases

- Verify minimum package versions required to remediate a specific USN on an Ubuntu server.
- Map an incoming security advisory to all fixed CVE identifiers and related notices.
- Automate vulnerability tracking across multiple Ubuntu releases and ESM tiers.
- Generate change instructions and release notes for system patching pipelines.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ubuntu/notice" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"notice_id": "USN-5197-1"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `notice_id` | string | No | USN-7182-1, LSN-0100-1 or 7182-1. |
| `release` | string | No | Ubuntu release as a codename (noble, jammy, focal) or version (24.04, 22.04); also accepts labels like 'Ubuntu 24.04 LTS'. |
| `url` | string | No | ubuntu.com/security/notices/USN-... page or its .json URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "notice": "Ubuntu security notices and CVE data by Canonical Ltd. (https://ubuntu.com/security), also published under CC BY-SA 4.0 at https://security-metadata.canonica...",
  "observed_at_ms": 1798478061593,
  "result": {
    "cves": [
      {
        "id": "CVE-2021-44228",
        "notices": [
          "USN-5192-1"
        ],
        "url": "https://ubuntu.com/security/CVE-2021-44228"
      }
    ],
    "description": "It was found that the fix to address CVE-2021-44228 in Apache Log4j 2.15.0 was\nincomplete in certain non-default configurations. An attacker could use this\nv...",
    "id": "USN-5197-1",
    "instructions": "In general, a standard system update will make all the necessary changes.",
    "packages": [
      {
        "description": "Apache Log4j - Logging Framework for Java",
        "is_source": true,
        "name": "apache-log4j2",
        "pocket": null,
        "release": "focal",
        "version": "2.16.0-0.20.04.1"
      }
    ],
    "published": "2021-12-15T19:02:14.815959",
    "references": [],
    "related_notices": [
      "USN-5192-1"
    ],
    "releases": [
      {
        "codename": "impish",
        "support_tag": null,
        "version": "21.10"
      }
    ],
    "summary": "Apache Log4j 2 could be made to crash if it received specially crafted input.",
    "title": "Apache Log4j 2 vulnerability",
    "type": "USN",
    "url": "https://ubuntu.com/security/notices/USN-5197-1"
  },
  "source_url": "https://ubuntu.com/security/notices/USN-5197-1.json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `result.id` | Identifier of the notice, such as 'USN-5197-1' or an LSN equivalent. |
| `result.title` | Brief summary title of the security notice. |
| `result.published` | Publication timestamp formatted as an ISO 8601 string. |
| `result.cves[].id` | Standard CVE identifier addressed by this notice. |
| `result.cves[].notices[]` | Other Ubuntu security notices that also address this specific CVE. |
| `result.packages[].name` | Package name containing the vulnerability fix. |
| `result.packages[].version` | Version string of the fixed package for the specified release. |
| `result.packages[].is_source` | Boolean flag indicating true for a source package or false for a compiled binary package. |
| `result.releases[].codename` | Ubuntu release codename affected by the notice, such as 'focal' or 'jammy'. |
| `result.releases[].support_tag` | Special support lifecycle designation for the release, such as 'ESM' or null for standard support. |

### Notes

- Notices can be retrieved using a notice identifier like 'USN-5197-1' or a full URL to the notice page or JSON payload.
- The 'release' parameter accepts codenames ('focal'), version numbers ('20.04'), or descriptive strings ('Ubuntu 20.04 LTS') to filter the returned package list.
- To search or browse across multiple advisories, use [ubuntu/notices](notices.md), or query specific CVE details with [ubuntu/cve](cve.md).
- Data comes from Ubuntu Security Notices and CVE Tracker and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ubuntu/notice.json`](../../../catalog/models/ubuntu/notice.json) · Store page: https://www.sandbase.ai/model/ubuntu/notice
