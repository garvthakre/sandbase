# RFC Editor Document Metadata API: pricing, parameters and code examples

`rfc-editor/get-rfc` · data API · RFC Editor · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/rfc-editor.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=rfc-editor%2Fget-rfc#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have an RFC number and need its metadata, relationships or which formats exist before calling `get_rfc_text`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=rfc-editor%2Fget-rfc#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=rfc-editor%2Fget-rfc#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "rfc-editor/get-rfc", "rfc_number": "6455"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('rfc-editor/get-rfc', {'rfc_number': '6455'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("rfc-editor/get-rfc", {
  "rfc_number": "6455"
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
	result, err := c.Run(ctx, "rfc-editor/get-rfc", sandbase.Params{
		"rfc_number": "6455",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/rfc-editor/get-rfc` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `rfc_number` | string | yes | RFC number as an integer (6455) or a string the site accepts ("6455", "RFC6455", "rfc 6455"). Pattern: ^\s*(?:[Rr][Ff][Cc][ -]?)?0*[0-9]{1,5}\s*$.  |

## Details

This API retrieves metadata for a single RFC document using its RFC number. It returns the specification's title, abstract, authors, publication date, standardization status, document relationships, and direct URLs for available formats.

### Use cases

- Inspect document status, such as whether an RFC has been obsoleted or updated by newer specifications.
- Check available document formats before requesting full content via rfc-editor/get-rfc-text.
- Extract bibliographic details and author affiliations for standards compliance tracking or academic citations.
- Identify working group and area ownership for specific internet standards.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/rfc-editor/get-rfc" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"rfc_number": "6455"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `rfc_number` | string | Yes | RFC number as an integer (6455) or a string the site accepts ("6455", "RFC6455", "rfc 6455"). Pattern: ^\s*(?:[Rr][Ff][Cc][ -]?)?0*[0-9]{1,5}\s*$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "observed_at_ms": 1798472992379,
  "rfc": {
    "abstract": "The WebSocket Protocol enables two-way communication between a client running untrusted code in a controlled environment to a remote host that has opted-in t...",
    "area": {
      "acronym": "art",
      "name": "Applications and Real-Time Area"
    },
    "authors": [
      {
        "affiliation": "Google, Inc.",
        "datatracker_person_path": "/person/Ian%20Fette",
        "is_editor": false,
        "name": "I. Fette"
      }
    ],
    "doi": "10.17487/RFC6455",
    "formats": [
      "txt"
    ],
    "group": {
      "acronym": "hybi",
      "name": "BiDirectional or Server-Initiated HTTP",
      "type": "wg"
    },
    "keywords": [
      "HyBi Working Group"
    ],
    "number": 6455,
    "obsoleted_by": [],
    "obsoletes": [],
    "pages": 71,
    "published": "2011-12-11",
    "status": {
      "name": "proposed standard",
      "slug": "ps"
    },
    "stream": {
      "name": "IETF",
      "slug": "IETF"
    },
    "subseries": [],
    "title": "The WebSocket Protocol",
    "updated_by": [
      {
        "number": 7936,
        "title": "Clarifying Registry Procedures for the WebSocket Subprotocol Name Registry"
      }
    ],
    "updates": [],
    "urls": {
      "doi": "https://doi.org/10.17487/RFC6455",
      "errata": "https://errata.rfc-editor.org/search/?rfc_number=6455&presentation=records",
      "html": "https://www.rfc-editor.org/rfc/rfc6455.html",
      "info": "https://www.rfc-editor.org/info/rfc6455/",
      "json": "https://www.rfc-editor.org/rfc/rfc6455.json",
      "pdf": null,
      "txt": "https://www.rfc-editor.org/rfc/rfc6455.txt",
      "xml": null
    }
  },
  "source_url": "https://www.rfc-editor.org/api/v1/rfc-common/6455.json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `rfc.number` | The numeric identifier of the RFC as an integer. |
| `rfc.title` | The official title of the RFC document. |
| `rfc.published` | The publication date of the RFC formatted as YYYY-MM-DD. |
| `rfc.status.name` | The formal standardization status of the document, such as 'proposed standard'. |
| `rfc.authors[].name` | The name of a document author as displayed on the RFC title page. |
| `rfc.updated_by[]` | A list of newer RFC numbers and titles that modify or update this document. |
| `rfc.formats[]` | List of available file formats for the RFC, such as 'txt', 'html', or 'json'. |
| `rfc.urls.errata` | The canonical URL to look up errata reports filed against this RFC. |

### Notes

- Accepts the `rfc_number` parameter in multiple formats, including pure integers (`6455`), strings (`"6455"`), or prefixed strings (`"RFC6455"`, `"rfc 6455"`).
- Relationship lists such as `obsoletes`, `obsoleted_by`, `updates`, and `updated_by` return empty arrays when no relationship records exist.
- To retrieve the raw or formatted document body, use the format links in `rfc.urls` or call [rfc-editor/get-rfc-text](get-rfc-text.md).
- Errata details can be reviewed via the provided `rfc.urls.errata` link or queried directly using [rfc-editor/get-rfc-errata](get-rfc-errata.md).
- Data comes from RFC Editor and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/rfc-editor/get-rfc.json`](../../../catalog/models/rfc-editor/get-rfc.json) · Store page: https://www.sandbase.ai/model/rfc-editor/get-rfc
