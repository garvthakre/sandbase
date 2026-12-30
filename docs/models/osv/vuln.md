# OSV.dev open source vulnerabilities Vuln API: pricing, parameters and code examples

`osv/vuln` · data API · OSV.dev open source vulnerabilities · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/osv-dev-open-source-vulnerabilities.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=osv%2Fvuln#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Details of one vulnerability id from query or query_batch, or a CVE/GHSA someone mentions.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=osv%2Fvuln#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=osv%2Fvuln#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "osv/vuln", "id": "GHSA-29mw-wpgm-hmr9"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('osv/vuln', {'id': 'GHSA-29mw-wpgm-hmr9'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("osv/vuln", {
  "id": "GHSA-29mw-wpgm-hmr9"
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
	result, err := c.Run(ctx, "osv/vuln", sandbase.Params{
		"id": "GHSA-29mw-wpgm-hmr9",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/osv/vuln` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string |  | OSV id, e.g. GHSA-29mw-wpgm-hmr9, CVE-2021-44228, PYSEC-2021-19, GO-2022-0969, RUSTSEC-2021-0003, DEBIAN-CVE-2023-5678. GHSA and CVE ids are case-normalized.  |
| `url` | string |  | Pasted https://osv.dev/vulnerability/<id> URL instead of `id`.  |

## Details

This API retrieves a full Open Source Vulnerability (OSV) record using an advisory identifier or an OSV webpage URL. It returns comprehensive advisory details, including affected packages, version ranges, severity metrics, aliases, and upstream source database information. It requires either an OSV-compatible ID such as a GHSA or CVE, or a direct vulnerability URL.

### Use cases

- Inspect the remediation versions and affected version ranges for an advisory found via [osv/query](query.md).
- Look up specific details and CVSS scores for a CVE or GHSA identifier discovered during a security review.
- Map cross-database identifier aliases between upstream CVEs and ecosystem-specific advisories.
- Parse automated advisory data from a pasted osv.dev vulnerability URL.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/osv/vuln" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "GHSA-29mw-wpgm-hmr9"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | No | OSV id, e.g. GHSA-29mw-wpgm-hmr9, CVE-2021-44228, PYSEC-2021-19, GO-2022-0969, RUSTSEC-2021-0003, DEBIAN-CVE-2023-5678. GHSA and CVE ids are case-normalized. |
| `url` | string | No | Pasted https://osv.dev/vulnerability/<id> URL instead of `id`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Vulnerability data from OSV.dev (https://osv.dev), which aggregates the source databases named in each record's `source`. Each record remains under its sourc...",
  "id": "GHSA-29mw-wpgm-hmr9",
  "observed_at_ms": 1798477957416,
  "source": {
    "database": "GitHub Advisory Database",
    "home_url": "https://github.com/github/advisory-database",
    "license": "CC-BY-4.0",
    "prefix": "GHSA",
    "record_url": "https://github.com/github/advisory-database/blob/main/advisories/github-reviewed/2022/01/GHSA-29mw-wpgm-hmr9/GHSA-29mw-wpgm-hmr9.json"
  },
  "source_url": "https://api.osv.dev/v1/vulns/GHSA-29mw-wpgm-hmr9",
  "url": "https://osv.dev/vulnerability/GHSA-29mw-wpgm-hmr9",
  "vuln": {
    "affected": [
      {
        "database_specific": {
          "source": "https://github.com/github/advisory-database/blob/main/advisories/github-reviewed/2022/01/GHSA-29mw-wpgm-hmr9/GHSA-29mw-wpgm-hmr9.json"
        },
        "package": {
          "ecosystem": "npm",
          "name": "lodash",
          "purl": "pkg:npm/lodash"
        },
        "ranges": [
          {
            "events": [
              {
                "introduced": "4.0.0"
              }
            ],
            "type": "SEMVER"
          }
        ]
      }
    ],
    "aliases": [
      "CVE-2020-28500"
    ],
    "database_specific": {
      "cwe_ids": [
        "CWE-1333"
      ],
      "github_reviewed": true,
      "github_reviewed_at": "2021-03-19T22:45:28Z",
      "nvd_published_at": "2021-02-15T11:15:00Z",
      "severity": "MODERATE"
    },
    "details": "All versions of package lodash prior to 4.17.21 are vulnerable to Regular Expression Denial of Service (ReDoS) via the `toNumber`, `trim` and `trimEnd` funct...",
    "id": "GHSA-29mw-wpgm-hmr9",
    "modified": "2025-09-29T21:12:31.102523Z",
    "published": "2022-01-06T20:30:46Z",
    "references": [
      {
        "type": "ADVISORY",
        "url": "https://nvd.nist.gov/vuln/detail/CVE-2020-28500"
      }
    ],
    "schema_version": "1.9.0",
    "severity": [
      {
        "score": "CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:L",
        "type": "CVSS_V3"
      }
    ],
    "summary": "Regular Expression Denial of Service (ReDoS) in lodash"
  },
  "withdrawn": false
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The primary advisory identifier for the record, such as a GHSA or CVE identifier. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the record was observed. |
| `source.database` | The name of the upstream advisory database where this record originates. |
| `source.license` | The license identifier governing the data provided by the upstream advisory database. |
| `vuln.aliases[]` | Alternate identifiers assigned to this same vulnerability across different databases, such as equivalent CVE codes. |
| `vuln.affected[].package.purl` | The Package URL (PURL) identifying the affected software package and its ecosystem. |
| `vuln.affected[].ranges[].events[]` | Version boundary events denoting when a vulnerability was introduced, fixed, or last affected. |
| `vuln.severity[].score` | The vulnerability severity scoring string, such as a CVSS v3 vector. |
| `vuln.references[].url` | External web link pointing to advisories, pull requests, or issue trackers related to the report. |
| `withdrawn` | Boolean flag indicating whether the advisory has been officially withdrawn. |

### Notes

- Pass either `id` (such as a GHSA, CVE, PYSEC, or GO identifier) or a full `url` pointing to an osv.dev vulnerability page.
- GHSA and CVE values passed in `id` are case-normalized by the service.
- If you only have a package name and version rather than an advisory identifier, search using [osv/query](query.md) first.
- Data comes from OSV.dev open source vulnerabilities and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/osv/vuln.json`](../../../catalog/models/osv/vuln.json) · Store page: https://www.sandbase.ai/model/osv/vuln
