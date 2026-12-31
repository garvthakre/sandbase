# NFPA Page Content API: pricing, parameters and code examples

`nfpa/get-page` · data API · NFPA · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nfpa.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nfpa%2Fget-page#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Reading structured content from any NFPA codes & standards overview, development process, or technical committee page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nfpa%2Fget-page#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nfpa%2Fget-page#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nfpa/get-page", "url": "https://www.nfpa.org/for-professionals/codes-and-standards/list-of-codes-and-standards"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nfpa/get-page', {'url': 'https://www.nfpa.org/for-professionals/codes-and-standards/list-of-codes-and-standards'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nfpa/get-page", {
  "url": "https://www.nfpa.org/for-professionals/codes-and-standards/list-of-codes-and-standards"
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
	result, err := c.Run(ctx, "nfpa/get-page", sandbase.Params{
		"url": "https://www.nfpa.org/for-professionals/codes-and-standards/list-of-codes-and-standards",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nfpa/get-page` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Full https://www.nfpa.org/... URL or root-relative path.  |

## Details

This API retrieves structured text and metadata from pages across the nfpa.org website. It accepts a target page URL or root-relative path and extracts the core content fields. The response contains the page title, main heading, meta description, body text, and canonical URL.

### Use cases

- Extracting narrative summaries and explanatory copy from NFPA standards overview pages.
- Ingesting standard development process guidelines into an internal compliance portal.
- Reading public technical committee descriptions and procedure updates.
- Indexing nfpa.org informational and educational articles into a local search index.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nfpa/get-page" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.nfpa.org/for-professionals/codes-and-standards/list-of-codes-and-standards"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Full https://www.nfpa.org/... URL or root-relative path. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "body_text": "Learn about the standards development process. Free Access: Select from the list below for detailed standards development information and free online access ...",
  "description": "Find, review, and buy more than 300 NFPA codes and standards—developed by technical experts and global volunteers.",
  "heading": "List of Codes and Standards",
  "title": "The List of 300+ Codes and Standards",
  "url": "https://www.nfpa.org/for-professionals/codes-and-standards/list-of-codes-and-standards"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `body_text` | Extracted main body text of the webpage as a single plaintext string. |
| `description` | Meta description or summary text configured for the page. |
| `heading` | Primary header or display heading present on the page. |
| `title` | HTML page title or Sitecore-defined title element. |
| `url` | Full URL of the retrieved NFPA page. |

### Notes

- The input url parameter accepts either an absolute URL starting with https://www.nfpa.org or a root-relative path.
- For structured details about individual NFPA codes rather than general website pages, see [nfpa/get-standard](get-standard.md).
- To access specific committee rosters and agenda files, use [nfpa/list-committee-resources](list-committee-resources.md).
- Data comes from NFPA and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nfpa/get-page.json`](../../../catalog/models/nfpa/get-page.json) · Store page: https://www.sandbase.ai/model/nfpa/get-page
