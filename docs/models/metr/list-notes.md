# METR Technical Notes API: pricing, parameters and code examples

`metr/list-notes` · data API · METR · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/metr.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=metr%2Flist-notes#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Browsing METR's shorter technical notes, methodology writeups, and empirical observations.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=metr%2Flist-notes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=metr%2Flist-notes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "metr/list-notes"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('metr/list-notes', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("metr/list-notes", {});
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
	result, err := c.Run(ctx, "metr/list-notes", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/metr/list-notes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of research notes to return (default 20).  |
| `query` | string |  | Optional case-insensitive substring filter on title, description, or URL.  |

## Details

This API returns a list of technical research notes published by METR, including titles, publication dates, summaries, and article URLs. It accepts an optional limit to specify the number of results and a query parameter to search across titles, descriptions, and URLs.

### Use cases

- Cataloging METR methodology writeups and empirical observations on AI evaluations.
- Searching for notes covering specific topics such as reward hacking or agent adversaries.
- Tracking newly published research notes in an internal monitoring dashboard.
- Extracting note URLs to fetch full text content using [metr/get-article](get-article.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/metr/list-notes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of research notes to return (default 20). |
| `query` | string | No | Optional case-insensitive substring filter on title, description, or URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "date": "December 19, 2026",
      "description": "Tim Hua investigates reward hacking on 39 Time Horizon 1.1 tasks.",
      "title": "Five Basic Questions About Reward Hacking on METR Tasks",
      "url": "https://metr.org/notes/2026-12-19-five-basic-questions-about-reward-hacking/"
    }
  ],
  "returned": 20,
  "total": 25,
  "url": "https://metr.org/notes/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of research note records matching the query parameters. |
| `items[].date` | Publication date of the note, represented as a month, day, and year string. |
| `items[].description` | Brief summary or opening excerpt of the research note. |
| `items[].title` | Full title or headline of the research note. |
| `items[].url` | Canonical web URL of the research note on metr.org. |
| `returned` | Count of research notes returned in the current response. |
| `total` | Total number of research notes matching the criteria across all results. |
| `url` | Source URL of the METR notes listing page. |

### Notes

- The `limit` parameter defaults to 20 if not specified.
- The `query` parameter performs a case-insensitive substring match against the title, description, and URL fields.
- To retrieve the full text content of a note, pass its `url` to [metr/get-article](get-article.md).
- Data comes from METR and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/metr/list-notes.json`](../../../catalog/models/metr/list-notes.json) · Store page: https://www.sandbase.ai/model/metr/list-notes
