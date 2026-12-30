# Justice Laws Website (Canada) Get Page API: pricing, parameters and code examples

`laws-lois-justice-gc-ca/get-page` · data API · Justice Laws Website (Canada) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/justice-laws-website-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=laws-lois-justice-gc-ca%2Fget-page#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read a run of sections or a whole part in order (the table of contents in get_legislation gives each heading's page URL), or page through an act.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=laws-lois-justice-gc-ca%2Fget-page#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=laws-lois-justice-gc-ca%2Fget-page#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "laws-lois-justice-gc-ca/get-page", "code": "A-1", "page": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('laws-lois-justice-gc-ca/get-page', {'code': 'A-1', 'page': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("laws-lois-justice-gc-ca/get-page", {
  "code": "A-1",
  "page": 10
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
	result, err := c.Run(ctx, "laws-lois-justice-gc-ca/get-page", sandbase.Params{
		"code": "A-1",
		"page": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/laws-lois-justice-gc-ca/get-page` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `code` | string | yes | Justice Laws code of the act or regulation, as in its URL or citation: acts 'A-1', 'C-46', 'I-3.3'; regulations 'SOR/86-946' (or 'SOR-86-946'), 'SI/2024-61', 'C.R.C., c. 870'. SOR, SI and C.R.C. codes are regulations;…  |
| `page` | number | yes | Page number, as in page-N.html; page 1 starts with the long title.  |

## Details

One page of the current consolidated text of a federal act or regulation, as the site paginates it (page-N.html, a run of consecutive sections): headings, the section numbers on the page, the page text with labels, marginal notes and amendment citations, and links to the previous and next pages.

### When to use

Read a run of sections or a whole part in order (the table of contents in get_legislation gives each heading's page URL), or page through an act. For one section, or a past date, use get_provision.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/laws-lois-justice-gc-ca/get-page" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"code": "A-1", "page": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `code` | string | Yes | Justice Laws code of the act or regulation, as in its URL or citation: acts 'A-1', 'C-46', 'I-3.3'; regulations 'SOR/86-946' (or 'SOR-86-946'), 'SI/2024-61', 'C.R.C., c. 870'. SOR, SI and C.R.C. codes are regulations; anything else is an act. |
| `page` | number | Yes | Page number, as in page-N.html; page 1 starts with the long title. |

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "citation": "R.S.C., 1985, c. A-1",
  "code": "A-1",
  "current_to": "2026-09-30",
  "document_url": "https://laws-lois.justice.gc.ca/eng/acts/A-1/index.html",
  "headings": [
    "Access to Information Act"
  ],
  "kind": "act",
  "last_amended": "2026-06-14",
  "next_page_url": "https://laws-lois.justice.gc.ca/eng/acts/A-1/page-2.html",
  "observed_at_ms": 1792968775349,
  "page": 1,
  "previous_page_url": null,
  "sections": [
    "1"
  ],
  "source_url": "https://laws-lois.justice.gc.ca/eng/acts/A-1/page-1.html",
  "text": "Access to Information Act\nR.S.C., 1985, c. A-1\nAn Act to extend the present laws of Canada that provide access to information under the control of the Govern...",
  "title": "Access to Information Act"
}
```

### Notes

- Data comes from Justice Laws Website (Canada) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/laws-lois-justice-gc-ca/get-page.json`](../../../catalog/models/laws-lois-justice-gc-ca/get-page.json) · Store page: https://www.sandbase.ai/model/laws-lois-justice-gc-ca/get-page
