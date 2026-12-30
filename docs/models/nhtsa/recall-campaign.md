# NHTSA Recall Campaign API: pricing, parameters and code examples

`nhtsa/recall-campaign` · data API · NHTSA · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nhtsa.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nhtsa%2Frecall-campaign#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look up recall campaign details by campaign number to get safety consequences, remedy instructions, affected vehicle models, and PDF filing links.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nhtsa%2Frecall-campaign#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nhtsa%2Frecall-campaign#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nhtsa/recall-campaign", "nhtsa_campaign_number": "23V865000"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nhtsa/recall-campaign', {'nhtsa_campaign_number': '23V865000'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nhtsa/recall-campaign", {
  "nhtsa_campaign_number": "23V865000"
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
	result, err := c.Run(ctx, "nhtsa/recall-campaign", sandbase.Params{
		"nhtsa_campaign_number": "23V865000",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nhtsa/recall-campaign` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `nhtsa_campaign_number` | string | yes | NHTSA campaign number such as 23V865000. Pattern: ^[0-9]{2}[A-Za-z][0-9]{6}$.  |

## Details

This API retrieves detailed information for a single NHTSA recall campaign using its unique campaign number. It returns full recall descriptions, safety consequences, remedy instructions, every affected vehicle year, make, and model, and links to public PDF filings.

### Use cases

- Downloading official recall filings such as defect notices, manufacturer letters, and remedy instructions.
- Checking if a specific year, make, and model combination is included in a broader recall campaign.
- Evaluating fleet risk by tracking potential units affected and critical flags like park-outside advisories.
- Populating customer-facing vehicle management portals with official remedy actions and manufacturer campaign codes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nhtsa/recall-campaign" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"nhtsa_campaign_number": "23V865000"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `nhtsa_campaign_number` | string | Yes | NHTSA campaign number such as 23V865000. Pattern: ^[0-9]{2}[A-Za-z][0-9]{6}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "associated_documents": [
    {
      "file_name": "RCAK-23V865-8826.pdf",
      "file_size": 698387,
      "id": 671145,
      "load_date": "2023-12-27T13:00:13Z",
      "mime_type": "application/pdf",
      "summary": "Recall Acknowledgement",
      "url": "https://static.nhtsa.gov/odi/rcl/2023/RCAK-23V865-8826.pdf"
    }
  ],
  "associated_documents_count": 49,
  "associated_products": [
    {
      "make": "LEXUS",
      "manufacturer": "Toyota Motor Corporation",
      "model": "RX HYBRID",
      "model_year": "2021",
      "type": "Vehicle"
    }
  ],
  "associated_products_count": 30,
  "components": [
    "AIR BAGS"
  ],
  "consequence": "An air bag that does not deploy during a crash increases the risk of injury.",
  "manufacturer": "Toyota Motor Engineering & Manufacturing",
  "mfr_campaign_number": "23TA15, 23LA03",
  "nhtsa_campaign_number": "23V865000",
  "notes": "Owners may also contact the National Highway Traffic Safety Administration Vehicle Safety Hotline at 1-888-327-4236 (TTY 1-800-424-9153), or go to www.nhtsa....",
  "observed_at_ms": 1798437495594,
  "over_the_air_update": false,
  "park_it": false,
  "park_outside": false,
  "potential_units_affected": 999901,
  "remedy": "Dealers will inspect and replace the sensor as necessary, free of charge.  Interim letters notifying owners of the safety risk were mailed in February 2024. ...",
  "report_received_date": "2023-12-20",
  "subject": "OCS Sensors May Short Circuit",
  "summary": "Toyota Motor Engineering & Manufacturing (Toyota) is recalling certain 2020-2021 Avalon, Avalon Hybrid, Corolla, Highlander, Highlander Hybrid, RAV4, RAV4 Hy...",
  "url": "https://www.nhtsa.gov/recalls?nhtsaId=23V865000"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `nhtsa_campaign_number` | The standard 9-character NHTSA identifier assigned to the safety recall campaign. |
| `potential_units_affected` | The total estimated number of vehicles or equipment items impacted by this recall. |
| `components[]` | Automotive systems or component categories implicated in the safety defect. |
| `consequence` | A description of the safety hazard, malfunction, or injury risk caused by the defect. |
| `remedy` | The manufacturer's planned corrective repair procedure and notification schedule for owners and dealers. |
| `park_outside` | Boolean indicating whether the manufacturer or NHTSA advises owners to park the vehicle outdoors due to fire hazard. |
| `associated_products[].model_year` | Four-digit vehicle model year for an affected product. |
| `associated_products[].model` | Specific vehicle model name affected by the recall. |
| `associated_documents[].url` | Direct HTTPS link to the publicly accessible PDF file hosted on static.nhtsa.gov. |
| `associated_documents[].summary` | Category or title of the document, such as 'Defect Notice 573 Report' or 'Recall Acknowledgement'. |

### Notes

- The `nhtsa_campaign_number` parameter must be a 9-character string matching the pattern `^[0-9]{2}[A-Za-z][0-9]{6}$`.
- To look up campaign numbers by vehicle year, make, and model, query the [nhtsa/vehicle-recalls](vehicle-recalls.md) endpoint first.
- Document links in `associated_documents[].url` point to public static PDF files and can be accessed without additional authentication.
- Data comes from NHTSA and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nhtsa/recall-campaign.json`](../../../catalog/models/nhtsa/recall-campaign.json) · Store page: https://www.sandbase.ai/model/nhtsa/recall-campaign
