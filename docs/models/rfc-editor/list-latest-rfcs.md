# RFC Editor Recent Publications API: pricing, parameters and code examples

`rfc-editor/list-latest-rfcs` · data API · RFC Editor · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/rfc-editor.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=rfc-editor%2Flist-latest-rfcs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

See what was published recently without a query.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=rfc-editor%2Flist-latest-rfcs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=rfc-editor%2Flist-latest-rfcs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "rfc-editor/list-latest-rfcs"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('rfc-editor/list-latest-rfcs', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("rfc-editor/list-latest-rfcs", {});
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
	result, err := c.Run(ctx, "rfc-editor/list-latest-rfcs", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/rfc-editor/list-latest-rfcs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Return at most this many, from the newest.  |

## Details

Returns the most recently published RFC documents in reverse chronological order, matching the feed shown on the RFC Editor homepage. It accepts an optional limit parameter to restrict the number of records returned. Each entry provides full metadata identical to the schema used by individual document lookups.

### Use cases

- Display a list of newly published RFC standards on an internal engineering dashboard.
- Monitor recently finalized specifications across all working groups without executing a search query.
- Poll for new RFC numbers to trigger automated fetching of document text or errata.
- Track publication dates and author affiliations for recent Internet standards.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/rfc-editor/list-latest-rfcs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Return at most this many, from the newest. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 3,
  "observed_at_ms": 1798472993703,
  "records": [
    {
      "abstract": "This document specifies a Representational State Transfer (REST) API with the HTTP resources, request and response messages, and error handling needed for an...",
      "area": {
        "acronym": "sec",
        "name": "Security Area"
      },
      "authors": [
        {
          "affiliation": "Fraunhofer SIT",
          "datatracker_person_path": "/person/Henk%20Birkholz",
          "is_editor": false,
          "name": "H. Birkholz"
        }
      ],
      "doi": "10.17487/RFC10103",
      "formats": [
        "xml"
      ],
      "group": {
        "acronym": "scitt",
        "name": "Supply Chain Integrity, Transparency, and Trust",
        "type": "wg"
      },
      "keywords": [
        "SCRAPI"
      ],
      "number": 10103,
      "obsoleted_by": [],
      "obsoletes": [],
      "pages": 22,
      "published": "2026-12-23",
      "status": {
        "name": "proposed standard",
        "slug": "ps"
      },
      "stream": {
        "name": "IETF",
        "slug": "IETF"
      },
      "subseries": [],
      "title": "Supply Chain Integrity, Transparency, and Trust (SCITT) Reference APIs",
      "updated_by": [],
      "updates": [],
      "urls": {
        "doi": "https://doi.org/10.17487/RFC10103",
        "errata": "https://errata.rfc-editor.org/search/?rfc_number=10103&presentation=records",
        "html": "https://www.rfc-editor.org/rfc/rfc10103.html",
        "info": "https://www.rfc-editor.org/info/rfc10103/",
        "json": "https://www.rfc-editor.org/rfc/rfc10103.json",
        "pdf": "https://www.rfc-editor.org/rfc/rfc10103.pdf",
        "txt": "https://www.rfc-editor.org/rfc/rfc10103.txt",
        "xml": "https://www.rfc-editor.org/rfc/rfc10103.xml"
      }
    }
  ],
  "source_url": "https://www.rfc-editor.org/api/v1/homepage-latest.json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of RFC records included in the response array. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the data was retrieved. |
| `records[].number` | The integer RFC document number. |
| `records[].title` | The full title of the RFC specification. |
| `records[].published` | The publication date of the document in YYYY-MM-DD format. |
| `records[].status.name` | The publication status level of the RFC, such as 'proposed standard' or 'experimental'. |
| `records[].authors[].name` | The formatted name of an author or editor. |
| `records[].group.acronym` | The short identifier or working group acronym responsible for the document. |
| `records[].urls.html` | The direct URL to the HTML version of the RFC on rfc-editor.org. |

### Notes

- Use the `limit` parameter to constrain the maximum number of recent records returned from newest to oldest.
- Each item in `records` matches the structure returned by [rfc-editor/get-rfc](get-rfc.md).
- To download full plain-text documents discovered in this list, pass the RFC number to [rfc-editor/get-rfc-text](get-rfc-text.md).
- Data comes from RFC Editor and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/rfc-editor/list-latest-rfcs.json`](../../../catalog/models/rfc-editor/list-latest-rfcs.json) · Store page: https://www.sandbase.ai/model/rfc-editor/list-latest-rfcs
