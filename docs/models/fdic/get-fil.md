# FDIC Official Portal FIL Details API: pricing, parameters and code examples

`fdic/get-fil` · data API · FDIC Official Portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fdic-official-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fdic%2Fget-fil#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading the full contents of a specific Financial Institution Letter discovered via list_fils.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fdic%2Fget-fil#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fdic%2Fget-fil#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fdic/get-fil", "path": "/news/financial-institution-letters/2026/genius-act-reporting-forms-and-instructions-fdic-supervised"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fdic/get-fil', {'path': '/news/financial-institution-letters/2026/genius-act-reporting-forms-and-instructions-fdic-supervised'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fdic/get-fil", {
  "path": "/news/financial-institution-letters/2026/genius-act-reporting-forms-and-instructions-fdic-supervised"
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
	result, err := c.Run(ctx, "fdic/get-fil", sandbase.Params{
		"path": "/news/financial-institution-letters/2026/genius-act-reporting-forms-and-instructions-fdic-supervised",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fdic/get-fil` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `path` | string | yes | Path (e.g. /news/financial-institution-letters/2026/...) or full www.fdic.gov FIL URL.  |

## Details

The FDIC Official Portal Get Fil API returns the complete content and metadata of a single FDIC Financial Institution Letter. It accepts either the relative site path or the full FDIC URL for the document.

### Use cases

- Retrieve the full regulatory text of a specific Financial Institution Letter discovered from [fdic/list-fils](list-fils.md).
- Extract release numbers and publication dates for compliance tracking archives.
- Categorize policy updates automatically using the provided topic tags.
- Store local plain-text copies of official FDIC instructions for bank audit readiness.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fdic/get-fil" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "/news/financial-institution-letters/2026/genius-act-reporting-forms-and-instructions-fdic-supervised"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | Yes | Path (e.g. /news/financial-institution-letters/2026/...) or full www.fdic.gov FIL URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "body": "The Federal Deposit Insurance Corporation (FDIC) is finalizing a new information collection (OMB No. 3064-0225) that would include weekly and quarterly repor...",
  "categories": [
    "Laws and Regulations"
  ],
  "path": "/news/financial-institution-letters/2026/genius-act-reporting-forms-and-instructions-fdic-supervised",
  "published_label": "December 10, 2026",
  "release_number": "FIL-81-2026",
  "source_url": "https://www.fdic.gov/news/financial-institution-letters/2026/genius-act-reporting-forms-and-instructions-fdic-supervised",
  "title": "GENIUS Act: Reporting Forms and Instructions for FDIC-Supervised Permitted Payment Stablecoin Issuers"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `body` | The full text content of the Financial Institution Letter. |
| `categories[]` | Subject tags and regulatory classifications assigned to the letter. |
| `path` | The relative URL path of the document on the FDIC website. |
| `published_label` | The human-readable publication date formatted as Month Day, Year. |
| `release_number` | The official FDIC identifier for the letter, formatted as FIL-{number}-{year}. |
| `source_url` | The full HTTPS web address of the original letter on www.fdic.gov. |
| `title` | The official headline or title of the Financial Institution Letter. |

### Notes

- The `path` parameter accepts either a relative path starting with `/news/` or a complete `https://www.fdic.gov` URL.
- Use [fdic/list-fils](list-fils.md) to query and discover valid document paths by date or keyword.
- Returns an exact single letter record; no pagination is applied to the response.
- Data comes from FDIC Official Portal and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fdic/get-fil.json`](../../../catalog/models/fdic/get-fil.json) · Store page: https://www.sandbase.ai/model/fdic/get-fil
