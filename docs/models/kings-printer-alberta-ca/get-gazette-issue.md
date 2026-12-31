# Alberta King's Printer Gazette Issue Details API: pricing, parameters and code examples

`kings-printer-alberta-ca/get-gazette-issue` · data API · Alberta King's Printer · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/alberta-king-s-printer.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kings-printer-alberta-ca%2Fget-gazette-issue#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After list_gazette_issues.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kings-printer-alberta-ca%2Fget-gazette-issue#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kings-printer-alberta-ca%2Fget-gazette-issue#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kings-printer-alberta-ca/get-gazette-issue", "issue": 10, "part": "1", "year": 1900}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kings-printer-alberta-ca/get-gazette-issue', {'issue': 10, 'part': '1', 'year': 1900})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kings-printer-alberta-ca/get-gazette-issue", {
  "issue": 10,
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
	result, err := c.Run(ctx, "kings-printer-alberta-ca/get-gazette-issue", sandbase.Params{
		"issue": 10,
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

Same call via the path form: `POST /v1/api/kings-printer-alberta-ca/get-gazette-issue` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `part` | string | yes | Part.  |
| `year` | number | yes | Year.  |
| `issue` | number | yes | Issue ordinal within the year, as listed by list_gazette_issues.  |

## Details

One Alberta Gazette issue as published text (verbatim, from the King's Printer text version), located by year, part ('1', '2' or 'registrar' for the Registrar's Periodical) and issue ordinal. Part 2 issues are additionally split into the regulations they post: regulation number, enabling act, title, filed date, maker note and body text.

### When to use

After list_gazette_issues. Part 2 is the fastest signal of regulations filed after a consolidation date: compare the AR numbers with get_legislation's consolidated_up_to.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kings-printer-alberta-ca/get-gazette-issue" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"issue": 10, "part": "1", "year": 1900}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `issue` | number | Yes | Issue ordinal within the year, as listed by list_gazette_issues. |
| `part` | string | Yes | Part. |
| `year` | number | Yes | Year. |

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "date": "2026-09-29",
  "issue": 18,
  "observed_at_ms": 1791923112324,
  "part": "2",
  "pdf_url": "https://kings-printer.alberta.ca/documents/gazette/2026/pdf/18_Sep29_Part2.pdf",
  "regulations": [
    {
      "enabling_act": "Access to Information Act",
      "filed": "2026-09-09",
      "note": "For information only: Made by the Minister of Service Alberta and Red Tape Reduction (M.O. 17/2026) on August 25, 2026 pursuant to section 97(2) of the Acces...",
      "number": "224/2026",
      "text": "1   The Designation of Public Bodies Regulation \n(AR 144/2025) is amended by this Regulation.\n\n2   The Schedule is amended by striking out\nPublic Safety and ...",
      "title": "DESIGNATION OF PUBLIC BODIES AMENDMENT REGULATION"
    }
  ],
  "source_url": "https://kings-printer.alberta.ca/documents/gazette/2026/text/18_Sep29_Part2.cfm",
  "text": "Alberta Regulation 224/2026\nAccess to Information Act\nDESIGNATION OF PUBLIC BODIES AMENDMENT REGULATION\nFiled: September 9, 2026\nFor information only:   Made...",
  "year": 2026
}
```

### Notes

- Data comes from Alberta King's Printer and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kings-printer-alberta-ca/get-gazette-issue.json`](../../../catalog/models/kings-printer-alberta-ca/get-gazette-issue.json) · Store page: https://www.sandbase.ai/model/kings-printer-alberta-ca/get-gazette-issue
