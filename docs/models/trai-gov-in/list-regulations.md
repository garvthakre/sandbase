# Telecom Regulatory Authority of India List Regulations API: pricing, parameters and code examples

`trai-gov-in/list-regulations` · data API · Telecom Regulatory Authority of India · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/telecom-regulatory-authority-of-india.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=trai-gov-in%2Flist-regulations#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reviewing Indian telecom interconnection, tariff, and licensing regulations.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=trai-gov-in%2Flist-regulations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=trai-gov-in%2Flist-regulations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "trai-gov-in/list-regulations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('trai-gov-in/list-regulations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("trai-gov-in/list-regulations", {});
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
	result, err := c.Run(ctx, "trai-gov-in/list-regulations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/trai-gov-in/list-regulations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum items to return (default 20).  |
| `query` | string |  | Optional keyword filter across title and division.  |

## Details

This API retrieves telecom regulations, tariff orders, and amendments published by the Telecom Regulatory Authority of India (TRAI). It accepts an optional search query to filter records by title or issuing division and a limit parameter to restrict the number of results.

### Use cases

- Monitoring updates to Indian telecommunication interconnection usage charges and revenue-sharing rules.
- Tracking new tariff orders and amendments issued by the Financial & Economic Analysis division.
- Retrieving official TRAI regulation PDF documents for legal and regulatory compliance records.
- Auditing changes in network spectrum allocation and licensing mandates over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/trai-gov-in/list-regulations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum items to return (default 20). |
| `query` | string | No | Optional keyword filter across title and division. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "date": "22/12/2026",
      "division": "Financial & Economic Analysis",
      "pdf_url": "https://www.trai.gov.in/sites/default/files/2026-12/Regulation_TTO_22122026.pdf",
      "title": "Telecommunication Tariff (73rd Amendment) Order, 2026"
    }
  ],
  "returned": 20,
  "total_matched": 30,
  "url": "https://www.trai.gov.in/release-publication/regulations"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of regulation records returned for the query. |
| `items[].date` | Publication date of the regulation in DD/MM/YYYY format. |
| `items[].division` | TRAI division responsible for issuing the regulation, such as Network, Spectrum and Licensing. |
| `items[].pdf_url` | Direct URL to download the full regulation document in PDF format. |
| `items[].title` | Official title and amendment designation of the regulation. |
| `returned` | Number of regulation records included in the current response. |
| `total_matched` | Total number of regulation records that matched the query. |
| `url` | Source URL on the TRAI portal from which the regulations are listed. |

### Notes

- The limit parameter defaults to 20 when not specified in the request.
- The query parameter performs a case-insensitive keyword match across both regulation titles and issuing divisions.
- Dates in items[].date are formatted as DD/MM/YYYY.
- To access other TRAI communications, use [trai-gov-in/list-directions](list-directions.md) or [trai-gov-in/list-consultations](list-consultations.md).
- Data comes from Telecom Regulatory Authority of India and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/trai-gov-in/list-regulations.json`](../../../catalog/models/trai-gov-in/list-regulations.json) · Store page: https://www.sandbase.ai/model/trai-gov-in/list-regulations
