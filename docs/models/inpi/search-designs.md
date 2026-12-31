# INPI Design Search API: pricing, parameters and code examples

`inpi/search-designs` · data API · INPI · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/inpi.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=inpi%2Fsearch-designs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find designs by product name or applicant; chain `items[].id` into get_design.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=inpi%2Fsearch-designs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=inpi%2Fsearch-designs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "inpi/search-designs", "q": "chaise"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('inpi/search-designs', {'q': 'chaise'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("inpi/search-designs", {
  "q": "chaise"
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
	result, err := c.Run(ctx, "inpi/search-designs", sandbase.Params{
		"q": "chaise",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/inpi/search-designs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string | yes | Q.  |
| `page` | number |  | 1-based page; page * per_page must stay within the source's 10000-hit window.  |
| `sort` | string |  | Sort.  |
| `order` | string |  | Sort direction; defaults to desc for date sorts and asc otherwise.  |
| `offices` | array |  | Offices.  |
| `per_page` | number |  | Hits per page (the site's own choices are 20, 50, 100).  |
| `locarno_classes` | array |  | Locarno class (03) or subclass (0301) numbers.  |

## Details

This API searches French (FR) and international Hague (WO) industrial designs registered with the French National Institute of Industrial Property (INPI). It accepts text queries across design titles and applicant names, with options to filter by Locarno classification and patent office. Responses contain matching design records with metadata, applicant details, and reproduction view descriptions.

### Use cases

- Find registered designs associated with a specific applicant or company name.
- Search for existing product designs within a given Locarno classification code.
- Retrieve design identifiers to fetch full record details via the design lookup endpoint.
- Monitor recent industrial design registrations matching specific product keywords.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/inpi/search-designs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"q": "chaise"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `locarno_classes` | array<string> | No | Locarno class (03) or subclass (0301) numbers. |
| `offices` | array<string> | No | Offices. |
| `order` | string | No | Sort direction; defaults to desc for date sorts and asc otherwise. |
| `page` | number | No | 1-based page; page * per_page must stay within the source's 10000-hit window. |
| `per_page` | number | No | Hits per page (the site's own choices are 20, 50, 100). |
| `q` | string | Yes | Q. |
| `sort` | string | No | Sort. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "items": [
    {
      "applicants": [
        {
          "city": null,
          "country": "FR-34750",
          "identifier": null,
          "name": "D'ARTA SARL STE ATELIERS"
        }
      ],
      "application_date": "1993-08-31",
      "application_number": "934448",
      "design_reference": "002",
      "designs_in_application": "3",
      "expiry_date": "2018-08-31",
      "id": "FR934448-002",
      "locarno_classes": [
        "0601"
      ],
      "office": "FR",
      "publication_date": "1993-12-31",
      "publication_identifier": "1993-12",
      "registration_number": "934448",
      "representatives": [
        {
          "city": null,
          "country": null,
          "identifier": null,
          "name": "SCP BOURDIN DE PIN GROLIER ISABELLE"
        }
      ],
      "status": "Registered",
      "title": "CHAISE",
      "url": "https://data.inpi.fr/dessins_modeles/FR934448-002",
      "views": [
        {
          "number": "348578",
          "title": "Reproduction 2.1 : CHAISE"
        }
      ]
    }
  ],
  "kind": "design",
  "last_update": {
    "fr": "2026-12-04T04:49:19Z",
    "wo": "2026-12-11T04:37:22Z"
  },
  "next_page": 2,
  "observed_at_ms": 1797167790066,
  "page": 1,
  "per_page": 20,
  "source": "data.inpi.fr",
  "total": 10000,
  "total_relation": "gte"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of design records returned in the current response page. |
| `total` | The total number of matching records found, bounded by the search window. |
| `items[].id` | The unique identifier for the design, composed of the office, filing number, and design index. |
| `items[].title` | The registered product title or description of the design. |
| `items[].locarno_classes[]` | The Locarno classification or sub-classification code assigned to the design. |
| `items[].office` | The registration authority code, such as FR for France or WO for Hague international registrations. |
| `items[].application_date` | The filing date of the design application in YYYY-MM-DD format. |
| `items[].applicants[].name` | The legal name of the entity or individual holding the application. |
| `items[].views[].title` | The descriptive label and angle for an associated reproduction image or view. |
| `items[].status` | The current legal registration status of the design. |

### Notes

- Pagination uses 1-based indexing via `page` and `per_page`, but the calculated offset (`page * per_page`) cannot exceed 10,000 results.
- Supported page sizes match standard INPI presets of 20, 50, or 100 items per request.
- Pass the retrieved `items[].id` value into [inpi/get-design](get-design.md) to access full record details and image assets.
- Data comes from INPI and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/inpi/search-designs.json`](../../../catalog/models/inpi/search-designs.json) · Store page: https://www.sandbase.ai/model/inpi/search-designs
