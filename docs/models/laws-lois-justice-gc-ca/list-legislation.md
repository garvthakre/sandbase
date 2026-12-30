# Justice Laws Website (Canada) List Legislation API: pricing, parameters and code examples

`laws-lois-justice-gc-ca/list-legislation` · data API · Justice Laws Website (Canada) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/justice-laws-website-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=laws-lois-justice-gc-ca%2Flist-legislation#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find the code of an act or regulation by its title ('Criminal Code' is under C, kind acts) when you know the name but not the code; pass title_contains to narrow the letter's list.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=laws-lois-justice-gc-ca%2Flist-legislation#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=laws-lois-justice-gc-ca%2Flist-legislation#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "laws-lois-justice-gc-ca/list-legislation", "kind": "acts", "letter": "A"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('laws-lois-justice-gc-ca/list-legislation', {'kind': 'acts', 'letter': 'A'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("laws-lois-justice-gc-ca/list-legislation", {
  "kind": "acts",
  "letter": "A"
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
	result, err := c.Run(ctx, "laws-lois-justice-gc-ca/list-legislation", sandbase.Params{
		"kind": "acts",
		"letter": "A",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/laws-lois-justice-gc-ca/list-legislation` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `kind` | string | yes | Kind.  |
| `letter` | string | yes | First letter of the title, A-Z. Pattern: ^[A-Za-z]$.  |
| `title_contains` | string |  | Case-insensitive substring filter on titles.  |

## Details

This API lists Canadian consolidated federal acts or regulations organized alphabetically by their first letter. It requires the legislation kind and a single letter from A to Z, and accepts an optional title substring filter. Results include official titles, unique codes, statutory citations, and direct links to official web pages and PDFs.

### Use cases

- Looking up the official code of an act or regulation when only its title is known.
- Filtering legislation within an alphabetical section using a title keyword.
- Retrieving direct PDF download links and citation strings for federal statutes.
- Identifying whether a specific federal act has related regulations registered under it.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/laws-lois-justice-gc-ca/list-legislation" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"kind": "acts", "letter": "A"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `kind` | string | Yes | Kind. |
| `letter` | string | Yes | First letter of the title, A-Z. Pattern: ^[A-Za-z]$. |
| `title_contains` | string | No | Case-insensitive substring filter on titles. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 35,
  "items": [
    {
      "citation": "R.S.C., 1985, c. A-1",
      "code": "A-1",
      "has_regulations": true,
      "kind": "act",
      "pdf_url": "https://laws-lois.justice.gc.ca/PDF/A-1.pdf",
      "title": "Access to Information Act",
      "url": "https://laws-lois.justice.gc.ca/eng/acts/A-1/index.html"
    }
  ],
  "kind": "act",
  "letter": "A",
  "observed_at_ms": 1798441123702,
  "source": {
    "commit": "92d590bb7e3933e1189bddd3cf08f30f01555409",
    "commit_date": "2026-12-22T19:06:20Z",
    "kind": "official_mirror",
    "license": "Open Government Licence - Canada",
    "name": "Justice Canada laws-lois-xml (official XML mirror)",
    "url": "https://raw.githubusercontent.com/justicecanada/laws-lois-xml/92d590bb7e3933e1189bddd3cf08f30f01555409/lookup/lookup.xml"
  },
  "source_url": "https://raw.githubusercontent.com/justicecanada/laws-lois-xml/92d590bb7e3933e1189bddd3cf08f30f01555409/lookup/lookup.xml",
  "title_contains": null,
  "total_on_page": 35
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of legislation records returned in the response. |
| `items[].title` | Official title of the act or regulation. |
| `items[].code` | Unique statutory identifier code, such as 'A-1'. |
| `items[].citation` | Official statutory publication citation (for example, 'R.S.C., 1985, c. A-1'). |
| `items[].kind` | Type of legal instrument returned, such as 'act'. |
| `items[].has_regulations` | Boolean indicating whether delegated regulations have been enacted under the act. |
| `items[].url` | Full URL to the table of contents page on the Justice Laws website. |
| `items[].pdf_url` | Direct URL to download the official full-text PDF document. |
| `letter` | The single-letter index character passed in the request. |
| `observed_at_ms` | Unix timestamp in milliseconds when the record was retrieved. |

### Notes

- The 'letter' parameter accepts a single alphabetic character matching the regex ^[A-Za-z]$.
- The 'title_contains' parameter provides case-insensitive substring filtering across titles starting with the specified letter.
- Once an act or regulation code is found, you can fetch its full content using [laws-lois-justice-gc-ca/get-legislation](get-legislation.md).
- Data comes from Justice Laws Website (Canada) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/laws-lois-justice-gc-ca/list-legislation.json`](../../../catalog/models/laws-lois-justice-gc-ca/list-legislation.json) · Store page: https://www.sandbase.ai/model/laws-lois-justice-gc-ca/list-legislation
