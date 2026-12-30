# Nebraska Legislature List Statute Chapters API: pricing, parameters and code examples

`nebraskalegislature/list-statute-chapters` · data API · Nebraska Legislature · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nebraska-legislature.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nebraskalegislature%2Flist-statute-chapters#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering Nebraska Revised Statutes chapter numbers and subject titles.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nebraskalegislature%2Flist-statute-chapters#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nebraskalegislature%2Flist-statute-chapters#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nebraskalegislature/list-statute-chapters"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nebraskalegislature/list-statute-chapters', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nebraskalegislature/list-statute-chapters", {});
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
	result, err := c.Run(ctx, "nebraskalegislature/list-statute-chapters", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nebraskalegislature/list-statute-chapters` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Optional substring filter matched against chapter title or chapter number.  |

## Details

Returns a list of chapters from the Nebraska Revised Statutes along with their chapter numbers, titles, and web URLs. It accepts an optional search query string to filter chapters by number or subject title.

### Use cases

- Locate the chapter number corresponding to a specific legal topic such as agriculture or aeronautics.
- Build a navigation index for an internal legal research or compliance portal.
- Map user-provided keywords to relevant statutory chapter identifiers.
- Enumerate all available statute chapters to feed chapter detail lookups in downstream workflows.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nebraskalegislature/list-statute-chapters" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | No | Optional substring filter matched against chapter title or chapter number. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 90,
  "items": [
    {
      "chapter": 1,
      "title": "Chapter 1 ACCOUNTANTS",
      "url": "https://nebraskalegislature.gov/laws/browse-chapters.php?chapter=1"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of statute chapters returned in the response. |
| `items[]` | List of matching Nebraska Revised Statutes chapters. |
| `items[].chapter` | Integer identifier for the statute chapter. |
| `items[].title` | Full text title of the chapter, including the chapter number and subject heading. |
| `items[].url` | Direct URL to browse the chapter contents on the Nebraska Legislature website. |

### Notes

- The optional `query` parameter performs a substring match against both chapter numbers and chapter title strings.
- Passing an empty JSON object returns all statute chapters in the database without filtering.
- You can use the chapter number retrieved from `items[].chapter` with [nebraskalegislature/get-statute-chapter](get-statute-chapter.md) to fetch all sections within that chapter.
- Data comes from Nebraska Legislature and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nebraskalegislature/list-statute-chapters.json`](../../../catalog/models/nebraskalegislature/list-statute-chapters.json) · Store page: https://www.sandbase.ai/model/nebraskalegislature/list-statute-chapters
