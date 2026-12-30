# UK IPO trade mark register Get Trade Mark API: pricing, parameters and code examples

`trademarks-ipo-gov-uk/get-trade-mark` · data API · UK IPO trade mark register · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/uk-ipo-trade-mark-register.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=trademarks-ipo-gov-uk%2Fget-trade-mark#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When you have a trade mark number (UK000..., UK009...

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=trademarks-ipo-gov-uk%2Fget-trade-mark#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=trademarks-ipo-gov-uk%2Fget-trade-mark#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "trademarks-ipo-gov-uk/get-trade-mark", "number": "UK00003500001"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('trademarks-ipo-gov-uk/get-trade-mark', {'number': 'UK00003500001'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("trademarks-ipo-gov-uk/get-trade-mark", {
  "number": "UK00003500001"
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
	result, err := c.Run(ctx, "trademarks-ipo-gov-uk/get-trade-mark", sandbase.Params{
		"number": "UK00003500001",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/trademarks-ipo-gov-uk/get-trade-mark` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `domain` | string |  | Register domain as the site encodes it: 1 national UK mark (default), 23 comparable UK mark derived from an EU trade mark (UK009 numbers), 4 UK mark registered at WIPO, 2 international registration designating the UK.  |
| `number` | string | yes | Trade mark number (UK00003500001; a bare digit string is zero-padded to the UK000 form, or to the WO0000001675262 form when domain is 2; A/B series suffixes are kept) or a pasted case detail URL.  |

## Details

This API retrieves full case details for a single trade mark registered with the UK Intellectual Property Office (UK IPO). It returns key administrative data including mark status, text or image representations, key timeline dates, priority claims, owner entities, and classified goods and services. Requests require a trade mark number and an optional domain code corresponding to the register type.

### Use cases

- Verify the current legal status and renewal deadlines for an active UK trade mark.
- Inspect the Nice classification classes and registered goods and services terms for freedom-to-operate checks.
- Identify current registered owners, their IPO client IDs, and appointed legal representatives.
- Validate foreign priority claims associated with a UK trade mark application.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/trademarks-ipo-gov-uk/get-trade-mark" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"number": "UK00003500001"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `domain` | string | No | Register domain as the site encodes it: 1 national UK mark (default), 23 comparable UK mark derived from an EU trade mark (UK009 numbers), 4 UK mark registered at WIPO, 2 international registration designating the UK. |
| `number` | string | Yes | Trade mark number (UK00003500001; a bare digit string is zero-padded to the UK000 form, or to the WO0000001675262 form when domain is 2; A/B series suffixes are kept) or a pasted case detail URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "dates": [
    {
      "date": "2020-06-12",
      "label": "Filing date"
    }
  ],
  "domain": "1",
  "filing_date": "2020-06-12",
  "goods_services": [
    {
      "class": "5",
      "terms": "Pharmaceutical products; Nutritional supplements; Food supplements for medical use; Creams, sprays, serums, balms and lotions for medical use to prevent or r..."
    }
  ],
  "history_url": "https://trademarks.ipo.gov.uk/ipo-tmcase/page/History/1/UK00003500001",
  "mark_text": "NEOACTIV",
  "number": "UK00003500001",
  "observed_at_ms": 1798437627815,
  "owners": [
    {
      "address": "157 Avenue Charles de Gaulle, Neuilly-Sur-Seine, 92200, France",
      "client_id": "1935286",
      "country_of_incorporation": "France",
      "marks_url": "https://trademarks.ipo.gov.uk/ipo-tmowner/page/search?id=1935286&domain=1&app=0&mark=UK00003500001",
      "name": "Opella Healthcare Group SAS"
    }
  ],
  "priority": {
    "claim": "Whole",
    "claimed_from": "194606767",
    "country": "France",
    "date": "2019-12-12"
  },
  "publications": [
    {
      "heading": "First advert",
      "journal": "2020/031",
      "publication_date": "2020-07-31"
    }
  ],
  "registration_date": "2020-10-09",
  "renewal_date": "2030-06-12",
  "representations": [
    {
      "image_url": null,
      "text": "NEOACTIV"
    }
  ],
  "representatives": [
    {
      "address": "Africa House, 70 Kingsway, London, WC2B 6AH, United Kingdom",
      "name": "Mishcon De Reya LLP"
    }
  ],
  "source_url": "https://trademarks.ipo.gov.uk/ipo-tmcase/page/Results/1/UK00003500001",
  "status": "Registered"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `status` | Current legal status of the trade mark registration, such as 'Registered'. |
| `mark_text` | Word element or text content of the trade mark. |
| `filing_date` | Date the trade mark application was filed, formatted as YYYY-MM-DD. |
| `renewal_date` | Next due date for trade mark renewal, formatted as YYYY-MM-DD. |
| `goods_services[].class` | Nice classification class number for the listed goods or services. |
| `goods_services[].terms` | Text listing the registered goods and services covered under the specified class. |
| `owners[].client_id` | UK IPO internal identifier for the registered trade mark owner. |
| `owners[].name` | Full legal name of the registered owner or organization. |
| `priority.country` | Country where the base priority application was originally filed. |
| `representations[].image_url` | Direct URL to the mark's graphical representation, or null for plain word marks. |

### Notes

- The `number` parameter accepts standard UK trade mark strings (e.g., UK00003500001), bare digits which are automatically zero-padded, Madrid/WIPO registration numbers, or direct case detail URLs.
- The `domain` parameter defaults to '1' for national UK marks, but must be set to '23' for EU-derived comparable marks (UK009...), '2' for international registrations designating the UK, or '4' for UK marks registered at WIPO.
- Querying an unassigned or invalid registration number results in a `not_found` error.
- Use [trademarks-ipo-gov-uk/get-trade-mark-history](get-trade-mark-history.md) to view past procedural events, or [trademarks-ipo-gov-uk/list-owner-marks](list-owner-marks.md) using `owners[].client_id` to retrieve all marks held by the same owner.
- Data comes from UK IPO trade mark register and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/trademarks-ipo-gov-uk/get-trade-mark.json`](../../../catalog/models/trademarks-ipo-gov-uk/get-trade-mark.json) · Store page: https://www.sandbase.ai/model/trademarks-ipo-gov-uk/get-trade-mark
