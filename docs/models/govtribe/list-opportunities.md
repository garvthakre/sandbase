# GovTribe List Opportunities API: pricing, parameters and code examples

`govtribe/list-opportunities` · data API · GovTribe · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/govtribe.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=govtribe%2Flist-opportunities#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Browse current federal opportunities or recent awards in an industry (NAICS), product or service category (PSC) or agency; then call get_opportunity or get_award on a row's url.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=govtribe%2Flist-opportunities#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=govtribe%2Flist-opportunities#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "govtribe/list-opportunities", "psc": "5930"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('govtribe/list-opportunities', {'psc': '5930'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("govtribe/list-opportunities", {
  "psc": "5930"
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
	result, err := c.Run(ctx, "govtribe/list-opportunities", sandbase.Params{
		"psc": "5930",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/govtribe/list-opportunities` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `psc` | string |  | Product and Service Code, e.g. 5930 or R425. Pattern: ^[A-Za-z0-9]{1,4}$.  |
| `url` | string |  | A govtribe.com/category/naics/..., /category/psc/... or /agency/... page URL.  |
| `naics` | string |  | NAICS code, 2 to 6 digits, e.g. 541511. Pattern: ^[0-9]{2,6}$.  |
| `agency` | string |  | GovTribe agency URL or slug, e.g. https://govtribe.com/agency/federal-agency/department-of-the-navy.  |

## Details

This API retrieves current federal contract opportunities and recent awards categorized by NAICS code, Product and Service Code (PSC), or federal agency. It returns summaries of active solicitations, recent award details including obligated amounts and awardees, and aggregate category totals. Requests require specifying at least one filter: an agency slug or URL, a NAICS code, a PSC code, or a direct GovTribe category URL.

### Use cases

- Track new solicitations and submission deadlines within a specific Product and Service Code (PSC).
- Monitor recent contract awards and obligated dollar values issued by a target federal agency.
- Identify active vendors winning contracts within a specific 2- to 6-digit NAICS industry code.
- Extract opportunity and award URLs to fetch full record details via downstream lookup endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/govtribe/list-opportunities" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"psc": "5930"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `agency` | string | No | GovTribe agency URL or slug, e.g. https://govtribe.com/agency/federal-agency/department-of-the-navy. |
| `naics` | string | No | NAICS code, 2 to 6 digits, e.g. 541511. Pattern: ^[0-9]{2,6}$. |
| `psc` | string | No | Product and Service Code, e.g. 5930 or R425. Pattern: ^[A-Za-z0-9]{1,4}$. |
| `url` | string | No | A govtribe.com/category/naics/..., /category/psc/... or /agency/... page URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "opportunities": [
    {
      "agency": "Land and Maritime (DLA)",
      "notice_type": "Solicitation",
      "posted": "2026-12-24",
      "responses_due": "2027-01-04",
      "solicitation_number": "SPE7M827T1435",
      "title": "Switch, toggle",
      "url": "https://govtribe.com/opportunity/federal-contract-opportunity/switch-toggle-spe7m827t1435"
    }
  ],
  "opportunities_total": 226,
  "recent_awards": [
    {
      "agency": "Western Area Power Administration",
      "awarded": "2026-12-03",
      "awardee": {
        "name": "Energy By Native American Design Corp",
        "url": "https://govtribe.com/vendors/energy-by-native-american-design-llc-dot-71ve6"
      },
      "contract_number": null,
      "obligated": "$21,779",
      "obligated_usd": 21779,
      "title": "Purchase Order 89503427PWA002400",
      "url": "https://govtribe.com/award/federal-contract-award/purchase-order-89503427pwa002400"
    }
  ],
  "recent_awards_total": 6344,
  "source": {
    "code": "5930",
    "kind": "psc",
    "name": "Switches",
    "url": "https://govtribe.com/category/psc/5930-switches"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `opportunities[].notice_type` | The classification of the contract notice, such as 'Solicitation'. |
| `opportunities[].responses_due` | The deadline for vendor responses formatted as an ISO 8601 date string (YYYY-MM-DD). |
| `opportunities[].solicitation_number` | The official identifier for the procurement, or null if not assigned. |
| `opportunities_total` | The total number of opportunities listed by GovTribe for the specified category or agency. |
| `recent_awards[].awardee.name` | The legal name of the entity that received the contract award. |
| `recent_awards[].obligated_usd` | The net amount of funding obligated to the award as an integer in US dollars. |
| `recent_awards[].contract_number` | The unique federal procurement contract identifier, or null if not applicable. |
| `recent_awards_total` | The total number of awards recorded by GovTribe under this category or agency. |
| `source.kind` | The category type matched by the input query, such as 'psc', 'naics', or 'agency'. |

### Notes

- Accepts filtering by 'naics' (2 to 6 digits), 'psc' (1 to 4 alphanumeric characters), 'agency' URL or slug, or a direct GovTribe category 'url'.
- Freeform keyword searching is not supported by this endpoint.
- You can pass URLs from 'opportunities[].url' into [govtribe/get-opportunity](get-opportunity.md) or URLs from 'recent_awards[].url' into [govtribe/get-award](get-award.md) to fetch full contract details.
- Data comes from GovTribe and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/govtribe/list-opportunities.json`](../../../catalog/models/govtribe/list-opportunities.json) · Store page: https://www.sandbase.ai/model/govtribe/list-opportunities
