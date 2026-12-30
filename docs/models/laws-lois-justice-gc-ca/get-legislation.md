# Justice Laws Website (Canada) Get Legislation API: pricing, parameters and code examples

`laws-lois-justice-gc-ca/get-legislation` · data API · Justice Laws Website (Canada) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/justice-laws-website-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=laws-lois-justice-gc-ca%2Fget-legislation#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get the structure and identifiers of a statute or regulation before reading sections, or find the regulations made under an act.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=laws-lois-justice-gc-ca%2Fget-legislation#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=laws-lois-justice-gc-ca%2Fget-legislation#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "laws-lois-justice-gc-ca/get-legislation", "code": "A-1"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('laws-lois-justice-gc-ca/get-legislation', {'code': 'A-1'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("laws-lois-justice-gc-ca/get-legislation", {
  "code": "A-1"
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
	result, err := c.Run(ctx, "laws-lois-justice-gc-ca/get-legislation", sandbase.Params{
		"code": "A-1",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/laws-lois-justice-gc-ca/get-legislation` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `code` | string | yes | Justice Laws code of the act or regulation, as in its URL or citation: acts 'A-1', 'C-46', 'I-3.3'; regulations 'SOR/86-946' (or 'SOR-86-946'), 'SI/2024-61', 'C.R.C., c. 870'. SOR, SI and C.R.C. codes are regulations;…  |

## Details

This API retrieves metadata, document structure, and direct file links for a single consolidated Canadian federal act or regulation. It accepts a standard Justice Laws alphanumeric identifier code. The response includes titles, official citations, currency dates, associated regulations, and a structured table of contents.

### Use cases

- Inspect the structural hierarchy and sections of an act before retrieving individual provisions.
- Identify all current and repealed regulations enacted under a specific federal statute.
- Locate official full-text HTML, XML, and PDF download links for a piece of legislation.
- Check the current consolidation date and last amendment date of a federal law.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/laws-lois-justice-gc-ca/get-legislation" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"code": "A-1"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `code` | string | Yes | Justice Laws code of the act or regulation, as in its URL or citation: acts 'A-1', 'C-46', 'I-3.3'; regulations 'SOR/86-946' (or 'SOR-86-946'), 'SI/2024-61', 'C.R.C., c. 870'. SOR, SI and C.R.C. codes are regulations; anything else is an act. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "citation": "R.S.C., 1985, c. A-1",
  "code": "A-1",
  "current_to": "2026-11-29",
  "enabling_act": null,
  "full_text_url": "https://laws-lois.justice.gc.ca/eng/acts/A-1/FullText.html",
  "kind": "act",
  "last_amended": "2026-11-19",
  "observed_at_ms": 1798441122001,
  "pdf_url": "https://laws-lois.justice.gc.ca/PDF/A-1.pdf",
  "regulations": [
    {
      "citation": "SI/83-108",
      "code": "SI-83-108",
      "repealed": false,
      "title": "Designating the Minister of Justice and the President of the Treasury Board as Ministers for Purposes of Certain Sections of the Act",
      "url": "https://laws-lois.justice.gc.ca/eng/regulations/SI-83-108/index.html"
    }
  ],
  "source": {
    "commit": "92d590bb7e3933e1189bddd3cf08f30f01555409",
    "commit_date": "2026-12-22T19:06:20Z",
    "kind": "official_mirror",
    "license": "Open Government Licence - Canada",
    "name": "Justice Canada laws-lois-xml (official XML mirror)",
    "url": "https://raw.githubusercontent.com/justicecanada/laws-lois-xml/92d590bb7e3933e1189bddd3cf08f30f01555409/eng/acts/A-1.xml"
  },
  "source_url": "https://raw.githubusercontent.com/justicecanada/laws-lois-xml/92d590bb7e3933e1189bddd3cf08f30f01555409/eng/acts/A-1.xml",
  "table_of_contents": [
    {
      "depth": 0,
      "first_section": "1",
      "label": null,
      "title": "Short Title",
      "url": "https://laws-lois.justice.gc.ca/eng/acts/A-1/FullText.html#h-176"
    }
  ],
  "title": "Access to Information Act",
  "versions_url": "https://laws-lois.justice.gc.ca/eng/acts/A-1/PITIndex.html",
  "xml_url": "https://laws-lois.justice.gc.ca/eng/XML/A-1.xml"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `code` | The Justice Laws alphanumeric identifier for the act or regulation. |
| `citation` | The official statutory citation, such as a chapter number in the Revised Statutes of Canada. |
| `current_to` | The consolidation date through which the retrieved document is up to date, formatted as YYYY-MM-DD. |
| `last_amended` | The date when the legislation was most recently amended, formatted as YYYY-MM-DD. |
| `enabling_act` | The parent act identifier for a regulation, or null if the document is an act. |
| `table_of_contents[].first_section` | The section number where the corresponding heading or part begins. |
| `table_of_contents[].depth` | The nesting level of the heading within the table of contents hierarchy, starting at 0. |
| `regulations[].repealed` | A boolean indicating whether the associated regulation is repealed. |
| `source.kind` | The origin category of the returned data, indicating whether it was served directly or from an official mirror. |

### Notes

- Codes beginning with 'SOR/', 'SOR-', 'SI/', or 'C.R.C.' indicate regulations, while other alphanumeric strings represent acts.
- To retrieve the text of specific sections referenced in the table of contents, use [laws-lois-justice-gc-ca/get-provision](get-provision.md).
- To inspect point-in-time historical versions of an act or regulation, use [laws-lois-justice-gc-ca/list-versions](list-versions.md).
- Data comes from Justice Laws Website (Canada) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/laws-lois-justice-gc-ca/get-legislation.json`](../../../catalog/models/laws-lois-justice-gc-ca/get-legislation.json) · Store page: https://www.sandbase.ai/model/laws-lois-justice-gc-ca/get-legislation
