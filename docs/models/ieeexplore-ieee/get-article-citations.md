# IEEE Xplore Get Article Citations API: pricing, parameters and code examples

`ieeexplore-ieee/get-article-citations` · data API · IEEE Xplore · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ieee-xplore.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ieeexplore-ieee%2Fget-article-citations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Forward citations of a known article number.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ieeexplore-ieee%2Fget-article-citations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ieeexplore-ieee%2Fget-article-citations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ieeexplore-ieee/get-article-citations", "article_number": "8036930"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ieeexplore-ieee/get-article-citations', {'article_number': '8036930'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ieeexplore-ieee/get-article-citations", {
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
	result, err := c.Run(ctx, "ieeexplore-ieee/get-article-citations", sandbase.Params{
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

Same call via the path form: `POST /v1/api/ieeexplore-ieee/get-article-citations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `article_number` | string | yes | Pattern: ^[0-9]{1,15}$.  |

## Details

This API retrieves forward citations for a specified IEEE Xplore document using its numeric article number. It returns lists of citing publications categorized into IEEE and non-IEEE sources, along with total counts for IEEE, non-IEEE, and patent citations.

### Use cases

- Track downstream research and papers that cite a specific IEEE publication.
- Distinguish between internal IEEE citations and external non-IEEE academic citations.
- Monitor total citation metrics, including patent citations, for academic impact analysis.
- Extract CrossRef and Google Scholar links to locate full-text versions of citing papers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ieeexplore-ieee/get-article-citations" \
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
  "ieee": [
    {
      "article_number": "11204127",
      "crossref_url": null,
      "doi": "10.1109/et66806.2025.11204127",
      "google_scholar_url": "https://scholar.google.com/scholar?as_q=%22A+Wireless+WebSocket-Based+PPG+and+ECG+Acquisition+System%22&as_occt=title&hl=en&as_sdt=0%2C31",
      "order": "1",
      "text": "Y. Velchev, L. Laskov, \"A Wireless WebSocket-Based PPG and ECG Acquisition System\", <i>2025 XXXIV International Scientific Conference Electronics (ET)</i>, p...",
      "title": "\"A Wireless WebSocket-Based PPG and ECG Acquisition System\"",
      "url": "https://ieeexplore.ieee.org/document/11204127"
    }
  ],
  "ieee_citation_count": 14,
  "non_ieee": [
    {
      "article_number": null,
      "crossref_url": "https://doi.org/10.3390/electronics15235596",
      "doi": "10.3390/electronics15235596",
      "google_scholar_url": "https://scholar.google.com/scholar?as_q=%22Improved+Diffusion-Based+Signal+Enhancement+and+Attention-Guided+Feature+Fusion+for+Remote+Blood+Pressure+Estimati...",
      "order": "1",
      "text": "Jie Sun, Xinrui Yuan, Surui Shan, Jiaxu Li, Songtao Hu, Hui Zhu, Rongxiang Liu, \"Improved Diffusion-Based Signal Enhancement and Attention-Guided Feature Fus...",
      "title": "\"Improved Diffusion-Based Signal Enhancement and Attention-Guided Feature Fusion for Remote Blood Pressure Estimation\"",
      "url": null
    }
  ],
  "non_ieee_citation_count": 22,
  "observed_at_ms": 1798437385479,
  "patent_citation_count": 0,
  "title": "Using a new PPG indicator to increase the accuracy of PTT-based continuous cuffless blood pressure estimation",
  "url": "https://ieeexplore.ieee.org/document/8036930/citations"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `article_number` | The unique numeric identifier of the queried IEEE Xplore article. |
| `ieee_citation_count` | The total number of citations originating from IEEE publications. |
| `non_ieee_citation_count` | The total number of citations originating from non-IEEE publications. |
| `patent_citation_count` | The total number of patent citations referencing the article. |
| `ieee[].article_number` | The IEEE Xplore article number of the citing publication. |
| `ieee[].doi` | Digital Object Identifier for the citing publication. |
| `ieee[].google_scholar_url` | Pre-generated search URL to locate the citing article on Google Scholar. |
| `non_ieee[].crossref_url` | The CrossRef resolver URL for the non-IEEE citing paper, or null if unavailable. |
| `non_ieee[].text` | The formatted citation string of the citing work, containing HTML tags such as <i>. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the citation data was recorded. |

### Notes

- The request requires a string 'article_number' containing 1 to 15 digits.
- If a document has not received any citations, the 'ieee' and 'non_ieee' lists are returned empty with counts set to 0.
- Non-IEEE records typically have a null 'article_number' and 'url', providing external links via 'crossref_url' instead.
- To retrieve the cited document's metadata or backward references, use [ieeexplore-ieee/get-article](get-article.md) or [ieeexplore-ieee/get-article-references](get-article-references.md).
- Data comes from IEEE Xplore and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ieeexplore-ieee/get-article-citations.json`](../../../catalog/models/ieeexplore-ieee/get-article-citations.json) · Store page: https://www.sandbase.ai/model/ieeexplore-ieee/get-article-citations
