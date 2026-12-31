# GovTribe Opportunity Details API: pricing, parameters and code examples

`govtribe/get-opportunity` · data API · GovTribe · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/govtribe.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=govtribe%2Fget-opportunity#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a govtribe.com/opportunity/...

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=govtribe%2Fget-opportunity#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=govtribe%2Fget-opportunity#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "govtribe/get-opportunity", "url": "https://govtribe.com/opportunity/federal-contract-opportunity/switch-push-spe7m827t1030"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('govtribe/get-opportunity', {'url': 'https://govtribe.com/opportunity/federal-contract-opportunity/switch-push-spe7m827t1030'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("govtribe/get-opportunity", {
  "url": "https://govtribe.com/opportunity/federal-contract-opportunity/switch-push-spe7m827t1030"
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
	result, err := c.Run(ctx, "govtribe/get-opportunity", sandbase.Params{
		"url": "https://govtribe.com/opportunity/federal-contract-opportunity/switch-push-spe7m827t1030",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/govtribe/get-opportunity` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | govtribe.com/opportunity/<type>/<slug> URL, or a federal contract opportunity slug.  |

## Details

This endpoint returns comprehensive metadata for a single federal contract opportunity, including its solicitation number, contracting agency, deadlines, classifications, full notice text, and attached documents. It requires either a complete GovTribe opportunity URL or an opportunity slug.

### Use cases

- Verify submission deadlines and set-aside requirements for a specific solicitation.
- Extract source URLs and attached PDF documents for local archiving or document processing.
- Parse the full notice text and classification codes to categorize incoming contract leads.
- Fetch detailed contract specifications for items discovered through the list-opportunities endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/govtribe/get-opportunity" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://govtribe.com/opportunity/federal-contract-opportunity/switch-push-spe7m827t1030"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | govtribe.com/opportunity/<type>/<slug> URL, or a federal contract opportunity slug. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "agency": {
    "details": [
      "Defense Logistics Agency, Department of Defense"
    ],
    "name": "Land and Maritime",
    "url": "https://govtribe.com/agency/federal-agency/defense-logistics-agency-land-and-maritime-13"
  },
  "facts": [
    {
      "code": null,
      "date": null,
      "details": [],
      "label": "Solicitation number",
      "links": [],
      "share": null,
      "value": "SPE7M827T1030"
    }
  ],
  "files": [
    {
      "name": "SPE7M827T1030.pdf",
      "posted": "2026-12-02",
      "type": "PDF",
      "url": "https://govtribe.com/file/government-file/spe7m827t1030-dot-pdf"
    }
  ],
  "links": [
    {
      "name": "dibbs2.bsm.dla.mil · SPE7M827T1030.pdf",
      "url": "https://dibbs2.bsm.dla.mil/Downloads/RFQ/0/SPE7M827T1030.pdf"
    }
  ],
  "naics": null,
  "notice_text": "DLA request for quotation SPE7M827T1030, issued by DLA office SPE7M8 through DIBBS. Quotes are due by 12/14/2026. Set-aside: No Set-Aside Used. Solicitation ...",
  "notice_type": "Solicitation",
  "posted": "2026-12-02",
  "psc": {
    "code": "5930",
    "name": "Switches",
    "url": "https://govtribe.com/category/psc/5930-switches"
  },
  "record_type": "Federal Contract Opportunities",
  "responses_due": "2026-12-14T23:59:59-05:00",
  "set_aside": "No set-aside",
  "similar": [
    {
      "agency": "Land and Maritime",
      "responses_due": "2027-01-04",
      "set_aside": "No set-aside",
      "title": "Switch, push",
      "url": "https://govtribe.com/opportunity/federal-contract-opportunity/switch-push-spe7m827t1359"
    }
  ],
  "solicitation_number": "SPE7M827T1030",
  "status": "Closed",
  "summary": "The Defense Logistics Agency Land and Maritime seeks quotes for one each of NSN 5930-01-554-5069, a push switch, under Request for Quotation SPE7M827T1030, w...",
  "title": "Switch, push",
  "url": "https://govtribe.com/opportunity/federal-contract-opportunity/switch-push-spe7m827t1030"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `solicitation_number` | The official solicitation or request for quotation identifier issued by the agency. |
| `agency.name` | The primary name of the office or sub-agency issuing the procurement. |
| `status` | The current lifecycle status of the opportunity, such as 'Closed' or 'Open'. |
| `responses_due` | The response submission deadline as an ISO 8601 timestamp with timezone offset. |
| `psc.code` | The four-digit Product and Service Code (PSC) classifying the required supplies or services. |
| `files[].url` | The URL to download an attached solicitation document hosted on GovTribe. |
| `links[].url` | An external URL to the original procurement notice or external government portal. |
| `similar[].url` | The GovTribe URL pointing to an opportunity with matching agency or product characteristics. |

### Notes

- The `url` parameter accepts either a full URL starting with `https://govtribe.com/opportunity/` or just the opportunity slug.
- Fields like `naics` can be `null` if the source solicitation does not specify an industry code.
- Use [govtribe/list-opportunities](list-opportunities.md) to retrieve opportunity slugs in bulk before querying this endpoint.
- Data comes from GovTribe and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/govtribe/get-opportunity.json`](../../../catalog/models/govtribe/get-opportunity.json) · Store page: https://www.sandbase.ai/model/govtribe/get-opportunity
