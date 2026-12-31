# ClinVar Variant Search API: pricing, parameters and code examples

`clinvar-ncbi-nlm-nih/search` · data API · ClinVar · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/clinvar.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=clinvar-ncbi-nlm-nih%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find ClinVar variants and how they are classified: the pathogenic variants in a gene, those reviewed by an expert panel, ClinVar's records for an rsID or HGVS name, or the variants reported for a disease.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=clinvar-ncbi-nlm-nih%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=clinvar-ncbi-nlm-nih%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "clinvar-ncbi-nlm-nih/search", "gene": "BRCA1"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('clinvar-ncbi-nlm-nih/search', {'gene': 'BRCA1'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("clinvar-ncbi-nlm-nih/search", {
  "gene": "BRCA1"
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
	result, err := c.Run(ctx, "clinvar-ncbi-nlm-nih/search", sandbase.Params{
		"gene": "BRCA1",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/clinvar-ncbi-nlm-nih/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `gene` | string |  | HGNC gene symbol, e.g. `BRCA1`. A symbol ClinVar does not know gives an empty page.  |
| `limit` | number |  | Results per page.  |
| `query` | string |  | A variant reference (`BRCA1 c.181T>G`, `NM_007294.4:c.181T>G`, `rs28897672`, `NC_000017.11:43106486:A:C`, `VCV000017661`, `RCV000019229`, `CA001182`) or free text with Entrez ClinVar fields and AND, OR, NOT…  |
| `offset` | number |  | Zero-based index of the first result; pass `next_offset` for the next page.  |
| `condition` | string |  | Disease or phenotype name (`hereditary breast ovarian cancer`), or an ID: MedGen CUI (`C2676676`), OMIM (`OMIM:604370`), MONDO (`MONDO:0011450`), Orphanet (`ORPHA:145`) or HPO (`HP:0003002`).  |
| `min_stars` | number |  | Only variants whose aggregate review status earns at least this many stars (2 = multiple submitters without conflicts or better).  |
| `variant_type` | string |  | ClinVar variant type.  |
| `review_status` | array |  | Aggregate review status, any of these. ClinVar's star ratings: practice guideline 4; expert panel 3; multiple submitters, no conflicts 2; single submitter or conflicting 1; the rest 0.  |
| `classification` | string |  | Aggregate germline classification. `pathogenic` also matches records aggregated as `Pathogenic/Likely pathogenic`; `pathogenic_or_likely_pathogenic` matches either; `conflicting` is `Conflicting classifications of…  |
| `molecular_consequence` | string |  | Molecular consequence on any transcript.  |

## Details

This API searches ClinVar variant records and returns aggregate classifications, genomic coordinates, and associated phenotypes. Requests accept free-text queries, standard variant identifiers like HGVS or rsIDs, or structured filters such as gene symbol, condition, and review status. Each result represents an aggregated ClinVar variation record (VCV).

### Use cases

- Retrieve all pathogenic or likely pathogenic variants reported for a specific gene.
- Look up the clinical significance and review status of a variant by its HGVS expression or rsID.
- List genetic variants associated with a specific disease using condition names or ontology IDs such as OMIM, MONDO, or Orphanet.
- Filter for high-confidence variants that have been evaluated by an expert panel or practice guideline.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/clinvar-ncbi-nlm-nih/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"gene": "BRCA1"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `classification` | string | No | Aggregate germline classification. `pathogenic` also matches records aggregated as `Pathogenic/Likely pathogenic`; `pathogenic_or_likely_pathogenic` matches either; `conflicting` is `Conflicting classifications of pathogenicity`. |
| `condition` | string | No | Disease or phenotype name (`hereditary breast ovarian cancer`), or an ID: MedGen CUI (`C2676676`), OMIM (`OMIM:604370`), MONDO (`MONDO:0011450`), Orphanet (`ORPHA:145`) or HPO (`HP:0003002`). |
| `gene` | string | No | HGNC gene symbol, e.g. `BRCA1`. A symbol ClinVar does not know gives an empty page. |
| `limit` | number | No | Results per page. |
| `min_stars` | number | No | Only variants whose aggregate review status earns at least this many stars (2 = multiple submitters without conflicts or better). |
| `molecular_consequence` | string | No | Molecular consequence on any transcript. |
| `offset` | number | No | Zero-based index of the first result; pass `next_offset` for the next page. |
| `query` | string | No | A variant reference (`BRCA1 c.181T>G`, `NM_007294.4:c.181T>G`, `rs28897672`, `NC_000017.11:43106486:A:C`, `VCV000017661`, `RCV000019229`, `CA001182`) or free text with Entrez ClinVar fields and AND, OR, NOT (`BRCA2[gene] AND founder`). An HGVS name must match ClinVar's transcript version. |
| `review_status` | array<string> | No | Aggregate review status, any of these. ClinVar's star ratings: practice guideline 4; expert panel 3; multiple submitters, no conflicts 2; single submitter or conflicting 1; the rest 0. |
| `variant_type` | string | No | ClinVar variant type. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "entrez_query": "\"BRCA1\"[gene]",
  "filters": {
    "classification": null,
    "condition": null,
    "gene": "BRCA1",
    "min_stars": null,
    "molecular_consequence": null,
    "review_status": [],
    "variant_type": null
  },
  "license": {
    "attribution": "Data from ClinVar, National Center for Biotechnology Information, U.S. National Library of Medicine (https://www.ncbi.nlm.nih.gov/clinvar/). Cite ClinVar, e....",
    "disclaimer": "ClinVar's information is not intended for direct diagnostic use or medical decision-making without review by a genetics professional. NIH does not independen...",
    "name": "Public domain (NCBI)",
    "rights": "NCBI places no restrictions on the use or distribution of its molecular data; some submitters may claim rights in the data they submitted.",
    "terms_url": "https://www.ncbi.nlm.nih.gov/clinvar/docs/maintenance_use/",
    "url": "https://www.ncbi.nlm.nih.gov/home/about/policies/"
  },
  "limit": 10,
  "messages": [],
  "next_offset": 10,
  "observed_at_ms": 1798478813033,
  "offset": 0,
  "query": null,
  "query_translation": "\"BRCA1\"[gene]",
  "query_type": "none",
  "results": [
    {
      "canonical_spdi": "NC_000017.11:43094819:TT:T",
      "cdna_change": "c.711del",
      "clinical_impact": null,
      "gene_count": 1,
      "genes": [
        {
          "gene_id": "672",
          "hgnc_id": null,
          "symbol": "BRCA1"
        }
      ],
      "germline_classification": {
        "classification": "Pathogenic",
        "conditions": [
          {
            "ids": [
              "ORPHA:145"
            ],
            "name": "Breast-ovarian cancer, familial, susceptibility to, 1"
          }
        ],
        "last_evaluated": "2026-09-18",
        "review_status": "criteria provided, single submitter",
        "stars": 1
      },
      "location": {
        "grch37": {
          "chromosome": "17",
          "cytoband": "17q21.31",
          "start": 41246837,
          "stop": 41246837
        },
        "grch38": {
          "chromosome": "17",
          "cytoband": "17q21.31",
          "start": 43094820,
          "stop": 43094820
        }
      },
      "molecular_consequences": [
        "frameshift variant"
      ],
      "name": "NM_007294.4(BRCA1):c.711del (p.Glu237fs)",
      "oncogenicity": null,
      "protein_changes": [
        "E109fs"
      ],
      "record_status": "current",
      "rsids": [],
      "source_url": "https://www.ncbi.nlm.nih.gov/clinvar/variation/5042465/",
      "submission_count": 1,
      "variant_type": "Deletion",
      "variation_id": "5042465",
      "vcv_accession": "VCV005042465",
      "version": 1,
      "xrefs": []
    }
  ],
  "source_url": "https://www.ncbi.nlm.nih.gov/clinvar/?term=%22BRCA1%22%5Bgene%5D",
  "total": 16170
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | The total number of variant records matching the query and filters. |
| `next_offset` | The zero-based offset value to pass in the next request to retrieve the subsequent page of results. |
| `results[].vcv_accession` | The ClinVar Variation aggregate accession identifier, prefixed with VCV. |
| `results[].canonical_spdi` | The canonical SPDI notation representing sequence, position, deletion, and insertion on the genomic reference sequence. |
| `results[].germline_classification.classification` | The aggregate clinical interpretation of pathogenicity for germline submissions, such as Pathogenic or Benign. |
| `results[].germline_classification.stars` | ClinVar review status star rating from 0 to 4 based on the level of review and submitter consensus. |
| `results[].germline_classification.conditions[].ids` | Cross-reference identifiers for the associated phenotype, including MedGen, OMIM, MONDO, Orphanet, or HPO codes. |
| `results[].location.grch38.start` | One-based genomic start position on the GRCh38 human assembly. |
| `results[].molecular_consequences` | Sequence Ontology consequence terms describing the molecular impact across overlapping transcripts. |

### Notes

- Results are ordered by newest record first with no relevance ranking; paginate by passing the returned `next_offset` into the `offset` parameter.
- Unrecognized gene symbols, conditions, or invalid HGVS notations return an empty results list rather than broadened or fuzzy matches.
- To view individual submitter-level evidence and assertion details for a specific variant, use [clinvar-ncbi-nlm-nih/get](get.md).
- Data comes from ClinVar and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/clinvar-ncbi-nlm-nih/search.json`](../../../catalog/models/clinvar-ncbi-nlm-nih/search.json) · Store page: https://www.sandbase.ai/model/clinvar-ncbi-nlm-nih/search
