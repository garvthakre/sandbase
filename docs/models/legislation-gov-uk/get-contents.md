# legislation.gov.uk Table of Contents API: pricing, parameters and code examples

`legislation-gov-uk/get-contents` · data API · legislation.gov.uk · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/legislation-gov-uk.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=legislation-gov-uk%2Fget-contents#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get the table of contents and metadata for a UK statute by type, year, and number. Retrieve an ordered hierarchy of parts, sections, and schedules.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=legislation-gov-uk%2Fget-contents#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=legislation-gov-uk%2Fget-contents#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "legislation-gov-uk/get-contents", "number": 29, "type": "ukpga", "year": 2008}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('legislation-gov-uk/get-contents', {'number': 29, 'type': 'ukpga', 'year': 2008})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("legislation-gov-uk/get-contents", {
  "number": 29,
  "type": "ukpga",
  "year": 2008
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
	result, err := c.Run(ctx, "legislation-gov-uk/get-contents", sandbase.Params{
		"number": 29,
		"type": "ukpga",
		"year": 2008,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/legislation-gov-uk/get-contents` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `type` | string | yes | Legislation type code, e.g. `ukpga`, `uksi`, `asp`, `wsi`, `nisr`, `eur`. Pattern: ^[a-z]{2,6}$.  |
| `year` | number | yes | Year.  |
| `number` | number | yes | Number.  |
| `version` | string |  | `enacted` (Acts) or `made` (instruments) for the original text, or a `YYYY-MM-DD` point-in-time date. Omit for the current text. Pattern: ^(enacted\|made\|[0-9]{4}-[0-9]{2}-[0-9]{2})$.  |

## Details

This API returns the table of contents and document metadata for a single UK Act or statutory instrument. It requires the legislation type code, publication year, and document number. The response provides document-level details alongside an ordered, flat list of all parts, chapters, sections, and schedules.

### Use cases

- Navigate an Act's structure to discover section numbers and references before requesting full provision text.
- Inspect territorial extent tags across different parts and provisions of a statute.
- Generate a visual table of contents using the item hierarchy depths and structural levels.
- Review historical or original document structure by requesting as-enacted text or a specific point-in-time date.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/legislation-gov-uk/get-contents" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"number": 29, "type": "ukpga", "year": 2008}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `number` | number | Yes | Number. |
| `type` | string | Yes | Legislation type code, e.g. `ukpga`, `uksi`, `asp`, `wsi`, `nisr`, `eur`. Pattern: ^[a-z]{2,6}$. |
| `version` | string | No | `enacted` (Acts) or `made` (instruments) for the original text, or a `YYYY-MM-DD` point-in-time date. Omit for the current text. Pattern: ^(enacted/made/[0-9]{4}-[0-9]{2}-[0-9]{2})$. |
| `year` | number | Yes | Year. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "document_class": "UnitedKingdomPublicGeneralAct",
  "document_uri": "http://www.legislation.gov.uk/ukpga/2008/29",
  "enactment_date": "2008-11-26",
  "html_url": "https://www.legislation.gov.uk/ukpga/2008/29/contents",
  "id_uri": "http://www.legislation.gov.uk/id/ukpga/2008/29",
  "identifier": "ukpga/2008/29",
  "items": [
    {
      "depth": 0,
      "document_uri": "http://www.legislation.gov.uk/ukpga/2008/29/part/1",
      "extent": "E+W+S",
      "id_uri": "http://www.legislation.gov.uk/id/ukpga/2008/29/part/1",
      "level": "part",
      "number": "Part 1",
      "ref": "part-1",
      "start_date": null,
      "title": "Infrastructure planning: fees"
    }
  ],
  "long_title": "An Act to establish the Infrastructure Planning Commission and make provision about its functions; to make provision about, and about matters ancillary to, t...",
  "modified": "2026-08-04",
  "number_of_provisions": 549,
  "observed_at_ms": 1798442077868,
  "restrict_extent": "E+W+S+N.I.",
  "source_url": "https://www.legislation.gov.uk/ukpga/2008/29/contents/data.xml",
  "title": "Planning Act 2008",
  "valid": "2026-07-24",
  "version": "current"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The official short title of the legislation. |
| `document_class` | The legal classification of the instrument, such as UnitedKingdomPublicGeneralAct. |
| `enactment_date` | The date the legislation was enacted or made, formatted as YYYY-MM-DD. |
| `restrict_extent` | The geographical jurisdiction applicable to the overall document, such as E+W+S+N.I. |
| `number_of_provisions` | The total count of individual provisions contained in the legislation. |
| `items[].number` | The label or number assigned to the structural element, such as a section number or part title. |
| `items[].title` | The heading or title of the provision or structural container. |
| `items[].level` | The structural classification of the item, such as part or item. |
| `items[].depth` | A zero-indexed integer representing the hierarchical nesting depth of the item. |
| `items[].extent` | The territorial jurisdiction applicable to this specific item. |

### Notes

- The type parameter accepts standard legislation codes such as ukpga, uksi, asp, wsi, nisr, or eur.
- The version parameter accepts enacted for Acts, made for statutory instruments, or a YYYY-MM-DD date for point-in-time contents; omit it to receive the current text.
- Item paths and reference strings returned in items[].ref can be passed to legislation-gov-uk/get-provision to retrieve full provision text.
- Data comes from legislation.gov.uk and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/legislation-gov-uk/get-contents.json`](../../../catalog/models/legislation-gov-uk/get-contents.json) · Store page: https://www.sandbase.ai/model/legislation-gov-uk/get-contents
