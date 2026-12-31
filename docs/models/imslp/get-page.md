# IMSLP Petrucci Music Library Page Details API: pricing, parameters and code examples

`imslp/get-page` · data API · IMSLP Petrucci Music Library · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/imslp-petrucci-music-library.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=imslp%2Fget-page#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Inspecting an IMSLP work page's categories, score file listings, instrumentation, and revision metadata.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=imslp%2Fget-page#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=imslp%2Fget-page#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "imslp/get-page", "title": "Symphony No.5, Op.67 (Beethoven, Ludwig van)"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('imslp/get-page', {'title': 'Symphony No.5, Op.67 (Beethoven, Ludwig van)'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("imslp/get-page", {
  "title": "Symphony No.5, Op.67 (Beethoven, Ludwig van)"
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
	result, err := c.Run(ctx, "imslp/get-page", sandbase.Params{
		"title": "Symphony No.5, Op.67 (Beethoven, Ludwig van)",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/imslp/get-page` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `title` | string | yes | IMSLP wiki page title (e.g. Symphony_No.5,_Op.67_(Beethoven,_Ludwig_van)).  |

## Details

This API retrieves metadata, wiki classification tags, and raw wikitext content for a specific IMSLP work or composer page. It requires a single IMSLP page title string formatted according to standard MediaWiki naming conventions.

### Use cases

- Inspect the instrumentation, editor notes, and audio file links in the wikitext excerpt of a musical piece.
- Retrieve the canonical IMSLP URL and numerical page ID for a known composition or composer.
- Extract associated contributor categories such as arrangers, editors, and performers for a work.
- Check the revision timestamp and revision ID to monitor whether a score page has been recently updated.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/imslp/get-page" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"title": "Symphony No.5, Op.67 (Beethoven, Ludwig van)"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `title` | string | Yes | IMSLP wiki page title (e.g. Symphony_No.5,_Op.67_(Beethoven,_Ludwig_van)). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    "Category:Amaro, Brandon/Editor"
  ],
  "last_rev_id": 4899353,
  "length": 65733,
  "namespace": 0,
  "page_id": 1586,
  "source_url": "https://imslp.org/api.php?action=query&titles=Symphony+No.5%2C+Op.67+%28Beethoven%2C+Ludwig+van%29&prop=info%7Ccategories%7Crevisions&inprop=url&cllimit=50&r...",
  "title": "Symphony No.5, Op.67 (Beethoven, Ludwig van)",
  "touched": "2026-12-25T21:58:07Z",
  "url": "https://imslp.org/wiki/Symphony_No.5,_Op.67_(Beethoven,_Ludwig_van)",
  "wikitext_excerpt": "{{#fte:imslppage\n\n| *****AUDIO***** =\n====Complete====\n{{#fte:imslpaudio\n|File Name 1=PMLP01586-LvBeethoven_Symphony_No.5_mvt1.ogg\n|File Name 2=PMLP01586-LvB..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The normalized title of the IMSLP wiki page. |
| `page_id` | The unique numerical identifier for the page in the IMSLP database. |
| `categories[]` | A list of category strings assigned to the page, prefixed with 'Category:'. |
| `last_rev_id` | The integer ID of the most recent revision made to this page. |
| `length` | The total size of the page's wikitext content in bytes. |
| `namespace` | The MediaWiki namespace integer where the page resides (0 represents the main content namespace). |
| `source_url` | The underlying MediaWiki query API endpoint used to generate the response. |
| `touched` | The ISO 8601 UTC timestamp indicating when the page was last parsed or cached. |
| `url` | The canonical web URL of the IMSLP page. |
| `wikitext_excerpt` | A trimmed string containing the raw wikitext markup and templates from the page. |

### Notes

- The 'title' parameter accepts standard wiki titles with either spaces or underscores, but special characters must be properly URL-encoded.
- If you do not know the exact page title, use [imslp/search-pages](search-pages.md) to locate it before calling this endpoint.
- The 'wikitext_excerpt' field contains truncated wiki markup rather than fully parsed HTML, and category extraction may be capped by internal query limits.
- Data comes from IMSLP Petrucci Music Library and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/imslp/get-page.json`](../../../catalog/models/imslp/get-page.json) · Store page: https://www.sandbase.ai/model/imslp/get-page
