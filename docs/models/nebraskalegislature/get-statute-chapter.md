# Nebraska Legislature Statute Chapter Sections API: pricing, parameters and code examples

`nebraskalegislature/get-statute-chapter` · data API · Nebraska Legislature · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nebraska-legislature.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nebraskalegislature%2Fget-statute-chapter#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Enumerating statute section numbers and catchlines in a given Nebraska statute chapter.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nebraskalegislature%2Fget-statute-chapter#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nebraskalegislature%2Fget-statute-chapter#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nebraskalegislature/get-statute-chapter", "chapter": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nebraskalegislature/get-statute-chapter', {'chapter': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nebraskalegislature/get-statute-chapter", {
  "chapter": 10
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
	result, err := c.Run(ctx, "nebraskalegislature/get-statute-chapter", sandbase.Params{
		"chapter": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nebraskalegislature/get-statute-chapter` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Sections per page (default 50, max 250).  |
| `offset` | number |  | Zero-based result offset (default 0).  |
| `chapter` | number | yes | Nebraska Revised Statutes chapter number (e.g. 1).  |
| `continuation` | string |  | Opaque offset cursor from a previous call.  |

## Details

This API returns a paginated list of statute sections and their catchlines contained within a specified chapter of the Nebraska Revised Statutes. It requires a numeric chapter identifier, with optional parameters to manage result offsets and page sizes.

### Use cases

- Listing all section numbers and catchlines within a specific statutory chapter.
- Building an index or table of contents for state statutory navigation tools.
- Collecting section identifiers to subsequently fetch full legal text using the [nebraskalegislature/get-statute](get-statute.md) API.
- Monitoring structural changes or reorganizations within a designated area of Nebraska law.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nebraskalegislature/get-statute-chapter" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"chapter": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `chapter` | number | Yes | Nebraska Revised Statutes chapter number (e.g. 1). |
| `continuation` | string | No | Opaque offset cursor from a previous call. |
| `limit` | number | No | Sections per page (default 50, max 250). |
| `offset` | number | No | Zero-based result offset (default 0). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "chapter": 10,
  "continuation": "50",
  "has_more": true,
  "items": [
    {
      "catchline": "State and county treasurers as fiscal agents; exception; bonds; where payable; coupon notes, interest on.",
      "statute": "10-101",
      "url": "https://nebraskalegislature.gov/laws/statutes.php?statute=10-101"
    }
  ],
  "limit": 50,
  "next_offset": 50,
  "offset": 0,
  "returned": 50,
  "total": 150,
  "url": "https://nebraskalegislature.gov/laws/browse-chapters.php?chapter=10"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `chapter` | The numeric identifier of the Nebraska Revised Statutes chapter that was queried. |
| `has_more` | Boolean indicator showing if more statute sections remain to be fetched. |
| `items[]` | List of statute section records matching the requested chapter. |
| `items[].statute` | The statute section identifier, formatted as chapter-section (such as "10-101"). |
| `items[].catchline` | The official statutory heading or summary title for the section. |
| `items[].url` | Direct URL to view the official statute section on the Nebraska Legislature website. |
| `continuation` | Opaque cursor token used in subsequent requests to retrieve the next page. |
| `total` | Total count of statute sections contained in this chapter. |

### Notes

- Results are paginated with a default limit of 50 sections and a maximum allowed limit of 250 per request.
- Pagination can be stepped through using either zero-based numeric `offset` values or the `continuation` cursor token.
- To find available chapter numbers, query the [nebraskalegislature/list-statute-chapters](list-statute-chapters.md) endpoint.
- Data comes from Nebraska Legislature and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nebraskalegislature/get-statute-chapter.json`](../../../catalog/models/nebraskalegislature/get-statute-chapter.json) · Store page: https://www.sandbase.ai/model/nebraskalegislature/get-statute-chapter
