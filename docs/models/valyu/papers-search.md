# Valyu Papers Search API: pricing, parameters and code examples

`valyu/papers-search` · data API · Valyu · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/valyu.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=valyu%2Fpapers-search#inspect)

**Price:** variable (reference: $0.1) · **Modes:** sync

Search the text of arXiv, PubMed, medRxiv, bioRxiv, and ChemRxiv papers in natural language and read the matching passages.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.1)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=valyu%2Fpapers-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=valyu%2Fpapers-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "valyu/papers-search", "query": "quantum error correction research"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('valyu/papers-search', {'query': 'quantum error correction research'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("valyu/papers-search", {
  "query": "quantum error correction research"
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
	result, err := c.Run(ctx, "valyu/papers-search", sandbase.Params{
		"query": "quantum error correction research",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/valyu/papers-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Natural-language search, such as "quantum error correction research".  |
| `max_num_results` | number |  | How many results to return, 1 to 10. Default 5. The price is the same for any count.  |
| `included_sources` | array |  | Datasets to search, from valyu/valyu-arxiv, valyu/valyu-pubmed, valyu/valyu-medrxiv, valyu/valyu-biorxiv, valyu/valyu-chemrxiv. Default: all of them.  |

## Details

The Valyu Papers Search API retrieves relevant passages and metadata from research papers and preprints across scientific repositories like arXiv, PubMed, medRxiv, bioRxiv, and ChemRxiv. It requires a natural-language search query and optionally accepts target dataset selections and a result limit. Matching passages are returned in markdown format, sorted by relevance.

### Use cases

- Extract specific methodologies or experimental setups from preprints using natural-language questions.
- Retrieve literature citations, DOI links, and abstracts to build automated bibliography summaries.
- Gather domain-specific research excerpts across biology and medicine alongside [valyu/clinical-trials-search](clinical-trials-search.md).
- Identify author ORCID identifiers and academic affiliations associated with specific scientific topics.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/valyu/papers-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "quantum error correction research"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Natural-language search, such as "quantum error correction research". |
| `max_num_results` | number | No | How many results to return, 1 to 10. Default 5. The price is the same for any count. |
| `included_sources` | array<string> | No | Datasets to search, from valyu/valyu-arxiv, valyu/valyu-pubmed, valyu/valyu-medrxiv, valyu/valyu-biorxiv, valyu/valyu-chemrxiv. Default: all of them. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "query": "quantum error correction research",
  "results": [
    {
      "abstract": "Quantum Error Correction (QEC) is the process of detecting and correcting errors in quantum systems, which are prone to decoherence and quantum noise. QEC is...",
      "authors": [
        "Zihao Wang"
      ],
      "citation": "Zihao Wang & Hao Tang (2024). Artificial Intelligence for Quantum Error Correction: A Comprehensive Review. https://doi.org/10.48550/arxiv.2412.20380",
      "citation_count": 1,
      "content": "## **1 INTRODUCTION**\n\nQ UANTUM computing has potential to revolutionize computational capabilities, by harnessing the principles of quantum mechanics to add...",
      "data_type": "unstructured",
      "doi": "10.48550/arxiv.2412.20380",
      "id": "doi:10.48550/arxiv.2412.20380:0",
      "image_url": {
        "_page_3_Figure_2.jpeg": "https://prod-s3-vyplatform-processeddata.s3.amazonaws.com/valyu-v5/valyu-arxiv/66c00f5a-b3c7-59e3-98a8-34037dd66b7f/_page_3_Figure_2.jpeg?response-content-ty..."
      },
      "length": 5625,
      "metadata": {
        "arxiv_id": "2412.20380",
        "author_orcids": [
          "0000-0002-0035-1789"
        ],
        "best_landing_url": "http://arxiv.org/abs/2412.20380",
        "best_pdf_url": "https://arxiv.org/pdf/2412.20380",
        "content_source": "arxiv_full_text",
        "is_oa": true,
        "issn_l": "2331-8422",
        "keywords": [
          "quantum error correction"
        ],
        "language": "en",
        "license_commercial": "unknown",
        "oa_status": "green",
        "openalex_id": "W4405956147",
        "publisher": "Cornell University",
        "source_name": "arXiv",
        "topics": [
          "Quantum Computing Algorithms and Architecture"
        ],
        "work_type": "preprint"
      },
      "pmcid": "",
      "pmid": "",
      "publication_date": "2024-12-29",
      "references": "References:\n[1] : Google Quantum AI and Collaborators, \"Quantum error correction below the surface code threshold,\" *Nature*, 2024.\n[2] : P. W. Shor, \"Algori...",
      "relevance_score": 0.97,
      "source": "valyu/valyu-arxiv",
      "source_type": "paper",
      "title": "Artificial Intelligence for Quantum Error Correction: A Comprehensive Review",
      "url": "https://arxiv.org/abs/2412.20380"
    }
  ],
  "results_by_source": {
    "proprietary": 5,
    "web": 0
  },
  "total_characters": 21442
}
```

### Response fields

| Field | Meaning |
|---|---|
| `query` | The natural-language search string submitted in the request. |
| `results[].title` | The title of the paper or preprint. |
| `results[].content` | The extracted matching passage from the paper, formatted as markdown and limited to 25,000 characters. |
| `results[].doi` | The Digital Object Identifier (DOI) assigned to the document. |
| `results[].authors[]` | Name of an author who contributed to the publication. |
| `results[].citation_count` | The total number of citations received by the paper. |
| `results[].relevance_score` | The search relevance score for the passage, expressed as a float between 0 and 1. |
| `results[].publication_date` | The date the document was published or submitted, formatted as YYYY-MM-DD. |
| `results[].metadata.best_pdf_url` | A direct URL linking to the PDF version of the paper. |
| `total_characters` | The total character count across all returned result passages. |

### Notes

- The max_num_results parameter accepts an integer from 1 to 10, defaulting to 5.
- Use the included_sources parameter to restrict queries to specific databases such as valyu/valyu-arxiv, valyu/valyu-pubmed, valyu/valyu-medrxiv, valyu/valyu-biorxiv, or valyu/valyu-chemrxiv.
- Each returned passage in results[].content is capped at a maximum of 25,000 characters.
- For related medical research and study designs, consult [valyu/health-references-search](health-references-search.md).
- Data comes from Valyu and is returned as the source publishes it.

### Pricing

$0.1 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/valyu/papers-search.json`](../../../catalog/models/valyu/papers-search.json) · Store page: https://www.sandbase.ai/model/valyu/papers-search
