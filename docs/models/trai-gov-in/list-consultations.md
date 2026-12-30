# Telecom Regulatory Authority of India List Consultations API: pricing, parameters and code examples

`trai-gov-in/list-consultations` · data API · Telecom Regulatory Authority of India · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/telecom-regulatory-authority-of-india.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=trai-gov-in%2Flist-consultations#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Tracking open and recent TRAI telecom and AI regulatory consultations.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=trai-gov-in%2Flist-consultations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=trai-gov-in%2Flist-consultations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "trai-gov-in/list-consultations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('trai-gov-in/list-consultations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("trai-gov-in/list-consultations", {});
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
	result, err := c.Run(ctx, "trai-gov-in/list-consultations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/trai-gov-in/list-consultations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum items to return (default 20).  |
| `query` | string |  | Optional keyword filter across title and division.  |

## Details

This API returns consultation papers released by the Telecom Regulatory Authority of India (TRAI), including draft guidelines and policy proposals. It accepts an optional search query to filter by title or division, as well as an optional limit parameter to control the result count.

### Use cases

- Tracking open and recently published regulatory proposals concerning Indian telecom and AI frameworks.
- Automating notifications for legal and public policy teams preparing stakeholder comments.
- Extracting direct PDF links to draft standards, audit manuals, and quality-of-service papers.
- Filtering regulatory consultation history by specific TRAI divisions such as spectrum, broadcasting, or network licensing.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/trai-gov-in/list-consultations" \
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
      "date": "30/10/2026",
      "division": "Network, Spectrum and Licensing",
      "pdf_url": "https://www.trai.gov.in/sites/default/files/2026-10/Draft_CP_30102026.pdf",
      "title": "Draft Guidelines on Responsible Use of Artificial Intelligence (AI) in Telecommunication Networks and Provision of Telecommunication Services"
    }
  ],
  "returned": 20,
  "total_matched": 30,
  "url": "https://www.trai.gov.in/release-publication/consultation"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of consultation paper records matching the request. |
| `items[].date` | Release date of the consultation paper formatted as DD/MM/YYYY. |
| `items[].division` | TRAI division or department responsible for issuing the paper. |
| `items[].pdf_url` | Direct HTTPS link to the consultation paper PDF document. |
| `items[].title` | Full title and topic description of the consultation paper. |
| `returned` | Count of items returned in the current response. |
| `total_matched` | Total count of consultation papers available that match the search criteria. |
| `url` | URL of the TRAI consultation portal page corresponding to the data. |

### Notes

- The `query` parameter performs a case-insensitive substring match across both the `title` and `division` fields.
- The `limit` parameter sets the maximum number of items returned, defaulting to 20 if omitted.
- For formalized mandates and regulatory orders rather than draft proposals, see [trai-gov-in/list-regulations](list-regulations.md) and [trai-gov-in/list-directions](list-directions.md).
- Data comes from Telecom Regulatory Authority of India and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/trai-gov-in/list-consultations.json`](../../../catalog/models/trai-gov-in/list-consultations.json) · Store page: https://www.sandbase.ai/model/trai-gov-in/list-consultations
