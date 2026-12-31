# Frontiers Article Full Text API: pricing, parameters and code examples

`frontiersin/get-article` · data API · Frontiers · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/frontiers.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=frontiersin%2Fget-article#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To read a Frontiers paper's actual text (methods, cohort design, results, evaluation), quote it, or cite it formally, given any frontiersin.org article link (/full, /text, /abstract, /pdf) or a 10.3389 DOI.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=frontiersin%2Fget-article#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=frontiersin%2Fget-article#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "frontiersin/get-article", "doi": "10.3389/fnbeh.2023.1143720"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('frontiersin/get-article', {'doi': '10.3389/fnbeh.2023.1143720'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("frontiersin/get-article", {
  "doi": "10.3389/fnbeh.2023.1143720"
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
	result, err := c.Run(ctx, "frontiersin/get-article", sandbase.Params{
		"doi": "10.3389/fnbeh.2023.1143720",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/frontiersin/get-article` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `doi` | string |  | Frontiers DOI, e.g. 10.3389/fnbeh.2023.1143720. Pass url or doi. Pattern: ^\s*(?:(?:doi\|DOI):\s*)?10\.3389/[A-Za-z][A-Za-z0-9._-]*\s*$.  |
| `url` | string |  | A frontiersin.org article URL in any form (/journals/{journal}/articles/10.3389/{id}/full, /text, /abstract, /pdf, /xml, or /articles/10.3389/{id}) or a doi.org link to one. Pass url or doi.  |
| `max_chars` | number |  | Budget for section Markdown (default 100000); the abstract, figures, tables and metadata are always returned.  |
| `include_references` | boolean |  | Also return the reference list (default false; reference_count is always returned).  |

## Details

The Frontiers Get Article API parses and returns full metadata and content for a single Frontiers research paper using its DOI or article URL. The response includes structured citation details, author information, abstracts, Markdown-formatted body and back matter sections, figures, and Markdown tables. You must provide either a valid 10.3389 DOI or a Frontiers article URL.

### Use cases

- Extract structured methodology, results, and discussion text formatted in Markdown for natural language processing.
- Retrieve formal citations, publication dates, and author affiliations to populate academic bibliographies.
- Gather figure image URLs alongside captions and Markdown tables for document reformatting.
- Fetch the complete reference list and DOIs to analyze citation networks across Frontiers papers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/frontiersin/get-article" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"doi": "10.3389/fnbeh.2023.1143720"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `doi` | string | No | Frontiers DOI, e.g. 10.3389/fnbeh.2023.1143720. Pass url or doi. Pattern: ^\s*(?:(?:doi/DOI):\s*)?10\.3389/[A-Za-z][A-Za-z0-9._-]*\s*$. |
| `include_references` | boolean | No | Also return the reference list (default false; reference_count is always returned). |
| `max_chars` | number | No | Budget for section Markdown (default 100000); the abstract, figures, tables and metadata are always returned. |
| `url` | string | No | A frontiersin.org article URL in any form (/journals/{journal}/articles/10.3389/{id}/full, /text, /abstract, /pdf, /xml, or /articles/10.3389/{id}) or a doi.org link to one. Pass url or doi. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "abstract": "### Background\n\nAlcohol use disorder (AUD) is a major problem of our society and is often characterized and worsened by relapse. Prolonged alcohol exposure l...",
  "accepted_on": "2023-02-08",
  "article_number": "1143720",
  "article_type": "Original Research",
  "authors": [
    {
      "affiliations": [
        "Laboratory of Neuropsychiatry, Psychiatric Center Copenhagen, University Hospital of Copenhagen, Copenhagen, Denmark"
      ],
      "corresponding": false,
      "given_names": "Simone",
      "name": "Simone Tonetto",
      "orcid": null,
      "surname": "Tonetto"
    }
  ],
  "characters": 52346,
  "citation": "Tonetto S, Weikop P, Brudek T and Thomsen M (2023) Behavioral and biochemical effects of alcohol withdrawal in female C3H/HeNRj and C57BL/6JRj mice. Front. B...",
  "copyright": "Copyright © 2023 Tonetto, Weikop, Brudek and Thomsen.",
  "doi": "10.3389/fnbeh.2023.1143720",
  "figures": [
    {
      "alt_text": null,
      "caption": "Timeline for alcohol exposure, abstinence, and behavioral assays. Alcohol exposure is highlighted in green and withdrawal periods in blue. Break phase is ind...",
      "id": "F1",
      "image_url": "https://www.frontiersin.org/files/Articles/1143720/xml-images/fnbeh-17-1143720-g001.webp",
      "label": "FIGURE 1"
    }
  ],
  "journal": {
    "abbreviation": "Front. Behav. Neurosci.",
    "issn": "1662-5153",
    "name": "Frontiers in Behavioral Neuroscience",
    "section": "Motivation and Reward",
    "slug": "behavioral-neuroscience"
  },
  "keywords": [
    "alcohol withdrawal"
  ],
  "license": {
    "name": "CC BY 4.0",
    "statement": "This is an open-access article distributed under the terms of the Creative Commons Attribution License (CC BY). The use, distribution or reproduction in othe...",
    "url": "http://creativecommons.org/licenses/by/4.0/"
  },
  "max_chars": 100000,
  "observed_at_ms": 1798442797842,
  "published_on": "2023-02-23",
  "received_on": "2023-01-13",
  "reference_count": 66,
  "references": null,
  "sections": [
    {
      "kind": "body",
      "markdown": "Alcohol use disorder (AUD) is one of the most common psychiatric conditions, and more than 3 million deaths every year are linked to alcohol misuse worldwide...",
      "title": "1. Introduction"
    }
  ],
  "tables": [
    {
      "caption": "Summary of behavioral and biochemical effects in C3H and B6 mice.",
      "id": "T1",
      "label": "TABLE 1",
      "markdown": "|  | C3H | B6 |\n| --- | --- | --- |\n| OSA | (+) | + |\n| Hyperalgesia | N/E | + |\n| Anxiety-like symptoms | – | N/E |\n| Depressive-like symptoms | + | + |\n| U..."
    }
  ],
  "title": "Behavioral and biochemical effects of alcohol withdrawal in female C3H/HeNRj and C57BL/6JRj mice",
  "truncated": false,
  "url": "https://www.frontiersin.org/journals/behavioral-neuroscience/articles/10.3389/fnbeh.2023.1143720/full",
  "volume": "17"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `doi` | The Digital Object Identifier of the Frontiers publication, prefixed with 10.3389. |
| `journal.name` | The full name of the Frontiers journal where the article was published. |
| `authors[].name` | The full name of an article author. |
| `authors[].affiliations[]` | Institutional affiliation string associated with the specific author. |
| `sections[].markdown` | The text content of an article section rendered in Markdown format. |
| `figures[].image_url` | The direct URL pointing to the web-hosted image asset for the figure. |
| `tables[].markdown` | The tabular data from the article serialized into a Markdown table format. |
| `reference_count` | The total number of references cited within the publication. |
| `truncated` | Boolean flag indicating whether the section text was cut off by the max_chars parameter. |

### Notes

- You must supply either `doi` (matching the `10.3389/...` pattern) or `url` (pointing to a supported frontiersin.org article path or doi.org resolver link).
- The `include_references` parameter defaults to `false`; when set to `true`, references will be returned in the `references` field instead of `null`.
- The `max_chars` parameter caps the total text length across all sections, but it does not truncate the abstract, tables, figures, or metadata.
- To retrieve thematic collections rather than individual papers, use [frontiersin/get-research-topic](get-research-topic.md).
- Data comes from Frontiers and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/frontiersin/get-article.json`](../../../catalog/models/frontiersin/get-article.json) · Store page: https://www.sandbase.ai/model/frontiersin/get-article
