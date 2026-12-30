# IETF Datatracker Search Documents API: pricing, parameters and code examples

`ietf/search-documents` · data API · IETF Datatracker · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ietf-datatracker.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ietf%2Fsearch-documents#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding RFCs or Internet-Drafts on a protocol or topic such as QUIC, HTTP/3, TLS, OAuth, or BGP.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ietf%2Fsearch-documents#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ietf%2Fsearch-documents#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ietf/search-documents", "query": "QUIC"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ietf/search-documents', {'query': 'QUIC'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ietf/search-documents", {
  "query": "QUIC"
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
	result, err := c.Run(ctx, "ietf/search-documents", sandbase.Params{
		"query": "QUIC",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ietf/search-documents` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of documents to return (default 20, max 100).  |
| `query` | string | yes | Title substring to search (e.g. 'QUIC', 'HTTP', 'OAuth').  |
| `name_prefix` | string |  | Optional document name prefix filter (e.g. 'rfc', 'draft-ietf-httpbis').  |

## Details

This API searches IETF Datatracker documents and returns matching RFCs, Internet-Drafts, and meeting records. Searches are conducted using a title substring query, with optional filtering by document name prefix and page size limits.

### Use cases

- Find published RFCs and active Internet-Drafts addressing specific protocols like QUIC, TLS, or BGP.
- Filter for finalized specifications by combining a topic search with an 'rfc' name prefix.
- Track working group progress by searching draft prefixes such as 'draft-ietf-httpbis'.
- Collect Datatracker document identifiers and latest revision numbers for protocol tracking pipelines.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ietf/search-documents" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "QUIC"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of documents to return (default 20, max 100). |
| `name_prefix` | string | No | Optional document name prefix filter (e.g. 'rfc', 'draft-ietf-httpbis'). |
| `query` | string | Yes | Title substring to search (e.g. 'QUIC', 'HTTP', 'OAuth'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "doc_type": "draft",
      "id": 146956,
      "name": "draft-nandakumar-ocsf-moq-mapping",
      "pages": 20,
      "rev": "00",
      "time": "2025-07-07T23:38:32Z",
      "title": "Mapping Open Cybersecurity Schema Framework Events to Media over QUIC Transport",
      "url": "https://datatracker.ietf.org/doc/draft-nandakumar-ocsf-moq-mapping/"
    }
  ],
  "query": "QUIC",
  "source_url": "https://datatracker.ietf.org/api/v1/doc/document/?format=json&title__icontains=QUIC&limit=20",
  "total_count": 1041
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].doc_type` | The classification of the document, such as 'draft' or 'review'. |
| `items[].id` | The internal numeric identifier assigned to the document in the IETF Datatracker. |
| `items[].name` | The canonical document identifier, such as the draft name or RFC designation. |
| `items[].pages` | Total number of pages in the document, or null if page count is not recorded. |
| `items[].rev` | The two-digit revision string of the document version, such as '00' or '01'. |
| `items[].time` | The ISO 8601 timestamp when this document revision was recorded. |
| `items[].title` | The full title of the document. |
| `items[].url` | The web URL to view the document directly on the IETF Datatracker. |
| `total_count` | The total number of documents matching the search criteria. |

### Notes

- The 'limit' parameter controls page size, defaulting to 20 with a maximum of 100 documents per request.
- Set 'name_prefix' to values like 'rfc' or 'draft-ietf-' to narrow results to specific document types or working group series.
- To retrieve comprehensive details for a document found in these results, query [ietf/get-document](get-document.md) using the document name.
- Data comes from IETF Datatracker and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ietf/search-documents.json`](../../../catalog/models/ietf/search-documents.json) · Store page: https://www.sandbase.ai/model/ietf/search-documents
