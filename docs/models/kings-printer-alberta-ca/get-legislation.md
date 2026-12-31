# Alberta King's Printer Legislation Details API: pricing, parameters and code examples

`kings-printer-alberta-ca/get-legislation` · data API · Alberta King's Printer · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/alberta-king-s-printer.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kings-printer-alberta-ca%2Fget-legislation#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_legislation.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kings-printer-alberta-ca%2Fget-legislation#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kings-printer-alberta-ca%2Fget-legislation#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kings-printer-alberta-ca/get-legislation", "isbn": "9780779858910"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kings-printer-alberta-ca/get-legislation', {'isbn': '9780779858910'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kings-printer-alberta-ca/get-legislation", {
  "isbn": "9780779858910"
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
	result, err := c.Run(ctx, "kings-printer-alberta-ca/get-legislation", sandbase.Params{
		"isbn": "9780779858910",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kings-printer-alberta-ca/get-legislation` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `isbn` | string | yes | Catalogue ISBN from search_legislation (e.g. 9780779858644 for the Employment Standards Code download version). Pattern: ^[0-9]{10}([0-9]{3})?$.  |
| `section` | string |  | Section number as printed ('25', '23.1'); 's. 25' and 'section 25' are accepted. Unknown section: not_found.  |

## Details

One consolidated act or regulation by catalogue ISBN: catalogue metadata (citation, status, responsible ministry, 'Current to' date, pages), the consolidation date printed on the text ('Current as of'), for regulations the '(Consolidated up to AR)' marker and enabling act, the associated regulations, the PDF URL and the full text split into sections with number, marginal heading, part/division, paragraphs and the per-section amendment history line (e.g. 'RSA 2000 cE-9 s25;2017 c9 s12'). `section` returns one section only.

### When to use

After search_legislation. Use the ISBN of a '(Download Version)' record. Pass `section` (e.g. '25' or '23.1') for a single section; without it every section of the title is returned (acts can run to hundreds of sections).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kings-printer-alberta-ca/get-legislation" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"isbn": "9780779858910"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `isbn` | string | Yes | Catalogue ISBN from search_legislation (e.g. 9780779858644 for the Employment Standards Code download version). Pattern: ^[0-9]{10}([0-9]{3})?$. |
| `section` | string | No | Section number as printed ('25', '23.1'); 's. 25' and 'section 25' are accepted. Unknown section: not_found. |

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "associated_regulations": [
    {
      "citation": "14/1997",
      "html_url": "https://kings-printer.alberta.ca/1266.cfm?page=1997_014.cfm&leg_type=Regs&isbncln=9780779858910&display=html",
      "isbn": "9780779858910",
      "status": "Office Consolidation",
      "title": "Employment Standards Regulation"
    }
  ],
  "citation": "E-9 RSA 2000",
  "consolidated_up_to": null,
  "current_as_of": "2025-11-26",
  "current_to": "2025-11-26",
  "description": "The Employment Standards Code establishes Alberta’s minimum standards of employment in many areas including payment of wages, hours of work, overtime, vacati...",
  "enabling_act": null,
  "format": "Download Version",
  "html_url": "https://kings-printer.alberta.ca/1266.cfm?page=e09.cfm&leg_type=Acts&isbncln=9780779858644&display=html",
  "isbn": "9780779858644",
  "kind": "act",
  "ministry": {
    "code": "JETI",
    "name": "Jobs, Economy, Trade and Immigration"
  },
  "observed_at_ms": 1791923098812,
  "pages": 104,
  "pdf_url": "https://kings-printer.alberta.ca/1266.cfm?page=e09.cfm&leg_type=Acts&isbncln=9780779858644",
  "related_act_isbn": null,
  "section_count": 192,
  "sections": [
    {
      "division": "Division 5 General Holidays and General Holiday Pay",
      "heading": "General holidays in Alberta",
      "history": "1996 cE-10.3 s25",
      "number": "25",
      "part": "Part 2 Standards",
      "text": "The following days are general holidays in Alberta:\n(a) New Year’s Day,\n(b) Alberta Family Day,\n(c) Good Friday,\n(d) Victoria Day,\n(e) Canada Day,\n(f) Labour..."
    }
  ],
  "source_url": "https://kings-printer.alberta.ca/570.cfm?frm_isbn=9780779858644&search_by=link",
  "status": "Office Consolidation",
  "title": "Employment Standards Code"
}
```

### Notes

- Data comes from Alberta King's Printer and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kings-printer-alberta-ca/get-legislation.json`](../../../catalog/models/kings-printer-alberta-ca/get-legislation.json) · Store page: https://www.sandbase.ai/model/kings-printer-alberta-ca/get-legislation
