# UK IPO trade mark register List Owner Marks API: pricing, parameters and code examples

`trademarks-ipo-gov-uk/list-owner-marks` · data API · UK IPO trade mark register · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/uk-ipo-trade-mark-register.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=trademarks-ipo-gov-uk%2Flist-owner-marks#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_owners returned a client_id, or from the owner link on a case detail.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=trademarks-ipo-gov-uk%2Flist-owner-marks#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=trademarks-ipo-gov-uk%2Flist-owner-marks#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "trademarks-ipo-gov-uk/list-owner-marks", "client_id": "1935286"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('trademarks-ipo-gov-uk/list-owner-marks', {'client_id': '1935286'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("trademarks-ipo-gov-uk/list-owner-marks", {
  "client_id": "1935286"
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
	result, err := c.Run(ctx, "trademarks-ipo-gov-uk/list-owner-marks", sandbase.Params{
		"client_id": "1935286",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/trademarks-ipo-gov-uk/list-owner-marks` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page; 20 marks per page.  |
| `client_id` | string | yes | IPO owner client id from search_owners or a case detail's owner link. Pattern: ^[0-9]{1,12}$.  |

## Details

This API returns a paginated list of UK national trade marks registered or held by a specific UK Intellectual Property Office (IPO) owner client ID. It requires a numeric client_id string and accepts an optional 1-based page number. Each item in the response includes core metadata such as mark number, status, text, type, filing date, and Nice classification classes.

### Use cases

- Audit all registered and lapsed trade marks associated with an entity found via search-owners.
- Catalog an acquisition target's UK intellectual property portfolio during legal due diligence.
- Monitor an industry competitor's newly filed trade marks within specific Nice classes.
- Collect trade mark numbers to retrieve full case details and specifications with get-trade-mark.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/trademarks-ipo-gov-uk/list-owner-marks" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"client_id": "1935286"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `client_id` | string | Yes | IPO owner client id from search_owners or a case detail's owner link. Pattern: ^[0-9]{1,12}$. |
| `page` | number | No | 1-based page; 20 marks per page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "client_id": "1935286",
  "marks": [
    {
      "classes": [
        "5"
      ],
      "detail_url": "https://trademarks.ipo.gov.uk/ipo-tmcase/page/Results/1/UK00000669030",
      "filing_date": "1948-04-28",
      "image_url": null,
      "mark_text": "PHENERGAN",
      "mark_type": "Word",
      "number": "UK00000669030",
      "status": "Registered"
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798437627996,
  "owner_name": "Opella Healthcare Group SAS",
  "page": 1,
  "source_url": "https://trademarks.ipo.gov.uk/ipo-tmowner/page/search?id=1935286&domain=1&page=1",
  "total_marks": 49,
  "total_pages": 3
}
```

### Response fields

| Field | Meaning |
|---|---|
| `client_id` | The numeric UK IPO owner client identifier passed in the request. |
| `owner_name` | The legal name of the entity or individual holding the marks. |
| `total_marks` | The total number of trade marks recorded under this owner identifier. |
| `total_pages` | The total number of result pages available at 20 marks per page. |
| `marks[].number` | The official UK trade mark case number, typically beginning with 'UK'. |
| `marks[].status` | The current legal status of the mark, such as 'Registered' or 'Dead'. |
| `marks[].mark_text` | The text or word elements contained in the trade mark. |
| `marks[].filing_date` | The date the trade mark application was filed, formatted as YYYY-MM-DD. |
| `marks[].classes[]` | The Nice classification class numbers associated with the mark's goods or services. |
| `marks[].detail_url` | The direct web link to the mark's official case file on the UK IPO portal. |

### Notes

- The client_id must be a numeric string between 1 and 12 digits, which can be retrieved using [trademarks-ipo-gov-uk/search-owners](search-owners.md).
- Results are returned in pages of 20 marks; iterate through pages using the 1-based page parameter until next_page is null or exceeds total_pages.
- To retrieve complete records including full goods and services specifications and owner address details, pass marks[].number to [trademarks-ipo-gov-uk/get-trade-mark](get-trade-mark.md).
- Data comes from UK IPO trade mark register and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/trademarks-ipo-gov-uk/list-owner-marks.json`](../../../catalog/models/trademarks-ipo-gov-uk/list-owner-marks.json) · Store page: https://www.sandbase.ai/model/trademarks-ipo-gov-uk/list-owner-marks
