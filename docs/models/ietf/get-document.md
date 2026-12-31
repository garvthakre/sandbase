# IETF Datatracker Document Details API: pricing, parameters and code examples

`ietf/get-document` · data API · IETF Datatracker · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ietf-datatracker.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ietf%2Fget-document#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Look up abstract text, standardization level, stream, and page count for any IETF RFC or Internet-Draft using a single document name.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ietf%2Fget-document#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ietf%2Fget-document#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ietf/get-document", "name": "rfc9110"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ietf/get-document', {'name': 'rfc9110'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ietf/get-document", {
  "name": "rfc9110"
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
	result, err := c.Run(ctx, "ietf/get-document", sandbase.Params{
		"name": "rfc9110",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ietf/get-document` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `name` | string | yes | IETF document identifier (e.g. 'rfc9110', 'rfc9000', 'draft-ietf-httpbis-semantics').  |

## Details

The IETF Datatracker Get Document API retrieves metadata and abstract text for a specific IETF publication or draft. It requires a single document identifier, such as an RFC number or Internet-Draft name, in the request.

### Use cases

- Displaying the full abstract and title of an RFC inside technical reference documentation.
- Checking the standardization level and stream of an Internet-Draft before adopting protocol specifications.
- Estimating the reading or printing length of a standard using its page count.
- Verifying the publication status and direct Datatracker web URL for cited specifications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ietf/get-document" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "rfc9110"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `name` | string | Yes | IETF document identifier (e.g. 'rfc9110', 'rfc9000', 'draft-ietf-httpbis-semantics'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "abstract": "The Hypertext Transfer Protocol (HTTP) is a stateless application-level protocol for distributed, collaborative, hypertext information systems. This document...",
  "doc_type": "rfc",
  "id": 130912,
  "name": "rfc9110",
  "pages": 194,
  "rev": null,
  "rfc": "9110",
  "source_url": "https://datatracker.ietf.org/api/v1/doc/document/rfc9110/?format=json",
  "std_level": "std",
  "stream": "ietf",
  "time": "2026-05-20T15:43:39Z",
  "title": "HTTP Semantics",
  "url": "https://datatracker.ietf.org/doc/rfc9110/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | The canonical identifier string of the document, such as an RFC or draft name. |
| `title` | The formal title of the IETF document. |
| `abstract` | The full text abstract summarizing the document's purpose and scope. |
| `doc_type` | The document category, such as 'rfc'. |
| `pages` | The total length of the document expressed as an integer page count. |
| `std_level` | The maturity level on the IETF standards track, such as 'std'. |
| `stream` | The administrative publication stream responsible for the document, such as 'ietf'. |
| `time` | The timestamp of the last record update in ISO 8601 UTC format. |
| `url` | The direct web link to the document's page on the IETF Datatracker portal. |

### Notes

- The required 'name' parameter accepts standardized identifiers like 'rfc9110' or draft strings like 'draft-ietf-httpbis-semantics'.
- Published RFCs return null for the 'rev' field, whereas active Internet-Drafts include a revision number.
- To find valid document identifiers by keyword or author, use [ietf/search-documents](search-documents.md).
- Data comes from IETF Datatracker and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ietf/get-document.json`](../../../catalog/models/ietf/get-document.json) · Store page: https://www.sandbase.ai/model/ietf/get-document
