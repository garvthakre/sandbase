# RFC Editor Subseries Resolution API: pricing, parameters and code examples

`rfc-editor/get-subseries` · data API · RFC Editor · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/rfc-editor.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=rfc-editor%2Fget-subseries#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve `BCP 14` or `STD 90` to its RFCs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=rfc-editor%2Fget-subseries#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=rfc-editor%2Fget-subseries#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "rfc-editor/get-subseries", "number": 10, "type": "bcp"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('rfc-editor/get-subseries', {'number': 10, 'type': 'bcp'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("rfc-editor/get-subseries", {
  "number": 10,
  "type": "bcp"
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
	result, err := c.Run(ctx, "rfc-editor/get-subseries", sandbase.Params{
		"number": 10,
		"type": "bcp",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/rfc-editor/get-subseries` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `type` | string | yes | Type.  |
| `number` | number | yes | Number.  |

## Details

This API retrieves the full list of RFC documents that belong to a specified subseries, such as Best Current Practice (BCP), Internet Standard (STD), or For Your Information (FYI). It requires the subseries type and its numeric identifier. Each member document is returned with full RFC metadata matching the format of individual RFC lookups.

### Use cases

- Resolve subseries identifiers like BCP 14 or STD 90 into their specific constituent RFC numbers.
- Track updates, obsoletions, and status changes across all RFCs comprising a standard or best practice.
- Retrieve direct document download links (PDF, HTML, TXT, XML) for all members of a subseries.
- Display detailed metadata, working group affiliations, and author lists for an entire standard specification.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/rfc-editor/get-subseries" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"number": 10, "type": "bcp"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `number` | number | Yes | Number. |
| `type` | string | Yes | Type. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 2,
  "id": "BCP10",
  "number": 10,
  "observed_at_ms": 1798472993631,
  "records": [
    {
      "abstract": "The process by which the members of the IAB and IESG, some Trustees of the IETF Trust, and some Directors of the IETF Administration LLC (IETF LLC) are selec...",
      "area": {
        "acronym": "gen",
        "name": "General Area"
      },
      "authors": [
        {
          "affiliation": null,
          "datatracker_person_path": "/person/Murray%20Kucherawy",
          "is_editor": true,
          "name": "M. Kucherawy"
        }
      ],
      "doi": "10.17487/RFC8713",
      "formats": [
        "txt"
      ],
      "group": {
        "acronym": "iasa2",
        "name": "IETF Administrative Support Activity 2",
        "type": "wg"
      },
      "keywords": [
        "IASA"
      ],
      "number": 8713,
      "obsoleted_by": [],
      "obsoletes": [
        {
          "number": 7437,
          "title": "IAB, IESG, and IAOC Selection, Confirmation, and Recall Process: Operation of the Nominating and Recall Committees"
        }
      ],
      "pages": 33,
      "published": "2020-02-27",
      "status": {
        "name": "best current practice",
        "slug": "bcp"
      },
      "stream": {
        "name": "IETF",
        "slug": "IETF"
      },
      "subseries": [
        {
          "id": "BCP10",
          "number": 10,
          "type": "bcp"
        }
      ],
      "title": "IAB, IESG, IETF Trust, and IETF LLC Selection, Confirmation, and Recall Process: Operation of the IETF Nominating and Recall Committees",
      "updated_by": [
        {
          "number": 9389,
          "title": "Nominating Committee Eligibility"
        }
      ],
      "updates": [],
      "urls": {
        "doi": "https://doi.org/10.17487/RFC8713",
        "errata": "https://errata.rfc-editor.org/search/?rfc_number=8713&presentation=records",
        "html": "https://www.rfc-editor.org/rfc/rfc8713.html",
        "info": "https://www.rfc-editor.org/info/rfc8713/",
        "json": "https://www.rfc-editor.org/rfc/rfc8713.json",
        "pdf": "https://www.rfc-editor.org/rfc/rfc8713.pdf",
        "txt": "https://www.rfc-editor.org/rfc/rfc8713.txt",
        "xml": "https://www.rfc-editor.org/rfc/rfc8713.xml"
      }
    }
  ],
  "source_url": "https://www.rfc-editor.org/api/v1/info-subseries/bcp10.json",
  "type": "bcp",
  "url": "https://www.rfc-editor.org/info/bcp10/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique identifier of the subseries, combining the uppercase subseries type and number. |
| `count` | The total number of member RFCs currently included in this subseries. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the data was retrieved. |
| `records[].number` | The RFC document number of a member document in the subseries. |
| `records[].title` | The official title of the member RFC document. |
| `records[].status.slug` | The short code representing the publication status of the document, such as 'bcp'. |
| `records[].published` | The original publication date of the RFC formatted as YYYY-MM-DD. |
| `records[].urls.html` | The public web URL pointing to the HTML version of the member RFC document. |
| `records[].obsoletes[]` | An array of earlier RFC numbers and titles that this member document replaces. |

### Notes

- If the subseries identifier is recognized but contains no active members, the API returns a 'records' field with an empty list.
- The 'type' parameter accepts string designations such as 'bcp', 'std', or 'fyi'.
- To look up a single document's metadata outside of its subseries grouping, use [rfc-editor/get-rfc](get-rfc.md).
- Data comes from RFC Editor and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/rfc-editor/get-subseries.json`](../../../catalog/models/rfc-editor/get-subseries.json) · Store page: https://www.sandbase.ai/model/rfc-editor/get-subseries
