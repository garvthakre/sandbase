# Pennsylvania General Assembly Bill Details API: pricing, parameters and code examples

`palegis-us/get-bill` · data API · Pennsylvania General Assembly · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/pennsylvania-general-assembly.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=palegis-us%2Fget-bill#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Get Pennsylvania bill metadata, prime sponsor details, latest actions, and PDF links using a legislative session start year and bill identifier.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=palegis-us%2Fget-bill#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=palegis-us%2Fget-bill#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "palegis-us/get-bill", "bill": "HB2892", "session_param": "2025"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('palegis-us/get-bill', {'bill': 'HB2892', 'session_param': '2025'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("palegis-us/get-bill", {
  "bill": "HB2892",
  "session_param": "2025"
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
	result, err := c.Run(ctx, "palegis-us/get-bill", sandbase.Params{
		"bill": "HB2892",
		"session_param": "2025",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/palegis-us/get-bill` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `bill` | string | yes | Bill identifier such as 'hb2892', 'sb19', 'hr675', or 'sr421'.  |
| `session_param` | string | yes | 4-digit legislative session start year (e.g. '2025' for 2025-2026 Regular Session).  |

## Details

This API returns metadata and text links for a specific Pennsylvania House or Senate bill or resolution. It requires a 4-digit legislative session start year and a bill identifier such as 'HB2892' or 'SB19'. Returned details include the prime sponsor, latest legislative action, printer number, and a direct link to the bill PDF.

### Use cases

- Retrieve the current legislative status and latest committee referral for an active Pennsylvania bill.
- Fetch direct links to the official PDF text of a bill for document archiving or text extraction.
- Identify the primary sponsor associated with a specific House or Senate measure.
- Verify the active printer number assigned to a bill version during a specific session.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/palegis-us/get-bill" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"bill": "HB2892", "session_param": "2025"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `bill` | string | Yes | Bill identifier such as 'hb2892', 'sb19', 'hr675', or 'sr421'. |
| `session_param` | string | Yes | 4-digit legislative session start year (e.g. '2025' for 2025-2026 Regular Session). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "bill_id": "HB2892",
  "last_action": "Referred to Consumer Protection, Technology & Utilities , Nov. 23, 2026 House",
  "prime_sponsor": "Representative Jim Prokopiak",
  "printer_number": "PN4124",
  "session": "2025",
  "short_title": "PROKOPIAK, BOROWSKI, CERRATO, BRENNAN, GUENST, DOUGHERTY, HILL-EVANS, GALLAGHER, PASHINSKI, MADDEN, CEPEDA-FREYTIZ, SANCHEZ, INGLIS, D. WILLIAMS, CURRY",
  "text_pdf_url": "https://www.palegis.us/legislation/bills/text/PDF/2025/0/HB2892/PN4124",
  "url": "https://www.palegis.us/legislation/bills/2025/hb2892"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `bill_id` | The official bill or resolution identifier, such as 'HB2892'. |
| `last_action` | A text description of the most recent legislative action, including the date and chamber. |
| `prime_sponsor` | The formal title and full name of the legislator who introduced the bill. |
| `printer_number` | The current print version identifier assigned to the bill, prefixed with 'PN'. |
| `session` | The 4-digit starting year of the two-year legislative session. |
| `short_title` | The short title or listed sponsor summary associated with the measure. |
| `text_pdf_url` | Direct URL to download the official PDF file of the bill text. |
| `url` | The official web page URL for the bill on the Pennsylvania General Assembly website. |

### Notes

- The `session_param` parameter must be the 4-digit start year of the legislative session (for example, '2025' for the 2025–2026 session).
- Valid `bill` identifiers cover both chambers and resolution types, such as 'hb2892', 'sb19', 'hr675', or 'sr421'.
- To review recorded floor votes on passed or contested measures, query [palegis-us/list-roll-call-votes](list-roll-call-votes.md).
- Data comes from Pennsylvania General Assembly and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/palegis-us/get-bill.json`](../../../catalog/models/palegis-us/get-bill.json) · Store page: https://www.sandbase.ai/model/palegis-us/get-bill
