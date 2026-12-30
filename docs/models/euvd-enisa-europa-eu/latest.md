# ENISA EU Vulnerability Database Latest API: pricing, parameters and code examples

`euvd-enisa-europa-eu/latest` · data API · ENISA EU Vulnerability Database · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/enisa-eu-vulnerability-database.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=euvd-enisa-europa-eu%2Flatest#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

What did ENISA just post, mark critical or mark exploited?

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=euvd-enisa-europa-eu%2Flatest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=euvd-enisa-europa-eu%2Flatest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "euvd-enisa-europa-eu/latest"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('euvd-enisa-europa-eu/latest', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("euvd-enisa-europa-eu/latest", {});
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
	result, err := c.Run(ctx, "euvd-enisa-europa-eu/latest", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/euvd-enisa-europa-eu/latest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `feed` | string |  | Which dashboard, default latest.  |

## Details

This API retrieves recent vulnerability records from the ENISA European Vulnerability Database (EUVD) dashboard feeds. It returns up to 8 records sorted newest first, including CVSS scoring, EPSS scores, exploit status, and external identifiers. Requests take an optional feed parameter to filter between general latest entries, critical issues, or active exploits.

### Use cases

- Monitor recently disclosed vulnerabilities as they are indexed by ENISA.
- Track critical security flaws that reach a CVSS score of 9.0 or higher.
- Check whether recently posted vulnerabilities have confirmed active exploitation.
- Collect European Vulnerability Database (EUVD) identifiers and their corresponding CVE mappings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/euvd-enisa-europa-eu/latest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `feed` | string | No | Which dashboard, default latest. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Source: ENISA European Vulnerability Database (EUVD), https://euvd.enisa.europa.eu. Reproduced with acknowledgement of the source as ENISA's legal notice req...",
  "count": 8,
  "feed": "latest",
  "observed_at_ms": 1798475387742,
  "results": [
    {
      "aliases": [
        "CVE-2026-153758"
      ],
      "assigner": "CERT-PL",
      "cve_ids": [
        "CVE-2026-153758"
      ],
      "cvss": {
        "base_score": 8.6,
        "vector": "CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N",
        "version": "4.0"
      },
      "description": "Invoice Ninja is vulnerable to privilege escalation in its company user update endpoint. It allows any company administrator to update the owner flag for use...",
      "enisa_uuid": "3fc8b12b-371e-3824-ba16-ebd5fab98f6c",
      "epss": 0,
      "euvd_id": "EUVD-2026-168755",
      "euvd_url": "https://euvd.enisa.europa.eu/vulnerability/EUVD-2026-168755",
      "exploited": false,
      "exploited_since": null,
      "products": [],
      "published": "2026-12-28T14:37:00",
      "references": [
        "https://cert.pl/posts/2026/12/CVE-2026-153756"
      ],
      "updated": "2026-12-28T14:37:00",
      "vendors": [
        "Invoice Ninja"
      ]
    }
  ],
  "source_url": "https://euvdservices.enisa.europa.eu/api/lastvulnerabilities"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `feed` | The active dashboard feed category queried, such as 'latest'. |
| `count` | The total number of vulnerability records returned in the response array. |
| `observed_at_ms` | Timestamp in milliseconds since the Unix epoch indicating when the feed was retrieved. |
| `results[].euvd_id` | The unique ENISA identifier assigned to the vulnerability record. |
| `results[].cve_ids[]` | List of standard Common Vulnerabilities and Exposures (CVE) identifiers associated with the record. |
| `results[].cvss.base_score` | Numeric severity rating according to the specified CVSS version, ranging from 0.0 to 10.0. |
| `results[].cvss.vector` | The formal CVSS vector string detailing individual metric components. |
| `results[].epss` | The Exploit Prediction Scoring System probability score, represented as a numeric value between 0 and 1. |
| `results[].exploited` | Boolean flag indicating whether the vulnerability is known to be exploited. |
| `results[].published` | ISO 8601 formatted date and time when the entry was published to the EUVD. |

### Notes

- Results are capped at 8 entries per request and sorted with the newest records first.
- The feed parameter defaults to 'latest' when omitted from the request.
- For detailed individual vulnerability records by ID, use [euvd-enisa-europa-eu/vulnerability](vulnerability.md), or access the broader list of actively exploited flaws via [euvd-enisa-europa-eu/exploited](exploited.md).
- Data comes from ENISA EU Vulnerability Database and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/euvd-enisa-europa-eu/latest.json`](../../../catalog/models/euvd-enisa-europa-eu/latest.json) · Store page: https://www.sandbase.ai/model/euvd-enisa-europa-eu/latest
