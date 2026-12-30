# Dominican Republic DGCP Search Offers API: pricing, parameters and code examples

`datosabiertos-dgcp-gob-do/search-offers` · data API · Dominican Republic DGCP · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dominican-republic-dgcp.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=datosabiertos-dgcp-gob-do%2Fsearch-offers#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Use to see which suppliers bid on a tender, their quoted amounts, and bid evaluation status.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=datosabiertos-dgcp-gob-do%2Fsearch-offers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=datosabiertos-dgcp-gob-do%2Fsearch-offers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "datosabiertos-dgcp-gob-do/search-offers"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('datosabiertos-dgcp-gob-do/search-offers', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("datosabiertos-dgcp-gob-do/search-offers", {});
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
	result, err := c.Run(ctx, "datosabiertos-dgcp-gob-do/search-offers", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/datosabiertos-dgcp-gob-do/search-offers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `limit` | number |  | Limit.  |
| `process_code` | string |  | DGCP process code (e.g. HFMG-DAF-CD-2026-0387).  |
| `supplier_rpe` | number |  | Numeric supplier RPE identifier.  |
| `buying_unit_code` | number |  | Numeric buying unit code.  |

## Details

This API searches supplier bids and offers submitted to public procurement tenders in the Dominican Republic. It accepts optional filters including the procurement process code, numeric buying unit code, supplier RPE number, and pagination parameters. The response returns matching bid records with submitted values, submission timestamps, and evaluation statuses.

### Use cases

- Check all vendor bids and quoted amounts submitted for a specific tender process.
- Track the bidding history, offer volumes, and submission activity of a specific supplier using their RPE.
- Monitor bid evaluation progress and status across tenders issued by a specific government buying unit.
- Compare digital versus physical submission formats across public procurement proposals.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/datosabiertos-dgcp-gob-do/search-offers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `buying_unit_code` | number | No | Numeric buying unit code. |
| `limit` | number | No | Limit. |
| `page` | number | No | Page. |
| `process_code` | string | No | DGCP process code (e.g. HFMG-DAF-CD-2026-0387). |
| `supplier_rpe` | number | No | Numeric supplier RPE identifier. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "has_next": true,
  "limit": 20,
  "next_page": 2,
  "page": 1,
  "pages": 77074,
  "records": [
    {
      "buying_unit": "Ministerio de Educación",
      "buying_unit_code": 237,
      "created_at": "2026-12-24T12:37:06.59Z",
      "evaluated_at": null,
      "evaluation_status": "Pendiente",
      "offer_id": "DO1.RPL.5962914",
      "offer_name": "MINERD-0531",
      "offer_status": "Cargada",
      "offer_type": "Oferta digital",
      "offer_value": 1445270,
      "process_code": "MINERD-DAF-CM-2026-0531",
      "submitted_at": "2026-12-24T13:29:04.26Z",
      "supplier_name": "Decrou eventos y viajes, SRL",
      "supplier_rpe": "128196"
    }
  ],
  "source_url": "https://datosabiertos.dgcp.gob.do/api-dgcp/v1/ofertas?page=1&limit=20",
  "total": 1541479
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | The total number of offer records matching the query across all pages. |
| `records[].offer_id` | The unique identifier string for the submitted bid (e.g., DO1.RPL.5962914). |
| `records[].process_code` | The DGCP procurement process code that the offer was submitted to. |
| `records[].supplier_name` | The legal name of the vendor or supplier who submitted the offer. |
| `records[].supplier_rpe` | The supplier's National Registry of State Suppliers (RPE) identifier as a string. |
| `records[].offer_value` | The total monetary value quoted in the offer as a numeric amount in Dominican Pesos. |
| `records[].offer_type` | The submission medium of the bid, such as 'Oferta digital' or 'Oferta física'. |
| `records[].evaluation_status` | The current evaluation state of the bid, such as 'Pendiente'. |
| `records[].submitted_at` | The ISO 8601 timestamp indicating when the bid was officially submitted. |
| `records[].buying_unit_code` | The numeric identifier of the government entity managing the procurement process. |

### Notes

- Results are paginated using the 'page' and 'limit' parameters, with pagination metadata returned in 'pages', 'has_next', and 'next_page'.
- You can look up valid identifiers for filtering by using [datosabiertos-dgcp-gob-do/list-buying-units](list-buying-units.md) or [datosabiertos-dgcp-gob-do/search-suppliers](search-suppliers.md).
- Fields like 'offer_name' and 'evaluated_at' can be null if the offer lacks a custom label or has not yet completed evaluation.
- Data comes from Dominican Republic DGCP and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/datosabiertos-dgcp-gob-do/search-offers.json`](../../../catalog/models/datosabiertos-dgcp-gob-do/search-offers.json) · Store page: https://www.sandbase.ai/model/datosabiertos-dgcp-gob-do/search-offers
