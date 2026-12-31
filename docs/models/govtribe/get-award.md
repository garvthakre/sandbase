# GovTribe Award Details API: pricing, parameters and code examples

`govtribe/get-award` · data API · GovTribe · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/govtribe.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=govtribe%2Fget-award#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a govtribe.com/award/...

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=govtribe%2Fget-award#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=govtribe%2Fget-award#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "govtribe/get-award", "url": "https://govtribe.com/award/federal-idv-award/indefinite-delivery-contract-spe2dp17d0012"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('govtribe/get-award', {'url': 'https://govtribe.com/award/federal-idv-award/indefinite-delivery-contract-spe2dp17d0012'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("govtribe/get-award", {
  "url": "https://govtribe.com/award/federal-idv-award/indefinite-delivery-contract-spe2dp17d0012"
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
	result, err := c.Run(ctx, "govtribe/get-award", sandbase.Params{
		"url": "https://govtribe.com/award/federal-idv-award/indefinite-delivery-contract-spe2dp17d0012",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/govtribe/get-award` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | govtribe.com/award/<type>/<slug> URL, or a federal contract award slug.  |

## Details

The GovTribe Get Award API retrieves detailed records for a single federal contract award or Indefinite Delivery Vehicle (IDV). It accepts either a full GovTribe award URL or a specific award slug. The response provides contract identifiers, awardee information, agency details, industry codes, key facts, and summarized metrics.

### Use cases

- Look up contract metadata and awardee UEI details discovered via the [govtribe/list-opportunities](list-opportunities.md) endpoint.
- Verify the awarding agency, set-aside type, and industry classification codes for a federal procurement award.
- Extract ceiling values, total obligations, and active status for federal IDV vehicles.
- Retrieve pre-generated Q&A summaries describing contract timelines, total orders placed, and vendor relationships.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/govtribe/get-award" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://govtribe.com/award/federal-idv-award/indefinite-delivery-contract-spe2dp17d0012"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | govtribe.com/award/<type>/<slug> URL, or a federal contract award slug. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "awarded": "2017-09-20",
  "awardee": {
    "details": [
      "UEI FA38CTVQM319"
    ],
    "name": "Canadian Commercial Corporation",
    "url": "https://govtribe.com/vendors/canadian-commercial-corporation-98247"
  },
  "awarding_agency": {
    "details": [
      "Troop Support, Department of Defense"
    ],
    "name": "Medical Supply Chain",
    "url": "https://govtribe.com/agency/federal-agency/defense-logistics-agency-troop-support-medical"
  },
  "contract_number": "SPE2DP17D0012",
  "facts": [
    {
      "code": null,
      "date": null,
      "details": [],
      "label": "Contract number",
      "links": [],
      "share": null,
      "value": "SPE2DP17D0012"
    }
  ],
  "naics": {
    "code": "325412",
    "name": "Pharmaceutical Preparation Manufacturing",
    "url": "https://govtribe.com/category/naics/325412-pharmaceutical-preparation-manufacturing"
  },
  "obligated": null,
  "obligated_usd": null,
  "parents": [],
  "psc": {
    "code": "B506",
    "name": "Special Studies/Analysis- Data (Other Than Scientific)",
    "url": "https://govtribe.com/category/psc/b506-data-analyses-other-than-scientific"
  },
  "quick_answers": [
    {
      "answer": "SPE2DP17D0012 was awarded to Canadian Commercial Corporation by Medical Supply Chain (Troop Support) on September 20, 2017.",
      "question": "Who was awarded contract SPE2DP17D0012?"
    }
  ],
  "record_type": "Federal Contract IDV Awards",
  "set_aside": "No set-aside",
  "status": "Ended",
  "summary": null,
  "title": "Data analyses (other than SCI",
  "url": "https://govtribe.com/award/federal-idv-award/indefinite-delivery-contract-spe2dp17d0012"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `contract_number` | The official identifier or procurement instrument identifier (PIID) for the federal contract award. |
| `awarded` | The date the contract was officially awarded, formatted as YYYY-MM-DD. |
| `awardee.name` | The primary legal business name of the vendor receiving the award. |
| `awardee.details[]` | Supplemental vendor identifiers and ownership details, such as the Unique Entity Identifier (UEI) and parent entity. |
| `awarding_agency.name` | The name of the specific agency office or command issuing the contract award. |
| `naics.code` | The six-digit North American Industry Classification System numerical code representing the industry category. |
| `psc.code` | The four-character Product and Service Code classification for the work performed. |
| `facts[].value` | A structured text summary string describing a specific contract fact or attribute. |
| `quick_answers[].answer` | A generated natural-language explanation addressing a specific award inquiry, such as value or total orders. |
| `status` | The current lifecycle state of the contract, such as 'Ended' or active. |

### Notes

- The input url parameter accepts either a complete URL starting with 'https://govtribe.com/award/' or a direct award slug.
- Financial fields such as obligated and obligated_usd can return null for parent IDVs, with order totals summarized in quick_answers instead.
- Award URLs and slugs can be acquired from the recent_awards array returned by [GovTribe List Opportunities](list-opportunities.md).
- Data comes from GovTribe and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/govtribe/get-award.json`](../../../catalog/models/govtribe/get-award.json) · Store page: https://www.sandbase.ai/model/govtribe/get-award
