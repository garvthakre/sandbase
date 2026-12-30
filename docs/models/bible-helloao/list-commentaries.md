# Free Use Bible API List Commentaries API: pricing, parameters and code examples

`bible-helloao/list-commentaries` · data API · Free Use Bible API · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/free-use-bible-api.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bible-helloao%2Flist-commentaries#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

See which commentaries exist and how to cite them before get_commentary, or pick commentators from different traditions to compare.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bible-helloao%2Flist-commentaries#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bible-helloao%2Flist-commentaries#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bible-helloao/list-commentaries"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bible-helloao/list-commentaries', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bible-helloao/list-commentaries", {});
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
	result, err := c.Run(ctx, "bible-helloao/list-commentaries", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bible-helloao/list-commentaries` with the body above minus `model`.

## Details

This API returns a list of available Bible commentaries alongside descriptive metadata, including authors, theological traditions, biblical scope, chapter counts, and license information. It requires no request parameters.

### Use cases

- Retrieve commentary identifiers needed to fetch commentary text for specific passages.
- Filter commentaries by theological tradition to present diverse interpretive perspectives.
- Display author names, life dates, and licensing notices for citation purposes.
- Verify whether a commentary covers specific testaments or full biblical book counts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bible-helloao/list-commentaries" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "commentaries": [
    {
      "authors": [],
      "english_name": "Illustrated New Testament",
      "id": "abbott",
      "language": "eng",
      "license": {
        "notes": null,
        "notice": null,
        "url": "https://www.crosswire.org/sword/modules/ModInfo.jsp?modName=Abbott"
      },
      "name": "Illustrated New Testament",
      "note": null,
      "number_of_books": 27,
      "published": null,
      "scope": null,
      "total_chapters": 260,
      "tradition": null,
      "website": "http://www.mun.ca/rels/restmov/texts/dasc/AINT00A.HTM"
    }
  ],
  "count": 26,
  "observed_at_ms": 1798437352307,
  "source_url": "https://bible.helloao.org/api/available_commentaries.json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of available commentaries returned in the response. |
| `commentaries[].id` | Unique string identifier for the commentary, used when querying specific commentary text. |
| `commentaries[].name` | Full name or title of the commentary work. |
| `commentaries[].authors` | List of author names, often including birth and death years. |
| `commentaries[].tradition` | Theological or denominational tradition associated with the commentary, or null if unclassified. |
| `commentaries[].published` | Publication year or year range for the commentary, or null if unrecorded. |
| `commentaries[].scope` | Biblical span of the commentary, such as 'Old and New Testaments', or null. |
| `commentaries[].number_of_books` | Total count of Bible books covered by the commentary. |
| `commentaries[].total_chapters` | Total count of chapters covered across all included books. |
| `commentaries[].license.url` | Web link to module source and license details. |

### Notes

- This endpoint takes no request parameters and returns the full catalog in a single response.
- Optional fields such as tradition, scope, published, and note may return null when information is unavailable.
- To retrieve Bible verses alongside commentary analysis, see [bible-helloao/get-passage](get-passage.md).
- Data comes from Free Use Bible API and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bible-helloao/list-commentaries.json`](../../../catalog/models/bible-helloao/list-commentaries.json) · Store page: https://www.sandbase.ai/model/bible-helloao/list-commentaries
