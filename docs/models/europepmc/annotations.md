# Europe PMC Annotations API: pricing, parameters and code examples

`europepmc/annotations` · data API · Europe PMC · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/europe-pmc.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=europepmc%2Fannotations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get text-mined biomedical annotations and relationships from Europe PMC research articles by article ID or URL, filtered by section and entity type.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=europepmc%2Fannotations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=europepmc%2Fannotations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "europepmc/annotations", "id": "PMC3257301"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('europepmc/annotations', {'id': 'PMC3257301'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("europepmc/annotations", {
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
	result, err := c.Run(ctx, "europepmc/annotations", sandbase.Params{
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

Same call via the path form: `POST /v1/api/europepmc/annotations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string |  | PMID (`9500320`), PMCID (`PMC3257301`), Europe PMC preprint ID (`PPR1105504`), DOI (`10.1371/journal.ppat.1002485`, also `doi:...`) or a SOURCE:ID from `search`. Give `id` or `url`.  |
| `url` | string |  | An article URL instead of `id`: europepmc.org (`/article/MED/9500320`, `/abstract/MED/...`, `/articles/PMC3257301`), pubmed.ncbi.nlm.nih.gov, pmc.ncbi.nlm.nih.gov, doi.org, biorxiv.org or medrxiv.org.  |
| `limit` | number |  | Most entities, and most relationships, returned.  |
| `types` | array |  | Annotation types to return; all when omitted. `gene_disease`, `gene_drug`, `disease_drug` and `gene_function` are relationships.  |
| `sections` | array |  | Only annotations located in these sections (exact spellings: `title`, `abstract`, `introduction`, `methods`, `results`, `discussion`, `conclusions`, `figures`, `tables`, `supplementary`, `acknowledgements`,…  |

## Details

Returns text-mined biomedical annotations and relationships extracted from a single research article in the Europe PMC database, grounded to external identifiers like UniProt, NCBI Taxonomy, and EFO. It requires either an article identifier (PMID, PMCID, preprint ID, DOI, or Europe PMC source ID) or an article URL. Results can be filtered by specific entity types and article sections.

### Use cases

- Extract UniProt or Ensembl gene and protein IDs mentioned in a paper to query downstream biological databases.
- Identify experimental organisms and chemical compounds cited specifically within the methods section of a study.
- Mine gene-disease and disease-drug relationships with their supporting source sentences for knowledge graph construction.
- Retrieve accession numbers and ontology terms across abstracts and open-access full-text articles.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/europepmc/annotations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "PMC3257301"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | No | PMID (`9500320`), PMCID (`PMC3257301`), Europe PMC preprint ID (`PPR1105504`), DOI (`10.1371/journal.ppat.1002485`, also `doi:...`) or a SOURCE:ID from `search`. Give `id` or `url`. |
| `limit` | number | No | Most entities, and most relationships, returned. |
| `sections` | array<string> | No | Only annotations located in these sections (exact spellings: `title`, `abstract`, `introduction`, `methods`, `results`, `discussion`, `conclusions`, `figures`, `tables`, `supplementary`, `acknowledgements`, `references`, `other`); annotations without a location are then left out. |
| `types` | array<string> | No | Annotation types to return; all when omitted. `gene_disease`, `gene_drug`, `disease_drug` and `gene_function` are relationships. |
| `url` | string | No | An article URL instead of `id`: europepmc.org (`/article/MED/9500320`, `/abstract/MED/...`, `/articles/PMC3257301`), pubmed.ncbi.nlm.nih.gov, pmc.ncbi.nlm.nih.gov, doi.org, biorxiv.org or medrxiv.org. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "article": {
    "doi": "10.1371/journal.ppat.1002485",
    "europepmc_url": "https://europepmc.org/article/MED/22253597",
    "full_text": "available",
    "id": "MED:22253597",
    "license": {
      "commercial_reuse": true,
      "name": "CC BY"
    },
    "pmcid": "PMC3257301",
    "pmid": "22253597",
    "source": "pubmed",
    "title": "The bZIP transcription factor Rca1p is a central regulator of a novel CO₂ sensing pathway in yeast."
  },
  "attribution": {
    "terms_url": "https://europepmc.org/AnnotationsSubmission",
    "text": "Text-mined annotations from the Europe PMC annotations platform (Europe PMC, HES-SO / SIB Text Mining for Elixir, Open Targets Platform), published by Europe..."
  },
  "entities": [
    {
      "database": "uniprot",
      "example": "YPD of strains RCA1/ rca1 Δ+",
      "identifier": "P40341",
      "matched_text": [
        "RCA1"
      ],
      "mentions": 53,
      "name": "YM9582.14C",
      "sections": [
        "methods"
      ],
      "type": "genes_proteins",
      "uri": "https://www.uniprot.org/uniprotkb/P40341/entry"
    }
  ],
  "limit": 25,
  "observed_at_ms": 1797262617059,
  "providers": [
    "Europe PMC"
  ],
  "relations": [
    {
      "entities": [
        {
          "database": "uniprot",
          "identifier": "P40341",
          "name": "Rca1p appears to regulate cellular metabolism in response to CO(2) availability in environments as diverse as the phagosome, yeast communities or liquid cult...",
          "uri": "https://www.uniprot.org/uniprot/P40341"
        }
      ],
      "provider": "HES-SO / SIB Text Mining for Elixir",
      "section": "abstract",
      "text": "Rca1p appears to regulate cellular metabolism in response to CO(2) availability in environments as diverse as the phagosome, yeast communities or liquid cult...",
      "type": "gene_function"
    }
  ],
  "sections": null,
  "text_withheld": false,
  "total_entities": 134,
  "total_relations": 2,
  "types": [
    "genes_proteins"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `article.pmcid` | The PubMed Central identifier for the article. |
| `article.license.commercial_reuse` | Boolean indicating whether the article's license allows commercial reuse. |
| `entities[].database` | The external database used to ground the entity, such as uniprot or ncbi_taxonomy. |
| `entities[].identifier` | The database accession ID or taxonomy code for the recognized entity. |
| `entities[].mentions` | The total number of times the entity appears across the processed article text. |
| `entities[].sections[]` | Document sections where the entity was identified, such as abstract, methods, or results. |
| `relations[].type` | The relationship category, such as gene_function, gene_disease, or disease_drug. |
| `relations[].text` | The exact sentence from the article text asserting the relationship. |
| `text_withheld` | Boolean flag indicating if body sentences and context were omitted due to commercial reuse licensing restrictions. |
| `total_entities` | The total count of unique grounded entities found before applying response limits. |

### Notes

- Use either `id` (accepting PMID, PMCID, DOI, preprint ID, or source ID) or `url` (accepting PubMed, PMC, Europe PMC, bioRxiv, or medRxiv URLs) to identify the article.
- If an article's license does not permit commercial reuse, `text_withheld` is set to `true`, and context sentences outside the title and abstract are omitted while identifiers remain intact.
- Pair this endpoint with [europepmc/search](search.md) to discover candidate article IDs or [europepmc/get](get.md) to fetch complete article metadata.
- Data comes from Europe PMC and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/europepmc/annotations.json`](../../../catalog/models/europepmc/annotations.json) · Store page: https://www.sandbase.ai/model/europepmc/annotations
