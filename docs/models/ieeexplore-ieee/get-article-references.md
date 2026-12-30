# IEEE Xplore Get Article References API: pricing, parameters and code examples

`ieeexplore-ieee/get-article-references` · data API · IEEE Xplore · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ieee-xplore.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ieeexplore-ieee%2Fget-article-references#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Bibliography of a known article number.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ieeexplore-ieee%2Fget-article-references#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ieeexplore-ieee%2Fget-article-references#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ieeexplore-ieee/get-article-references", "article_number": "8036930"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ieeexplore-ieee/get-article-references', {'article_number': '8036930'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ieeexplore-ieee/get-article-references", {
  "article_number": "8036930"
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
	result, err := c.Run(ctx, "ieeexplore-ieee/get-article-references", sandbase.Params{
		"article_number": "8036930",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ieeexplore-ieee/get-article-references` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `article_number` | string | yes | Pattern: ^[0-9]{1,15}$.  |

## Details

This API retrieves the complete bibliography and reference list for a single IEEE Xplore document. It requires a numeric article identifier as input. The response includes the original citation text, title, ordering, and available resolved links like DOIs and IEEE document URLs for each referenced item.

### Use cases

- Extracting all referenced papers from a known IEEE article to build a citation graph.
- Resolving external DOIs and CrossRef links for works cited within an IEEE document.
- Verifying full citation texts against original reference indices for bibliographic auditing.
- Looking up linked IEEE article numbers to traverse literature directly through related IEEE publications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ieeexplore-ieee/get-article-references" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"article_number": "8036930"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `article_number` | string | Yes | Pattern: ^[0-9]{1,15}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "article_number": "8036930",
  "observed_at_ms": 1798437384793,
  "reference_count": 11,
  "references": [
    {
      "article_number": "7273864",
      "crossref_url": null,
      "doi": "10.1109/TBME.2015.2480679",
      "google_scholar_url": "https://scholar.google.com/scholar_lookup?hl=en&title=Continuous Cuffless Blood Pressure Estimation Using Pulse Transit Time and Photoplethysmogram Intensity...",
      "order": "1",
      "text": "X.R. Ding, Y.T. Zhang, J. Liu, W.X. Dai, and H.K. Tsang, “Continuous Cuffless Blood Pressure Estimation Using Pulse Transit Time and Photoplethysmogram Inten...",
      "title": "Continuous Cuffless Blood Pressure Estimation Using Pulse Transit Time and Photoplethysmogram Intensity Ratio",
      "url": "https://ieeexplore.ieee.org/document/7273864"
    }
  ],
  "title": "Using a new PPG indicator to increase the accuracy of PTT-based continuous cuffless blood pressure estimation",
  "url": "https://ieeexplore.ieee.org/document/8036930/references"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `article_number` | The numeric identifier of the queried IEEE Xplore article. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the reference data was observed. |
| `reference_count` | Total number of references listed for the article. |
| `references[].order` | The citation index or sequential position of the reference in the bibliography, formatted as a string. |
| `references[].text` | The raw citation text as provided in the bibliography, which may include HTML markup like <em> tags. |
| `references[].title` | The title of the referenced paper or publication. |
| `references[].article_number` | The IEEE article number of the referenced publication if indexed within IEEE Xplore, or null. |
| `references[].doi` | The Digital Object Identifier (DOI) of the cited item, or null if unresolved. |
| `references[].crossref_url` | The direct CrossRef resolution URL for the reference's DOI, or null. |
| `references[].url` | The direct IEEE Xplore URL for the cited document if hosted on IEEE Xplore, or null. |

### Notes

- The input `article_number` must be a string containing 1 to 15 digits matching the pattern `^[0-9]{1,15}$`.
- If the target document has no recorded reference list on IEEE Xplore, the `references` array will return empty.
- To inspect incoming citations rather than outgoing references, use [ieeexplore-ieee/get-article-citations](get-article-citations.md), or fetch core article metadata using [ieeexplore-ieee/get-article](get-article.md).
- Data comes from IEEE Xplore and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ieeexplore-ieee/get-article-references.json`](../../../catalog/models/ieeexplore-ieee/get-article-references.json) · Store page: https://www.sandbase.ai/model/ieeexplore-ieee/get-article-references
