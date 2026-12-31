# PostgreSQL Documentation Page API: pricing, parameters and code examples

`postgresql/get-doc-page` · data API · PostgreSQL · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/postgresql.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=postgresql%2Fget-doc-page#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

To read a specific PostgreSQL documentation or SQL command reference page by URL or version + page filename.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=postgresql%2Fget-doc-page#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=postgresql%2Fget-doc-page#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "postgresql/get-doc-page", "page": "sql-vacuum.html"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('postgresql/get-doc-page', {'page': 'sql-vacuum.html'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("postgresql/get-doc-page", {
  "page": "sql-vacuum.html"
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
	result, err := c.Run(ctx, "postgresql/get-doc-page", sandbase.Params{
		"page": "sql-vacuum.html",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/postgresql/get-doc-page` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Full postgresql.org/docs/ URL (e.g. 'https://www.postgresql.org/docs/current/sql-vacuum.html').  |
| `page` | string |  | Documentation page filename (e.g. 'sql-vacuum.html' or 'sql-vacuum').  |
| `version` | string |  | PostgreSQL docs version when using 'page' (default 'current').  |

## Details

This API extracts structured content from official PostgreSQL documentation pages, returning titles, section headings, code blocks, navigation links, and raw text. It accepts either a direct PostgreSQL documentation URL or a page filename paired with an optional version identifier.

### Use cases

- Extract SQL command syntax and syntax examples for developer tooltips and CLI reference utilities.
- Ingest cleaned PostgreSQL documentation text and headings into a search index or vector database.
- Traverse documentation manuals sequentially using the structured navigation links.
- Compare command options and syntax differences across distinct PostgreSQL major versions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/postgresql/get-doc-page" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"page": "sql-vacuum.html"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | string | No | Documentation page filename (e.g. 'sql-vacuum.html' or 'sql-vacuum'). |
| `url` | string | No | Full postgresql.org/docs/ URL (e.g. 'https://www.postgresql.org/docs/current/sql-vacuum.html'). |
| `version` | string | No | PostgreSQL docs version when using 'page' (default 'current'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "code_blocks": [
    "VACUUM [ ( option [, ...] ) ] [ table_and_columns [, ...] ]\n\nwhere option can be one of:\n\n    FREEZE [ boolean ]\n    VERBOSE [ boolean ]\n    ANALYZE [ boolea..."
  ],
  "headings": [
    "VACUUM"
  ],
  "next_url": "https://www.postgresql.org/docs/current/sql-values.html",
  "prev_url": "https://www.postgresql.org/docs/current/sql-update.html",
  "section_title": "VACUUM",
  "text": "VACUUM Prev Up SQL Commands Home Next VACUUM VACUUM — garbage-collect and optionally analyze a database Synopsis VACUUM [ ( option [, ...] ) ] [ table_and_co...",
  "title": "PostgreSQL: Documentation: 19: VACUUM",
  "up_url": "https://www.postgresql.org/docs/current/sql-commands.html",
  "url": "https://www.postgresql.org/docs/current/sql-vacuum.html",
  "version": "current"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The full HTML page title tag from the PostgreSQL documentation site. |
| `section_title` | The primary heading or command name documented on the page. |
| `version` | The PostgreSQL documentation version targeted, such as 'current' or a numeric version. |
| `url` | The full URL of the retrieved PostgreSQL documentation page. |
| `headings[]` | Section and subsection titles found within the page body. |
| `code_blocks[]` | Extracted code snippets, command synopses, and preformatted SQL examples. |
| `text` | The complete readable text extracted from the documentation page. |
| `prev_url` | The URL of the previous page in the documentation sequence. |
| `next_url` | The URL of the next page in the documentation sequence. |
| `up_url` | The URL of the parent chapter or section overview page. |

### Notes

- Provide either a complete `url` or specify `page`; if using `page`, `version` defaults to 'current'.
- You can discover relevant page names and URLs using [postgresql/search-docs](search-docs.md).
- Supported version strings match official PostgreSQL releases available via [postgresql/list-versions](list-versions.md).
- Data comes from PostgreSQL and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/postgresql/get-doc-page.json`](../../../catalog/models/postgresql/get-doc-page.json) · Store page: https://www.sandbase.ai/model/postgresql/get-doc-page
