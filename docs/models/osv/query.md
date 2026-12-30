# OSV.dev open source vulnerabilities Query API: pricing, parameters and code examples

`osv/query` · data API · OSV.dev open source vulnerabilities · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/osv-dev-open-source-vulnerabilities.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=osv%2Fquery#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

"Is lodash 4.17.15 vulnerable?", "what should I upgrade to": one package at a time.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=osv%2Fquery#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=osv%2Fquery#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "osv/query", "ecosystem": "npm", "name": "lodash", "version": "4.17.15"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('osv/query', {'ecosystem': 'npm', 'name': 'lodash', 'version': '4.17.15'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("osv/query", {
  "ecosystem": "npm",
  "name": "lodash",
  "version": "4.17.15"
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
	result, err := c.Run(ctx, "osv/query", sandbase.Params{
		"ecosystem": "npm",
		"name": "lodash",
		"version": "4.17.15",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/osv/query` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `name` | string |  | Package name in the ecosystem: `lodash`, `jinja2`, `golang.org/x/net`, `org.apache.logging.log4j:log4j-core` (Maven group:artifact).  |
| `purl` | string |  | Package URL instead of ecosystem+name, optionally with the version: pkg:npm/lodash@4.17.15, pkg:maven/org.apache.logging.log4j/log4j-core@2.14.1.  |
| `commit` | string |  | Full Git commit hash: vulnerabilities whose affected ranges include it (C/C++ and other source-level records). Pattern: ^[0-9a-fA-F]{40}$.  |
| `cursor` | string |  | next_cursor from a previous answer for the same query (OSV.dev page token).  |
| `version` | string |  | Exact version to check (4.17.15). Omit to list every vulnerability recorded for the package.  |
| `ecosystem` | string |  | OSV ecosystem: npm, PyPI, Go, Maven, crates.io, RubyGems, NuGet, Packagist, Pub, Hex, Hackage, CRAN, GitHub Actions, or a distribution with release (Debian:12, Alpine:v3.20, Ubuntu:22.04:LTS). Case-insensitive; cargo,…  |
| `include_details` | boolean |  | Add each record's full Markdown description (`details`); off by default to keep answers small.  |

## Details

Queries known vulnerabilities affecting a specific open source package version, entire package, or Git commit hash across supported ecosystems. It accepts either an ecosystem and package name, a package URL (purl), or a commit hash, with an optional version string. Responses include matched vulnerability IDs, aliases, severity ratings, affected version ranges, and fixed versions.

### Use cases

- Check if a specific version of an open source dependency has known security advisories.
- Find which minimum version fixes a vulnerability affecting your current package installation.
- List all historical security vulnerabilities recorded for a package by omitting the version parameter.
- Look up vulnerabilities linked to a specific 40-character Git commit hash for source-level dependencies.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/osv/query" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ecosystem": "npm", "name": "lodash", "version": "4.17.15"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `commit` | string | No | Full Git commit hash: vulnerabilities whose affected ranges include it (C/C++ and other source-level records). Pattern: ^[0-9a-fA-F]{40}$. |
| `cursor` | string | No | next_cursor from a previous answer for the same query (OSV.dev page token). |
| `ecosystem` | string | No | OSV ecosystem: npm, PyPI, Go, Maven, crates.io, RubyGems, NuGet, Packagist, Pub, Hex, Hackage, CRAN, GitHub Actions, or a distribution with release (Debian:12, Alpine:v3.20, Ubuntu:22.04:LTS). Case-insensitive; cargo, golang, gem and composer are accepted. Use with `name`. |
| `include_details` | boolean | No | Add each record's full Markdown description (`details`); off by default to keep answers small. |
| `name` | string | No | Package name in the ecosystem: `lodash`, `jinja2`, `golang.org/x/net`, `org.apache.logging.log4j:log4j-core` (Maven group:artifact). |
| `purl` | string | No | Package URL instead of ecosystem+name, optionally with the version: pkg:npm/lodash@4.17.15, pkg:maven/org.apache.logging.log4j/log4j-core@2.14.1. |
| `version` | string | No | Exact version to check (4.17.15). Omit to list every vulnerability recorded for the package. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Vulnerability data from OSV.dev (https://osv.dev), which aggregates the source databases named in each record's `source`. Each record remains under its sourc...",
  "count": 5,
  "next_cursor": null,
  "observed_at_ms": 1798477953457,
  "query": {
    "commit": null,
    "ecosystem": "npm",
    "name": "lodash",
    "purl": null,
    "version": "4.17.15"
  },
  "source_url": "https://api.osv.dev/v1/query",
  "vulnerable": true,
  "vulns": [
    {
      "affected": [
        {
          "ecosystem": "npm",
          "name": "lodash",
          "purl": "pkg:npm/lodash",
          "ranges": [
            {
              "events": [
                "..."
              ],
              "repo": null,
              "type": "SEMVER"
            }
          ]
        }
      ],
      "affected_scope": "queried_package",
      "aliases": [
        "CVE-2020-28500"
      ],
      "cwe_ids": [
        "CWE-1333"
      ],
      "database_severity": "MODERATE",
      "fixed_in": [
        "4.17.21"
      ],
      "id": "GHSA-29mw-wpgm-hmr9",
      "modified": "2025-09-29T21:12:31.102523Z",
      "published": "2022-01-06T20:30:46Z",
      "related": [],
      "severity": [
        {
          "score": "CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:L",
          "type": "CVSS_V3"
        }
      ],
      "source": {
        "database": "GitHub Advisory Database",
        "home_url": "https://github.com/github/advisory-database",
        "license": "CC-BY-4.0",
        "prefix": "GHSA",
        "record_url": "https://github.com/github/advisory-database/blob/main/advisories/github-reviewed/2022/01/GHSA-29mw-wpgm-hmr9/GHSA-29mw-wpgm-hmr9.json"
      },
      "summary": "Regular Expression Denial of Service (ReDoS) in lodash",
      "upstream": [],
      "url": "https://osv.dev/vulnerability/GHSA-29mw-wpgm-hmr9",
      "withdrawn": null
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of vulnerability records returned in this response page. |
| `vulnerable` | Boolean flag indicating whether any vulnerability matched the queried package or version. |
| `vulns[].id` | Unique advisory identifier assigned by the reporting database, such as a GHSA or OSV ID. |
| `vulns[].aliases[]` | Alternate identifiers for the same vulnerability, such as standard CVE IDs. |
| `vulns[].summary` | A short, one-line summary of the security vulnerability. |
| `vulns[].database_severity` | Qualitative severity rating provided by the source advisory database, such as MODERATE or HIGH. |
| `vulns[].severity[].score` | Formal vector string indicating the severity score, such as a CVSS v3.1 vector. |
| `vulns[].fixed_in[]` | Package version strings that resolve the vulnerability. |
| `vulns[].affected[].ranges[].events[]` | List of introduced and fixed version boundaries defining the vulnerable range. |
| `next_cursor` | Opaque pagination token to retrieve the next page of results, or null if no further records exist. |

### Notes

- Queries require either a combination of `ecosystem` and `name`, a standardized `purl` string, or a 40-character hexadecimal `commit` hash.
- An empty `vulns` array and `vulnerable: false` indicate that no known vulnerabilities matched the given parameters.
- Pagination is handled via `next_cursor`, which can be passed back into the `cursor` request parameter to fetch additional records.
- To retrieve the complete vulnerability advisory including Markdown descriptions, use [osv/vuln](vuln.md) or set `include_details` to true.
- Data comes from OSV.dev open source vulnerabilities and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/osv/query.json`](../../../catalog/models/osv/query.json) · Store page: https://www.sandbase.ai/model/osv/query
