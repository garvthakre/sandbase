# MDPI Article Details API: pricing, parameters and code examples

`mdpi/get-article` · data API · MDPI · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mdpi.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mdpi%2Fget-article#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When a user pastes an MDPI article link or DOI, or needs an MDPI paper's full text, figure image URLs and captions, reuse license, or experimental parameters from its tables.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mdpi%2Fget-article#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mdpi%2Fget-article#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mdpi/get-article", "doi": "10.3390/app13053271"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mdpi/get-article', {'doi': '10.3390/app13053271'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mdpi/get-article", {
  "doi": "10.3390/app13053271"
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
	result, err := c.Run(ctx, "mdpi/get-article", sandbase.Params{
		"doi": "10.3390/app13053271",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mdpi/get-article` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `doi` | string |  | MDPI DOI, e.g. 10.3390/app13053271. Pass url or doi.  |
| `url` | string |  | MDPI article URL, e.g. https://www.mdpi.com/2076-3417/13/5/3271 (a doi.org URL also works). Pass url or doi.  |
| `max_chars` | number |  | Most characters of section text to return (default 20000).  |

## Details

The MDPI Get Article API retrieves structured metadata, full section text, figures, and data tables for a single MDPI open-access publication. Requests require either an MDPI paper URL or a 10.3390 DOI identifier.

### Use cases

- Extract structured tabular data and experimental parameters directly into data analysis pipelines.
- Download figure image URLs and their associated captions for computer vision or multimodal dataset creation.
- Parse full text, abstract, and section breakdowns for automated literature reviews and text mining.
- Verify paper provenance, author ORCID identifiers, publication dates, and Creative Commons reuse licenses.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mdpi/get-article" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"doi": "10.3390/app13053271"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `doi` | string | No | MDPI DOI, e.g. 10.3390/app13053271. Pass url or doi. |
| `max_chars` | number | No | Most characters of section text to return (default 20000). |
| `url` | string | No | MDPI article URL, e.g. https://www.mdpi.com/2076-3417/13/5/3271 (a doi.org URL also works). Pass url or doi. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "abstract": "### Featured Application\n\nConvolutional neural networks can accurately identify the Inferior Alveolar Canal, rapidly generating precise 3D data. The datasets...",
  "accepted_on": "2023-03-01",
  "article_number": "3271",
  "article_type": "Article",
  "authors": [
    {
      "affiliations": [
        "Surgery, Dentistry, Maternity and Infant Department, Unit of Dentistry and Maxillo-Facial Surgery, University of Verona, 37129 Verona, Italy"
      ],
      "corresponding": true,
      "given_names": "Mattia",
      "name": "Mattia Di Bartolomeo",
      "orcid": "https://orcid.org/0000-0001-6142-7620",
      "surname": "Di Bartolomeo"
    }
  ],
  "chars": 43833,
  "copyright": "© 2023 by the authors.",
  "doi": "10.3390/app13053271",
  "doi_url": "https://doi.org/10.3390/app13053271",
  "figures": [
    {
      "caption": "Position of the Inferior Alveolar Canal within the mandible, 3D annotated on a CBCT volume.",
      "id": "applsci-13-03271-f001",
      "image_urls": [
        "https://pub.mdpi-res.com/applsci/applsci-13-03271/article_deploy/html/images/applsci-13-03271-g001.png"
      ],
      "label": "Figure 1"
    }
  ],
  "issue": "5",
  "journal": {
    "abbreviation": "Appl. Sci.",
    "code": "applsci",
    "issn": "2076-3417",
    "name": "Applied Sciences"
  },
  "keywords": [
    "inferior alveolar"
  ],
  "license": {
    "statement": "Licensee MDPI, Basel, Switzerland. This article is an open access article distributed under the terms and conditions of the Creative Commons Attribution (CC ...",
    "type": "CC BY 4.0",
    "url": "https://creativecommons.org/licenses/by/4.0/"
  },
  "notes": [
    {
      "text": "Conceptualization, M.D.B., A.P., F.B., C.G. and A.A.; methodology, S.N., P.M., R.N. and G.C.; software, L.L., M.C., S.A. and F.P.; formal analysis, M.D.B., A...",
      "title": "Author Contributions"
    }
  ],
  "observed_at_ms": 1798442721066,
  "pdf_url": "https://mdpi-res.com/d_attachment/applsci/applsci-13-03271/article_deploy/applsci-13-03271.pdf",
  "published_on": "2023-03-03",
  "received_on": "2022-11-19",
  "revised_on": "2023-02-17",
  "sections": [
    {
      "text": "The very recent development of new technologies, particularly in the field of artificial intelligence, is leading to important innovations in the healthcare ...",
      "title": "1. Introduction"
    }
  ],
  "source_url": "https://mdpi-res.com/applsci/applsci-13-03271/article_deploy/applsci-13-03271.xml",
  "tables": [
    {
      "caption": "Internal structure of the network.",
      "footnote": null,
      "id": "applsci-13-03271-t0A1",
      "image_urls": [],
      "label": "Table A1",
      "rows": [
        [
          "Layer"
        ]
      ]
    }
  ],
  "title": "Inferior Alveolar Canal Automatic Detection with Deep Learning CNNs on CBCTs: Development of a Novel Model and Release of Open-Source Dataset and Algorithm",
  "truncated": true,
  "url": "https://www.mdpi.com/2076-3417/13/5/3271",
  "volume": "13"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `doi` | The standard Digital Object Identifier string assigned to the paper, starting with 10.3390. |
| `authors[].orcid` | The full HTTPS URL for the author's ORCID researcher identifier, or null if not registered. |
| `authors[].corresponding` | Boolean flag indicating whether the author is designated as a corresponding author. |
| `figures[].image_urls[]` | Direct HTTPS URL pointing to the PNG image asset hosted on MDPI resource servers. |
| `sections[].text` | The body text content of an individual article section. |
| `truncated` | Boolean flag indicating if the total returned section text was cut off by the max_chars parameter. |
| `license.type` | The identifier of the Creative Commons license applied to the publication, such as CC BY 4.0. |
| `pdf_url` | Direct download link to the complete article document in PDF format. |

### Notes

- You must provide either 'doi' (e.g., 10.3390/app13053271) or 'url' (e.g., https://www.mdpi.com/2076-3417/13/5/3271); a doi.org URL is also valid.
- Section text length is controlled by 'max_chars' (default 20,000), but figures, tables, and notes are always extracted in full.
- To locate article identifiers across journals by query terms or author names, use [MDPI Search Articles](search-articles.md).
- Data comes from MDPI and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mdpi/get-article.json`](../../../catalog/models/mdpi/get-article.json) · Store page: https://www.sandbase.ai/model/mdpi/get-article
