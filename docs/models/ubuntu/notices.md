# Ubuntu Security Notices and CVE Tracker Notices API: pricing, parameters and code examples

`ubuntu/notices` · data API · Ubuntu Security Notices and CVE Tracker · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ubuntu-security-notices-and-cve-tracker.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ubuntu%2Fnotices#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search Ubuntu Security and Livepatch notices by CVE, package, release, or date. Retrieve affected releases, patched package versions, and linked CVE IDs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ubuntu%2Fnotices#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ubuntu%2Fnotices#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ubuntu/notices"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ubuntu/notices', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ubuntu/notices", {});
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
	result, err := c.Run(ctx, "ubuntu/notices", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ubuntu/notices` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cve` | string |  | Only notices that fix this CVE. Pattern: ^\s*[Cc][Vv][Ee]-[0-9]{4}-[0-9]{4,19}\s*$.  |
| `url` | string |  | A pasted ubuntu.com/security/notices list (its release, package, details and offset parameters apply), notices.json or rss.xml/atom.xml URL. Explicit fields win.  |
| `days` | number |  | Only notices published in the last N days (UTC, today included). Mutually exclusive with published_from.  |
| `limit` | number |  | Results per page, default 10 (Ubuntu's maximum is 20).  |
| `order` | string |  | Default newest.  |
| `query` | string |  | Words matched against the notice id, title, text and CVE ids.  |
| `cursor` | string |  | next_cursor of a previous page.  |
| `package` | string |  | Package name (source or binary), matched exactly, e.g. openssh, openssl, linux.  |
| `release` | string |  | Ubuntu release as a codename (noble, jammy, focal) or version (24.04, 22.04); also accepts labels like 'Ubuntu 24.04 LTS'.  |
| `published_to` | string |  | Published on or before this date (YYYY-MM-DD).  |
| `published_from` | string |  | Published on or after this date (YYYY-MM-DD).  |

## Details

This API searches Ubuntu Security Notices (USN) and Livepatch notices (LSN) sorted newest first. It accepts filters such as CVE IDs, exact package names, Ubuntu release versions or codenames, keyword queries, and publication date intervals. The response provides structured notices including affected releases, patched package versions, associated CVEs, and pagination cursors.

### Use cases

- Find which Ubuntu Security Notices address a specific vulnerability like CVE-2024-6387.
- Check for recent security advisories affecting a package like openssh on Ubuntu 24.04 (noble).
- Track all Ubuntu security patches published across the fleet within the last 7 days.
- Parse fixed package version requirements for vulnerability management and patch compliance systems.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ubuntu/notices" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | next_cursor of a previous page. |
| `cve` | string | No | Only notices that fix this CVE. Pattern: ^\s*[Cc][Vv][Ee]-[0-9]{4}-[0-9]{4,19}\s*$. |
| `days` | number | No | Only notices published in the last N days (UTC, today included). Mutually exclusive with published_from. |
| `limit` | number | No | Results per page, default 10 (Ubuntu's maximum is 20). |
| `order` | string | No | Default newest. |
| `package` | string | No | Package name (source or binary), matched exactly, e.g. openssh, openssl, linux. |
| `published_from` | string | No | Published on or after this date (YYYY-MM-DD). |
| `published_to` | string | No | Published on or before this date (YYYY-MM-DD). |
| `query` | string | No | Words matched against the notice id, title, text and CVE ids. |
| `release` | string | No | Ubuntu release as a codename (noble, jammy, focal) or version (24.04, 22.04); also accepts labels like 'Ubuntu 24.04 LTS'. |
| `url` | string | No | A pasted ubuntu.com/security/notices list (its release, package, details and offset parameters apply), notices.json or rss.xml/atom.xml URL. Explicit fields win. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "next_cursor": "10",
  "notice": "Ubuntu security notices and CVE data by Canonical Ltd. (https://ubuntu.com/security), also published under CC BY-SA 4.0 at https://security-metadata.canonica...",
  "observed_at_ms": 1798475253010,
  "results": [
    {
      "cves": [],
      "id": "USN-9929-1",
      "published": "2026-12-28T12:45:59.860171",
      "related_notices": [],
      "releases": [
        {
          "codename": "noble",
          "support_tag": "LTS",
          "version": "24.04"
        }
      ],
      "source_packages": [
        {
          "name": "curl",
          "release": "jammy",
          "version": "7.81.0-1ubuntu1.33"
        }
      ],
      "summary": "USN-8670-2 and USN-8487-1 introduced regressions in curl.",
      "title": "curl regression",
      "type": "USN",
      "url": "https://ubuntu.com/security/notices/USN-9929-1"
    }
  ],
  "source_url": "https://ubuntu.com/security/notices.json?limit=10&offset=0",
  "upstream_total": 12547
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of notice records returned in the current response page. |
| `next_cursor` | The pagination token or offset to pass as cursor in subsequent requests. |
| `results[].id` | The identifier of the advisory, such as USN-9929-1. |
| `results[].published` | The ISO 8601 UTC timestamp when the security notice was published. |
| `results[].releases[].codename` | The Ubuntu release codename affected by the notice, such as jammy or noble. |
| `results[].releases[].support_tag` | The maintenance tier for the release, such as LTS or ESM. |
| `results[].source_packages[].name` | The exact source package name containing the fix. |
| `results[].source_packages[].version` | The specific package version string containing the fix for the given release. |
| `results[].summary` | A short summary describing the issue or regression addressed by the notice. |
| `upstream_total` | The total count of matching notices available in the upstream repository. |

### Notes

- The limit parameter controls page size up to a maximum of 20, and pagination is handled by passing next_cursor into the cursor parameter.
- The days parameter cannot be used simultaneously with published_from.
- Package lookups require exact source or binary package names (e.g., openssh, curl, or vim).
- For detailed per-vulnerability data or single advisories, see [ubuntu/cve](cve.md) and [ubuntu/notice](notice.md).
- Data comes from Ubuntu Security Notices and CVE Tracker and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ubuntu/notices.json`](../../../catalog/models/ubuntu/notices.json) · Store page: https://www.sandbase.ai/model/ubuntu/notices
