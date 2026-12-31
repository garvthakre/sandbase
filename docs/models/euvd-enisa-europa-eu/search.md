# ENISA EU Vulnerability Database Record Search API: pricing, parameters and code examples

`euvd-enisa-europa-eu/search` · data API · ENISA EU Vulnerability Database · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/enisa-eu-vulnerability-database.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=euvd-enisa-europa-eu%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find EUVD records for a product or vendor, list exploited or high-EPSS vulnerabilities, or find what an EU CSIRT (assigner CERT-PL, INCIBE, CIRCL...) published in a window.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=euvd-enisa-europa-eu%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=euvd-enisa-europa-eu%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "euvd-enisa-europa-eu/search"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('euvd-enisa-europa-eu/search', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("euvd-enisa-europa-eu/search", {});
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
	result, err := c.Run(ctx, "euvd-enisa-europa-eu/search", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/euvd-enisa-europa-eu/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `text` | string |  | Keywords across description, EUVD id, aliases, product and vendor names.  |
| `cursor` | string |  | next_cursor from the previous page.  |
| `vendor` | string |  | One vendor name; every word must appear, the last word also matches longer words.  |
| `product` | string |  | One product name, matched like vendor (Win finds Windows).  |
| `advisory` | string |  | An advisory id, matched like vendor.  |
| `assigner` | string |  | Comma-separated assigners, e.g. mitre or CERT-PL,INCIBE.  |
| `cvss_max` | number |  | Cvss max.  |
| `cvss_min` | number |  | Cvss min.  |
| `epss_max` | number |  | Epss max.  |
| `epss_min` | number |  | EPSS lower bound in percent.  |
| `exploited` | boolean |  | true: only exploited records; false: only non-exploited.  |
| `page_size` | number |  | Records per page, default 20.  |
| `updated_to` | string |  | YYYY-MM-DD Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `kev_added_to` | string |  | YYYY-MM-DD Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `published_to` | string |  | YYYY-MM-DD Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `updated_from` | string |  | YYYY-MM-DD Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `kev_added_from` | string |  | Date added to a KEV catalogue, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `published_from` | string |  | YYYY-MM-DD Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API queries ENISA's European Vulnerability Database (EUVD) and returns vulnerability records containing EUVD IDs, aliases, severity metrics, and affected products. It accepts filter parameters including full-text keywords, vendor and product names, assigner organizations, CVSS or EPSS score ranges, and date boundaries.

### Use cases

- Find all vulnerabilities affecting a specific software vendor or product name.
- Identify vulnerabilities that are actively marked as exploited in the EU KEV catalogue.
- Monitor recent vulnerability disclosures published by European national CSIRTs like CERT-PL or INCIBE.
- Filter for high-risk vulnerabilities using custom CVSS base score or EPSS probability thresholds.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/euvd-enisa-europa-eu/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `advisory` | string | No | An advisory id, matched like vendor. |
| `assigner` | string | No | Comma-separated assigners, e.g. mitre or CERT-PL,INCIBE. |
| `cursor` | string | No | next_cursor from the previous page. |
| `cvss_max` | number | No | Cvss max. |
| `cvss_min` | number | No | Cvss min. |
| `epss_max` | number | No | Epss max. |
| `epss_min` | number | No | EPSS lower bound in percent. |
| `exploited` | boolean | No | true: only exploited records; false: only non-exploited. |
| `kev_added_from` | string | No | Date added to a KEV catalogue, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `kev_added_to` | string | No | YYYY-MM-DD Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `page_size` | number | No | Records per page, default 20. |
| `product` | string | No | One product name, matched like vendor (Win finds Windows). |
| `published_from` | string | No | YYYY-MM-DD Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `published_to` | string | No | YYYY-MM-DD Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `text` | string | No | Keywords across description, EUVD id, aliases, product and vendor names. |
| `updated_from` | string | No | YYYY-MM-DD Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `updated_to` | string | No | YYYY-MM-DD Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `vendor` | string | No | One vendor name; every word must appear, the last word also matches longer words. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Source: ENISA European Vulnerability Database (EUVD), https://euvd.enisa.europa.eu. Reproduced with acknowledgement of the source as ENISA's legal notice req...",
  "count": 20,
  "next_cursor": "1",
  "observed_at_ms": 1798475387882,
  "page": 0,
  "results": [
    {
      "aliases": [
        "CVE-2026-159504"
      ],
      "assigner": "VulnCheck",
      "cve_ids": [
        "CVE-2026-159504"
      ],
      "cvss": {
        "base_score": 6.8,
        "vector": "CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N",
        "version": "4.0"
      },
      "description": "SQLite before 3.55.0 built with FTS5 contains an out-of-bounds read vulnerability that allows attackers able to execute SQL to read past position-list bounds...",
      "enisa_uuid": "c9a223bf-15ba-3df9-aad6-55b8d71351df",
      "epss": 0.2,
      "euvd_id": "EUVD-2026-166762",
      "euvd_url": "https://euvd.enisa.europa.eu/vulnerability/EUVD-2026-166762",
      "exploited": false,
      "exploited_since": null,
      "products": [
        {
          "product": "SQLite",
          "vendor": "SQLite",
          "versions": "0 <3.55.0"
        }
      ],
      "published": "2026-12-24T15:46:33",
      "references": [
        "https://sqlite.org/bugs/forumpost/af308aeff6"
      ],
      "updated": "2026-12-28T15:31:16",
      "vendors": [
        "SQLite"
      ]
    }
  ],
  "source_url": "https://euvdservices.enisa.europa.eu/api/search?page=0&size=20",
  "total": 452853
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | The total number of vulnerability records matching the query parameters. |
| `next_cursor` | Pagination cursor string to provide in the cursor parameter for fetching the next page of results. |
| `results[].euvd_id` | The unique ENISA European Vulnerability Database identifier (e.g., EUVD-2026-166762). |
| `results[].aliases[]` | Cross-referenced public vulnerability identifiers, such as CVE IDs and GitHub Security Advisory (GHSA) IDs. |
| `results[].assigner` | The organization or CVE Numbering Authority (CNA) that assigned the vulnerability report. |
| `results[].cvss.base_score` | The numerical CVSS severity score evaluated by ENISA, on a scale from 0.0 to 10.0. |
| `results[].epss` | The Exploit Prediction Scoring System probability value, expressed as a percentage. |
| `results[].exploited` | Boolean flag indicating whether the vulnerability is known to be actively exploited. |
| `results[].products[].versions` | Text describing the affected software version ranges or specific patch versions. |

### Notes

- All date filter parameters (`published_from`, `published_to`, `updated_from`, `updated_to`, `kev_added_from`, and `kev_added_to`) require the `YYYY-MM-DD` format.
- Pagination is handled via the `next_cursor` string returned in the response, along with the `page_size` parameter which defaults to 20.
- If you only need entries with confirmed exploitation activity, you can also query the specialized [euvd-enisa-europa-eu/exploited](exploited.md) endpoint.
- Data comes from ENISA EU Vulnerability Database and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/euvd-enisa-europa-eu/search.json`](../../../catalog/models/euvd-enisa-europa-eu/search.json) · Store page: https://www.sandbase.ai/model/euvd-enisa-europa-eu/search
