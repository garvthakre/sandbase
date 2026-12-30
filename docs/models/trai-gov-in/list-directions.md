# Telecom Regulatory Authority of India List Directions API: pricing, parameters and code examples

`trai-gov-in/list-directions` · data API · Telecom Regulatory Authority of India · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/telecom-regulatory-authority-of-india.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=trai-gov-in%2Flist-directions#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Tracking binding TRAI directions issued to Indian telecom operators.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=trai-gov-in%2Flist-directions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=trai-gov-in%2Flist-directions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "trai-gov-in/list-directions"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('trai-gov-in/list-directions', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("trai-gov-in/list-directions", {});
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
	result, err := c.Run(ctx, "trai-gov-in/list-directions", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/trai-gov-in/list-directions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum items to return (default 20).  |
| `query` | string |  | Optional keyword filter across title and division.  |

## Details

This API retrieves regulatory directions issued by the Telecom Regulatory Authority of India (TRAI). It returns publication dates, issuing divisions, direction titles, and links to official PDF files. Requests can optionally take a keyword search query and a limit parameter.

### Use cases

- Track binding operational and technical mandates issued to Indian telecom operators.
- Monitor Quality of Service directives regarding network access and numbering series adoption.
- Automate the retrieval of official PDF documentation for regulatory compliance audits.
- Filter financial and tariff publication orders issued by TRAI divisions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/trai-gov-in/list-directions" \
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
      "date": "10/12/2026",
      "division": "Quality of Service",
      "pdf_url": "https://www.trai.gov.in/sites/default/files/2026-12/Direction_10122026.pdf",
      "title": "Direction regarding providing real time access to the Authority to various databases."
    }
  ],
  "returned": 20,
  "total_matched": 30,
  "url": "https://www.trai.gov.in/release-publication/directions"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of regulatory direction records matching the request. |
| `items[].date` | Publication date of the direction in DD/MM/YYYY format. |
| `items[].division` | Name of the TRAI division that issued the direction. |
| `items[].pdf_url` | Direct URL to download the official direction document in PDF format. |
| `items[].title` | Official subject or title describing the scope of the direction. |
| `returned` | Count of records returned in the current response. |
| `total_matched` | Total number of records matching the search criteria across the portal. |
| `url` | Source URL on the TRAI website where the directions are officially published. |

### Notes

- The `limit` parameter controls the number of returned records and defaults to 20.
- The `query` parameter performs a text match across both the `title` and `division` fields.
- To access broader statutory rules or public comments, refer to [trai-gov-in/list-regulations](list-regulations.md) and [trai-gov-in/list-consultations](list-consultations.md).
- Data comes from Telecom Regulatory Authority of India and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/trai-gov-in/list-directions.json`](../../../catalog/models/trai-gov-in/list-directions.json) · Store page: https://www.sandbase.ai/model/trai-gov-in/list-directions
