# Alberta King's Printer List Gazette Issues API: pricing, parameters and code examples

`kings-printer-alberta-ca/list-gazette-issues` · data API · Alberta King's Printer · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/alberta-king-s-printer.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kings-printer-alberta-ca%2Flist-gazette-issues#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find which Gazette issues exist for a year and their ordinals before get_gazette_issue, or to get the Index of Regulations URL for the year.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kings-printer-alberta-ca%2Flist-gazette-issues#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kings-printer-alberta-ca%2Flist-gazette-issues#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kings-printer-alberta-ca/list-gazette-issues", "part": "1", "year": 1900}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kings-printer-alberta-ca/list-gazette-issues', {'part': '1', 'year': 1900})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kings-printer-alberta-ca/list-gazette-issues", {
  "part": "1",
  "year": 1900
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
	result, err := c.Run(ctx, "kings-printer-alberta-ca/list-gazette-issues", sandbase.Params{
		"part": "1",
		"year": 1900,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kings-printer-alberta-ca/list-gazette-issues` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `part` | string | yes | Part.  |
| `year` | number | yes | Year.  |

## Details

Alberta Gazette issues published in a year for Part 1 (proclamations, Orders in Council, appointments, notices), Part 2 (regulations filed with the Registrar) or the Registrar's Periodical, with the text and PDF URLs of each issue and its table of contents, plus the year's index documents (Cumulative Index, Index of Regulations, Cumulative TOC).

### When to use

To find which Gazette issues exist for a year and their ordinals before get_gazette_issue, or to get the Index of Regulations URL for the year.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kings-printer-alberta-ca/list-gazette-issues" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"part": "1", "year": 1900}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `part` | string | Yes | Part. |
| `year` | number | Yes | Year. |

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 18,
  "heading": "Part 2 - 2026",
  "indexes": [
    {
      "id": "2026_Part2_CumulativeIndex",
      "label": "Cumulative Index",
      "pdf_url": "https://kings-printer.alberta.ca/documents/gazette/2026/pdf/2026_Part2_CumulativeIndex.pdf",
      "text_url": "https://kings-printer.alberta.ca/documents/gazette/2026/text/2026_Part2_CumulativeIndex.cfm"
    }
  ],
  "issues": [
    {
      "date": "2026-01-15",
      "issue": 1,
      "pdf_url": "https://kings-printer.alberta.ca/documents/gazette/2026/pdf/01_Jan15_Part2.pdf",
      "text_url": "https://kings-printer.alberta.ca/documents/gazette/2026/text/01_Jan15_Part2.cfm",
      "toc_pdf_url": "https://kings-printer.alberta.ca/documents/gazette/2026/pdf/01_Jan15_Part2TOC.pdf",
      "toc_text_url": "https://kings-printer.alberta.ca/documents/gazette/2026/text/01_Jan15_Part2TOC.cfm"
    }
  ],
  "observed_at_ms": 1791923106041,
  "part": "2",
  "source_url": "https://kings-printer.alberta.ca/alberta_gazette.cfm?page=gazette_2026_pt2.cfm",
  "year": 2026
}
```

### Notes

- Data comes from Alberta King's Printer and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kings-printer-alberta-ca/list-gazette-issues.json`](../../../catalog/models/kings-printer-alberta-ca/list-gazette-issues.json) · Store page: https://www.sandbase.ai/model/kings-printer-alberta-ca/list-gazette-issues
