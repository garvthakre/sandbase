# ENISA EU Vulnerability Database Advisory API: pricing, parameters and code examples

`euvd-enisa-europa-eu/advisory` · data API · ENISA EU Vulnerability Database · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/enisa-eu-vulnerability-database.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=euvd-enisa-europa-eu%2Fadvisory#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have an advisory id (RHSA-2025:1746, msrc_CVE-..., cisco-sa-...) or a euvd.enisa.europa.eu/advisory URL and want which vulnerabilities and products it covers, with EUVD ids.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=euvd-enisa-europa-eu%2Fadvisory#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=euvd-enisa-europa-eu%2Fadvisory#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "euvd-enisa-europa-eu/advisory", "advisory_id": "RHSA-2025:1746"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('euvd-enisa-europa-eu/advisory', {'advisory_id': 'RHSA-2025:1746'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("euvd-enisa-europa-eu/advisory", {
  "advisory_id": "RHSA-2025:1746"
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
	result, err := c.Run(ctx, "euvd-enisa-europa-eu/advisory", sandbase.Params{
		"advisory_id": "RHSA-2025:1746",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/euvd-enisa-europa-eu/advisory` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A https://euvd.enisa.europa.eu/advisory/<id> URL. Mutually exclusive with advisory_id. Pattern: ^https?://.  |
| `advisory_id` | string |  | Advisory id exactly as the vendor or EUVD writes it, e.g. RHSA-2025:1746, msrc_CVE-2025-21298 or cisco-sa-ata19x-multi-RDTEqRsy. Give advisory_id or url.  |

## Details

This API retrieves vendor and CSIRT security advisory records indexed by the ENISA European Vulnerability Database (EUVD). It returns advisory metadata, lists of affected products, linked CVE identifiers, and matched EUVD vulnerability records with CVSS and EPSS scores. Requests require either a vendor advisory identifier or a direct EUVD advisory URL.

### Use cases

- Map vendor security advisories like Red Hat RHSAs or Cisco SAs to corresponding EUVD and CVE records.
- Enumerate all specific package versions and operating systems impacted by a security advisory.
- Evaluate exploit risk across an advisory's resolved flaws using ENISA-indexed CVSS metrics and EPSS percentiles.
- Extract upstream vendor CSAF references and errata links for automated patch tracking.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/euvd-enisa-europa-eu/advisory" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"advisory_id": "RHSA-2025:1746"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `advisory_id` | string | No | Advisory id exactly as the vendor or EUVD writes it, e.g. RHSA-2025:1746, msrc_CVE-2025-21298 or cisco-sa-ata19x-multi-RDTEqRsy. Give advisory_id or url. |
| `url` | string | No | A https://euvd.enisa.europa.eu/advisory/<id> URL. Mutually exclusive with advisory_id. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "advisory": {
    "advisory_id": "RHSA-2025:1746",
    "aliases": [
      "CVE-2020-8840"
    ],
    "cve_ids": [
      "CVE-2020-8840"
    ],
    "cvss": null,
    "product_count": 38,
    "products": [
      {
        "product": "eap7-apache-cxf-services-0:3.1.16-4.redhat_00003.1.ep7.el7.noarch",
        "vendor": "Red Hat"
      }
    ],
    "published": "2025-02-24T00:08:27",
    "references": [
      "https://access.redhat.com/errata/RHSA-2025:1746"
    ],
    "source": "csaf_redhat",
    "summary": "A security update is now available for Red Hat JBoss Enterprise Application Platform 7.1 for Red Hat Enterprise Linux 7.\n\nRed Hat Product Security has rated ...",
    "title": "Red Hat Security Advisory: Red Hat JBoss Enterprise Application Platform 7.1.9 on RHEL 7 security update",
    "updated": "2026-12-18T15:57:56",
    "vulnerabilities": [
      {
        "cve_ids": [
          "CVE-2021-44228"
        ],
        "cvss": {
          "base_score": 10,
          "vector": "CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H",
          "version": "3.1"
        },
        "description": "Apache Log4j2 2.0-beta9 through 2.15.0 (excluding security releases 2.12.2, 2.12.3, and 2.3.1) JNDI features used in configuration, log messages, and paramet...",
        "epss": 100,
        "euvd_id": "EUVD-2021-34768",
        "euvd_url": "https://euvd.enisa.europa.eu/vulnerability/EUVD-2021-34768",
        "published": "2021-12-10T00:00:00",
        "updated": "2025-10-21T23:25:23"
      }
    ]
  },
  "attribution": "Source: ENISA European Vulnerability Database (EUVD), https://euvd.enisa.europa.eu. Reproduced with acknowledgement of the source as ENISA's legal notice req...",
  "observed_at_ms": 1798478091451,
  "source_url": "https://euvdservices.enisa.europa.eu/api/advisory?id=RHSA-2025%3A1746"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `advisory.advisory_id` | The unique advisory identifier assigned by the vendor or EUVD (e.g., RHSA-2025:1746). |
| `advisory.title` | The full title of the security advisory as provided by the issuing vendor. |
| `advisory.published` | The ISO 8601 timestamp indicating when the advisory was originally published. |
| `advisory.products[].product` | The name, package string, or description of a specific software product affected by the advisory. |
| `advisory.references[]` | A URL pointing to external vendor documentation, errata bulletins, or CSAF JSON data. |
| `advisory.vulnerabilities[].euvd_id` | The European Vulnerability Database identifier for an associated vulnerability (e.g., EUVD-2021-34768). |
| `advisory.vulnerabilities[].cvss.base_score` | The numeric CVSS severity score on a scale from 0.0 to 10.0. |
| `advisory.vulnerabilities[].epss` | The Exploit Prediction Scoring System probability score represented as a percentage between 0 and 100. |
| `advisory.vulnerabilities[].cve_ids[]` | Standard Common Vulnerabilities and Exposures (CVE) identifiers associated with the specific EUVD record. |

### Notes

- Requests must supply either `advisory_id` or `url`; these two parameters are mutually exclusive.
- The `url` parameter must be a full link matching the `^https?://` pattern pointing to a `euvd.enisa.europa.eu/advisory/` path.
- To look up detailed information on a single vulnerability identifier returned in the results, use the [euvd-enisa-europa-eu/vulnerability](vulnerability.md) API.
- Data comes from ENISA EU Vulnerability Database and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/euvd-enisa-europa-eu/advisory.json`](../../../catalog/models/euvd-enisa-europa-eu/advisory.json) · Store page: https://www.sandbase.ai/model/euvd-enisa-europa-eu/advisory
