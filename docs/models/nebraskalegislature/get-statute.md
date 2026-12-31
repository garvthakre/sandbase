# Nebraska Legislature Statute Section Text API: pricing, parameters and code examples

`nebraskalegislature/get-statute` · data API · Nebraska Legislature · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nebraska-legislature.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nebraskalegislature%2Fget-statute#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Reading the exact statutory text and catchline of a specific Nebraska Revised Statute section.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nebraskalegislature%2Fget-statute#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nebraskalegislature%2Fget-statute#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nebraskalegislature/get-statute", "statute": "1-106"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nebraskalegislature/get-statute', {'statute': '1-106'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nebraskalegislature/get-statute", {
  "statute": "1-106"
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
	result, err := c.Run(ctx, "nebraskalegislature/get-statute", sandbase.Params{
		"statute": "1-106",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nebraskalegislature/get-statute` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `statute` | string | yes | Nebraska statute section identifier (e.g. 1-106, 28-101).  |

## Details

This API retrieves the full legal text and metadata for a specific section of the Nebraska Revised Statutes. It requires a statute section identifier, such as '1-106' or '28-101'. The response includes the section catchline, heading, complete statutory text, and the official legislature URL.

### Use cases

- Displaying current statutory text and section titles in legal research tools.
- Verifying legal definitions and code requirements cited in compliance workflows.
- Cross-referencing existing statute sections targeted by pending legislation.
- Archiving individual state code sections for audit trails and internal reference.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nebraskalegislature/get-statute" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"statute": "1-106"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `statute` | string | Yes | Nebraska statute section identifier (e.g. 1-106, 28-101). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "catchline": "Terms, defined.",
  "heading": "1-106.",
  "statute": "1-106",
  "text": "1-106. Terms, defined. For purposes of the Public Accountancy Act, unless the context otherwise requires: (1) Board means the Nebraska State Board of Public ...",
  "url": "https://nebraskalegislature.gov/laws/statutes.php?statute=1-106"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `catchline` | The official short title or summary line describing the statute section. |
| `heading` | The statute identifier formatted as a section heading, typically followed by a period. |
| `statute` | The section identifier matching the request query, formatted as chapter-section. |
| `text` | The full body text of the statutory section. |
| `url` | The direct URL to the statute section on the Nebraska Legislature website. |

### Notes

- The `statute` parameter must be formatted as chapter and section numbers separated by a hyphen (for example, `1-106`).
- Requests for non-existent statute numbers return no text.
- To view entire statutory chapters or see available sections, refer to [nebraskalegislature/get-statute-chapter](get-statute-chapter.md) and [nebraskalegislature/list-statute-chapters](list-statute-chapters.md).
- Data comes from Nebraska Legislature and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nebraskalegislature/get-statute.json`](../../../catalog/models/nebraskalegislature/get-statute.json) · Store page: https://www.sandbase.ai/model/nebraskalegislature/get-statute
