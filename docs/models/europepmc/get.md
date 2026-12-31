# Europe PMC Publication Metadata API: pricing, parameters and code examples

`europepmc/get` · data API · Europe PMC · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/europe-pmc.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=europepmc%2Fget#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read one paper's abstract and metadata, check whether it was retracted or has a published version, or find which grants funded it.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=europepmc%2Fget#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=europepmc%2Fget#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "europepmc/get", "id": "PMC3257301"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('europepmc/get', {'id': 'PMC3257301'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("europepmc/get", {
  "id": "PMC3257301"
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
	result, err := c.Run(ctx, "europepmc/get", sandbase.Params{
		"id": "PMC3257301",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/europepmc/get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string |  | PMID (`9500320`), PMCID (`PMC3257301`), Europe PMC preprint ID (`PPR1105504`), DOI (`10.1371/journal.ppat.1002485`, also `doi:...`) or a SOURCE:ID from `search`. Give `id` or `url`.  |
| `url` | string |  | An article URL instead of `id`: europepmc.org (`/article/MED/9500320`, `/abstract/MED/...`, `/articles/PMC3257301`), pubmed.ncbi.nlm.nih.gov, pmc.ncbi.nlm.nih.gov, doi.org, biorxiv.org or medrxiv.org.  |

## Details

This endpoint returns comprehensive metadata for a single scientific article or preprint indexed in Europe PMC, including its title, abstract, authors, affiliations, citations, and funding grants. It requires either an identifier such as a PMID, PMCID, Europe PMC preprint ID, or DOI, or a direct article URL from a supported academic platform.

### Use cases

- Retrieve the full abstract, keywords, and author affiliations for a paper using its DOI or PubMed ID.
- Verify whether a publication has been formally retracted or linked to subsequent corrections.
- Identify the funding agencies and grant numbers associated with a research study.
- Check open access availability and locate direct links to HTML and PDF full-text copies.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/europepmc/get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "PMC3257301"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | No | PMID (`9500320`), PMCID (`PMC3257301`), Europe PMC preprint ID (`PPR1105504`), DOI (`10.1371/journal.ppat.1002485`, also `doi:...`) or a SOURCE:ID from `search`. Give `id` or `url`. |
| `url` | string | No | An article URL instead of `id`: europepmc.org (`/article/MED/9500320`, `/abstract/MED/...`, `/articles/PMC3257301`), pubmed.ncbi.nlm.nih.gov, pmc.ncbi.nlm.nih.gov, doi.org, biorxiv.org or medrxiv.org. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "abstract": "Like many organisms the fungal pathogen Candida albicans senses changes in the environmental CO(2) concentration. This response involves two major proteins: ...",
  "attribution": {
    "terms_url": "https://www.ebi.ac.uk/about/terms-of-use",
    "text": "Europe PMC (https://europepmc.org), EMBL-EBI. Cite: Europe PMC in 2023, Nucleic Acids Research 52(D1):D1668-D1676 (2024), https://doi.org/10.1093/nar/gkad1085"
  },
  "author_count": 12,
  "authors": [
    {
      "affiliations": [
        "School of Biosciences, University of Kent, Canterbury, United Kingdom."
      ],
      "name": "Cottier F",
      "orcid": null
    }
  ],
  "chemicals": [
    {
      "name": "YTA12 protein, S cerevisiae",
      "registry_number": "EC 3.6.1.-"
    }
  ],
  "cited_by_count": 47,
  "database_links": [],
  "doi": "10.1371/journal.ppat.1002485",
  "europepmc_url": "https://europepmc.org/article/MED/22253597",
  "full_text": "available",
  "full_text_links": [
    {
      "availability": "Subscription required",
      "format": "doi",
      "site": "DOI",
      "url": "https://doi.org/10.1371/journal.ppat.1002485"
    }
  ],
  "grants": [
    {
      "agency": "NIAID NIH HHS",
      "grant_id": "R21 AI071134"
    }
  ],
  "has_references": true,
  "id": "MED:22253597",
  "journal": {
    "abbreviation": "PLoS Pathog",
    "essn": "1553-7374",
    "issn": "1553-7366",
    "issue": "1",
    "pages": "e1002485",
    "title": "PLoS pathogens",
    "volume": "8"
  },
  "keywords": [],
  "language": "eng",
  "license": {
    "commercial_reuse": true,
    "name": "CC BY"
  },
  "mesh_terms": [
    {
      "descriptor": "Phagosomes",
      "major_topic": false,
      "qualifiers": [
        "genetics"
      ]
    }
  ],
  "observed_at_ms": 1797262622175,
  "open_access": true,
  "pmcid": "PMC3257301",
  "pmid": "22253597",
  "publication_date": "2012-01-12",
  "publication_types": [
    "Research Support, Non-U.S. Gov't"
  ],
  "publisher": null,
  "related": [],
  "retracted": false,
  "source": "pubmed",
  "text_mined_accession_types": [],
  "title": "The bZIP transcription factor Rca1p is a central regulator of a novel CO₂ sensing pathway in yeast.",
  "version": null,
  "year": 2012
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The title of the article or preprint. |
| `abstract` | The complete abstract text of the publication. |
| `authors[].orcid` | The 16-character ORCID identifier associated with the author, or null if unavailable. |
| `cited_by_count` | The total number of citations received by the paper within Europe PMC. |
| `retracted` | Boolean indicating whether the publication has been retracted. |
| `full_text` | Availability state of the complete text in Europe PMC, such as "available". |
| `full_text_links[].url` | Direct URL to access or download the paper via DOI, publisher site, or Europe PMC. |
| `grants[].grant_id` | The reference code or identifier assigned by the funding agency to the grant. |
| `journal.title` | The formal title of the journal in which the article was published. |

### Notes

- Requests must include either an `id` (PMID, PMCID, preprint ID, DOI, or `SOURCE:ID` from [europepmc/search](search.md)) or a supported repository `url`.
- If the provided identifier or URL cannot be resolved to an indexed record, the endpoint returns a `not_found` error.
- When `full_text` is "available", the complete document body can be retrieved via [europepmc/full-text](full-text.md).
- Data comes from Europe PMC and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/europepmc/get.json`](../../../catalog/models/europepmc/get.json) · Store page: https://www.sandbase.ai/model/europepmc/get
