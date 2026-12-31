# Florida Senate Statute Details API: pricing, parameters and code examples

`flsenate/get-statute` · data API · Florida Senate · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/florida-senate.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=flsenate%2Fget-statute#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Reading the official statutory text and catchline of a Florida Statutes section.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=flsenate%2Fget-statute#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=flsenate%2Fget-statute#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "flsenate/get-statute", "section": "0001.01"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('flsenate/get-statute', {'section': '0001.01'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("flsenate/get-statute", {
  "section": "0001.01"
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
	result, err := c.Run(ctx, "flsenate/get-statute", sandbase.Params{
		"section": "0001.01",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/flsenate/get-statute` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number |  | Florida Statutes edition year (default 2025).  |
| `section` | string | yes | Statute section code (e.g. 0001.01).  |

## Details

The Florida Senate Get Statute API returns the official text and metadata for a specific section of the Florida Statutes. It requires a statute section code and optionally accepts an edition year to retrieve historical statute text.

### Use cases

- Displaying the full statutory text and section catchline in a legal research application.
- Checking historical definitions or legal provisions for a specific statute year.
- Linking citations in proposed state legislation directly to current codified statutes.
- Verifying statute section codes and section numbers against the official Florida Senate registry.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/flsenate/get-statute" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"section": "0001.01"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `section` | string | Yes | Statute section code (e.g. 0001.01). |
| `year` | number | No | Florida Statutes edition year (default 2025). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "catchline": "Definitions.",
  "section": "0001.01",
  "section_number": "1.01",
  "text": "1.01 Definitions.—In construing these statutes and each and every word, phrase, or part hereof, where the context will permit:(1) The singular includes the p...",
  "url": "https://www.flsenate.gov/Laws/Statutes/2025/0001.01",
  "year": 2025
}
```

### Response fields

| Field | Meaning |
|---|---|
| `catchline` | The official heading or brief title summarizing the statute section. |
| `section` | The normalized statute section code with leading zeros, such as '0001.01'. |
| `section_number` | The standard display version of the statute section number without padded leading zeros, such as '1.01'. |
| `text` | The complete statutory text of the specified section, including sub-clauses and definitions. |
| `url` | The direct web address to the official section page on the Florida Senate website. |
| `year` | The four-digit calendar year edition of the Florida Statutes returned. |

### Notes

- The 'section' parameter requires the padded section format (e.g., '0001.01').
- If the 'year' parameter is omitted, the endpoint defaults to the 2025 statute edition.
- To look up the legislative history or specific amendments that modified these statutes, use [flsenate/get-bill](get-bill.md).
- Data comes from Florida Senate and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/flsenate/get-statute.json`](../../../catalog/models/flsenate/get-statute.json) · Store page: https://www.sandbase.ai/model/flsenate/get-statute
