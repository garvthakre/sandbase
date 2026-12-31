# Nebraska Legislature Bill Details API: pricing, parameters and code examples

`nebraskalegislature/get-bill` · data API · Nebraska Legislature · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nebraska-legislature.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nebraskalegislature%2Fget-bill#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Looking up Nebraska LB/LR bill metadata, introducer, introduction date, and FloorDocs PDF links.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nebraskalegislature%2Fget-bill#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nebraskalegislature%2Fget-bill#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nebraskalegislature/get-bill", "document_id": 58014}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nebraskalegislature/get-bill', {'document_id': 58014})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nebraskalegislature/get-bill", {
  "document_id": 58014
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
	result, err := c.Run(ctx, "nebraskalegislature/get-bill", sandbase.Params{
		"document_id": 58014,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nebraskalegislature/get-bill` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `number` | number |  | Bill number (e.g. 1 for LB1).  |
| `prefix` | string |  | Bill prefix (LB or LR, default LB when using number).  |
| `document_id` | number |  | Internal Nebraska Legislature DocumentID (e.g. 58014).  |
| `legislature` | number |  | Legislature number (e.g. 109, default 109).  |

## Details

This API retrieves metadata, introducer details, official titles, and document links for a Nebraska Unicameral bill or resolution. Requests require either an internal document ID or a bill number combined with an optional prefix and legislature session number. It returns parsed legislative details alongside direct URLs to PDF copies of the bill text.

### Use cases

- Downloading official PDF copies of introduced bills and legislative resolutions.
- Tracking bill introduction dates and identifying sponsoring committees or senators.
- Displaying accurate bill titles and legislative identifiers in civic tracking dashboards.
- Linking external legal research tools directly to official Nebraska Legislature bill pages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nebraskalegislature/get-bill" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"document_id": 58014}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `document_id` | number | No | Internal Nebraska Legislature DocumentID (e.g. 58014). |
| `legislature` | number | No | Legislature number (e.g. 109, default 109). |
| `number` | number | No | Bill number (e.g. 1 for LB1). |
| `prefix` | string | No | Bill prefix (LB or LR, default LB when using number). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "bill_number": "LB1",
  "date_of_introduction": "Date of Introduction: January 09, 2025",
  "document_id": 58014,
  "introducer": "Introduced By: Executive Board: Hansen, Chairperson",
  "text_copies": [
    {
      "label": "Rule Book",
      "url": "https://nebraskalegislature.gov/FloorDocs/Current/PDF/Rules/RuleBook.pdf"
    }
  ],
  "title": "Eliminate an incorrect reference in provisions of the medical cannabis initiative petition language adopted by the voters",
  "url": "https://nebraskalegislature.gov/bills/view_bill.php?DocumentID=58014"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `bill_number` | The standard legislative identifier combining prefix and number, such as 'LB1'. |
| `date_of_introduction` | The formal text string containing the date the bill was introduced. |
| `document_id` | The internal numeric identifier assigned to the bill document by the legislature. |
| `introducer` | The text string detailing the senator or legislative committee that introduced the measure. |
| `text_copies[]` | A list of available document copies, reference texts, and PDF versions of the bill. |
| `text_copies[].label` | The document type or legislative stage label, such as 'Introduced' or 'Rule Book'. |
| `text_copies[].url` | The direct web link to the PDF file for the designated text copy. |
| `title` | The full official title describing the purpose and scope of the legislation. |
| `url` | The web URL to view the bill's official page on nebraskalegislature.gov. |

### Notes

- You can look up bills using either 'document_id' alone or by supplying 'number' with optional 'prefix' (defaults to 'LB') and 'legislature' (defaults to 109).
- String fields such as 'date_of_introduction' and 'introducer' include their source label prefixes verbatim from the legislature portal.
- To cross-reference introduced bills with current legislative members, use [nebraskalegislature/list-senators](list-senators.md).
- Data comes from Nebraska Legislature and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nebraskalegislature/get-bill.json`](../../../catalog/models/nebraskalegislature/get-bill.json) · Store page: https://www.sandbase.ai/model/nebraskalegislature/get-bill
