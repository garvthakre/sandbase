# CISA KEV AA Latest API: pricing, parameters and code examples

`cisa-kev/aa-latest` · data API · CISA · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cisa.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cisa-kev%2Faa-latest#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

What did CISA post this week or this month: the latest joint advisories or alerts, with their CVEs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cisa-kev%2Faa-latest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cisa-kev%2Faa-latest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cisa-kev/aa-latest"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cisa-kev/aa-latest', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cisa-kev/aa-latest", {});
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
	result, err := c.Run(ctx, "cisa-kev/aa-latest", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cisa-kev/aa-latest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `kind` | string |  | Default cybersecurity_advisory.  |
| `limit` | number |  | Default 5.  |

## Details

This API retrieves the latest CISA cybersecurity advisories and alerts along with extracted threat intelligence context such as CVEs, CWEs, MITRE ATT&CK technique IDs, and STIX indicator file links. It accepts optional filtering parameters to specify the advisory type and the number of records to return. Requests can be sent with an empty body to fetch the default set of recent advisories.

### Use cases

- Track recently published CISA joint cybersecurity advisories and alerts to assess emerging active threats.
- Extract associated CVEs and CWEs from new advisories to prioritize patch management across enterprise assets.
- Collect MITRE ATT&CK techniques linked to current threat campaigns to update detection rules and hunt profiles.
- Retrieve direct URLs to STIX XML and JSON packages to ingest machine-readable indicators of compromise into security platforms.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cisa-kev/aa-latest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `kind` | string | No | Default cybersecurity_advisory. |
| `limit` | number | No | Default 5. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 5,
  "kind": "cybersecurity_advisory",
  "observed_at_ms": 1797196869611,
  "results": [
    {
      "cves": [
        "CVE-2020-3259"
      ],
      "cwes": [
        "CWE-288"
      ],
      "id": "AA26-293A",
      "kind": "cybersecurity_advisory",
      "mitre_attack_techniques": [
        "T1110"
      ],
      "published": "2026-10-19T19:18:07Z",
      "stix_files": [
        {
          "format": "xml",
          "url": "https://www.cisa.gov/sites/default/files/2026-10/AA26-293A-stix.xml"
        }
      ],
      "summary": "This advisory details recent activity by the SafePay ransomware group. SafePay actors have been highly active since August 2024, targeting businesses and cri...",
      "title": "#StopRansomware: SafePay Ransomware",
      "url": "https://www.cisa.gov/news-events/cybersecurity-advisories/aa26-293a"
    }
  ],
  "source_url": "https://www.cisa.gov/cybersecurity-advisories/cybersecurity-advisories.xml"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of advisory items returned in the current response. |
| `kind` | The classification kind of the feed queried, such as cybersecurity_advisory. |
| `observed_at_ms` | Unix millisecond timestamp recording when the data feed was observed. |
| `results[].id` | The official CISA advisory or alert identifier, such as AA26-293A. |
| `results[].published` | The publication date and time formatted as an ISO 8601 UTC timestamp. |
| `results[].cves[]` | Common Vulnerabilities and Exposures identifiers referenced in the advisory. |
| `results[].mitre_attack_techniques[]` | MITRE ATT&CK technique identifiers linked to adversary behavior in the advisory. |
| `results[].stix_files[].url` | The download URL for machine-readable STIX indicator files. |
| `results[].url` | The web URL to the full published advisory page on the CISA website. |
| `source_url` | The origin RSS feed URL from which the advisory metadata was ingested. |

### Notes

- The `kind` parameter defaults to `cybersecurity_advisory`, and `limit` defaults to 5.
- Fields such as `cves`, `cwes`, and `stix_files` may be empty arrays if the published notice does not reference specific vulnerability IDs or packaged threat files.
- This endpoint does not include industrial control system alerts; for operational technology notices, use [cisa-kev/ics-latest](ics-latest.md).
- To retrieve detailed content for a single advisory ID, use [cisa-kev/aa-advisory](aa-advisory.md).
- Data comes from CISA KEV and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cisa-kev/aa-latest.json`](../../../catalog/models/cisa-kev/aa-latest.json) · Store page: https://www.sandbase.ai/model/cisa-kev/aa-latest
