# CVE Program CVE Services CNA Directory API: pricing, parameters and code examples

`cve/cna-lookup` · data API · CVE Program CVE Services · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cve-program-cve-services.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cve%2Fcna-lookup#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You need who issues CVEs for a vendor or project, where to report a vulnerability, or what a record's assigner_short_name stands for.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cve%2Fcna-lookup#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cve%2Fcna-lookup#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cve/cna-lookup", "short_name": "jenkins"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cve/cna-lookup', {'short_name': 'jenkins'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cve/cna-lookup", {
  "short_name": "jenkins"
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
	result, err := c.Run(ctx, "cve/cna-lookup", sandbase.Params{
		"short_name": "jenkins",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cve/cna-lookup` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A https://www.cve.org/PartnerInformation/ListofPartners/partner/<short name> URL. Pattern: ^https?://.  |
| `limit` | number |  | Results, default 10.  |
| `query` | string |  | Words that must all appear in the CNA short name, organization name or scope, e.g. jenkins or 'red hat'.  |
| `country` | string |  | Country as cve.org writes it (USA, China, Germany ...).  |
| `short_name` | string |  | Exact CNA short name (case-insensitive), e.g. apache or a record's assigner_short_name. Unknown names are not_found.  |

## Details

This API looks up CVE Numbering Authority (CNA) partner details maintained by the CVE Program, including assigned scopes, contact emails, disclosure policies, and organizational hierarchy. It accepts search parameters such as exact short names, free-text query strings, countries, or direct cve.org partner profile URLs.

### Use cases

- Identify the authorized CNA and vulnerability reporting email for an open-source project or commercial vendor.
- Resolve the `assigner_short_name` found on a vulnerability record from [cve/cve-record](cve-record.md) to the full organization name and scope.
- Audit which security advisories and vulnerability disclosure policies are associated with a specific partner.
- List all registered CVE Numbering Authorities operating within a specific country.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cve/cna-lookup" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"short_name": "jenkins"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | Country as cve.org writes it (USA, China, Germany ...). |
| `limit` | number | No | Results, default 10. |
| `query` | string | No | Words that must all appear in the CNA short name, organization name or scope, e.g. jenkins or 'red hat'. |
| `short_name` | string | No | Exact CNA short name (case-insensitive), e.g. apache or a record's assigner_short_name. Unknown names are not_found. |
| `url` | string | No | A https://www.cve.org/PartnerInformation/ListofPartners/partner/<short name> URL. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "cnas": [
    {
      "advisory_urls": [
        "https://jenkins.io/security/advisories/"
      ],
      "cna_id": "CNA-2018-0015",
      "contact_urls": [],
      "country": "USA",
      "cve_org_url": "https://www.cve.org/PartnerInformation/ListofPartners/partner/jenkins",
      "disclosure_policy_urls": [
        "https://jenkins.io/security/"
      ],
      "emails": [
        "jenkinsci-cert@googlegroups.com"
      ],
      "is_root": false,
      "organization_name": "Jenkins Project",
      "roles": [
        "CNA"
      ],
      "root_short_name": null,
      "scope": "Jenkins and Jenkins plugins distributed by the Jenkins Project (listed on plugins.jenkins.io) only.",
      "short_name": "jenkins",
      "tlr_short_name": "mitre",
      "types": [
        "Open Source"
      ]
    }
  ],
  "notice": "Copyright © 1999-2026, The MITRE Corporation. CVE is a trademark and the CVE logo is a registered trademark of The MITRE Corporation. CVE Usage: MITRE hereby...",
  "observed_at_ms": 1798477974320,
  "source_url": "https://raw.githubusercontent.com/CVEProject/cve-website/dev/src/assets/data/CNAsList.json",
  "total": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `cnas[].short_name` | The unique short identifier for the CNA, matching the assigner short name used in CVE records. |
| `cnas[].organization_name` | The full legal or operational name of the organization designated as a CNA. |
| `cnas[].scope` | A plain-text description defining the specific vendors, products, or software repositories the CNA is authorized to assign CVEs for. |
| `cnas[].emails[]` | Contact email addresses used for reporting vulnerabilities or reaching the CNA security team. |
| `cnas[].disclosure_policy_urls[]` | Web links to the organization's published vulnerability disclosure and handling policies. |
| `cnas[].advisory_urls[]` | Web links pointing to the organization's public security advisory feed or portal. |
| `cnas[].tlr_short_name` | The short name of the Top-Level Root authority governing this CNA, such as 'mitre' or 'cisa'. |
| `total` | The total number of CNA records returned that match the search criteria. |

### Notes

- Searches using `query` require all provided words to match within the CNA short name, organization name, or scope description.
- The `short_name` parameter performs a case-insensitive exact match; unrecognized short names result in an error or empty result set.
- Result set sizes are controlled via `limit`, which defaults to 10 entries per request.
- Use [cve/cve-record](cve-record.md) to look up individual vulnerability entries referencing these CNA short names.
- Data comes from CVE Program CVE Services and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cve/cna-lookup.json`](../../../catalog/models/cve/cna-lookup.json) · Store page: https://www.sandbase.ai/model/cve/cna-lookup
