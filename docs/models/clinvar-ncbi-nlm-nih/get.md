# ClinVar Variant Details API: pricing, parameters and code examples

`clinvar-ncbi-nlm-nih/get` · data API · ClinVar · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/clinvar.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=clinvar-ncbi-nlm-nih%2Fget#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When you have one variant (accession, ClinVar URL, rsID or HGVS) and need its clinical classification with the evidence behind it: who submitted what, with which criteria and citations, and whether an expert panel…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=clinvar-ncbi-nlm-nih%2Fget#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=clinvar-ncbi-nlm-nih%2Fget#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "clinvar-ncbi-nlm-nih/get", "variant": "VCV000017661"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('clinvar-ncbi-nlm-nih/get', {'variant': 'VCV000017661'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("clinvar-ncbi-nlm-nih/get", {
  "variant": "VCV000017661"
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
	result, err := c.Run(ctx, "clinvar-ncbi-nlm-nih/get", sandbase.Params{
		"variant": "VCV000017661",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/clinvar-ncbi-nlm-nih/get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `variant` | string | yes | `VCV000017661`, `VCV000017661.165`, `17661`, `https://www.ncbi.nlm.nih.gov/clinvar/variation/17661/`, `rs28897672` (when it names one variation), `NM_007294.4(BRCA1):c.181T>G`, `BRCA1 c.181T>G`,…  |
| `submissions_limit` | number |  | Submissions to list; `submissions_total` counts all.  |

## Details

This API retrieves a single ClinVar variant record using identifiers such as a VCV accession, variation ID, rsID, HGVS expression, canonical SPDI, or RCV accession. It returns the aggregate clinical classifications, condition-specific RCV groupings, genomic coordinates, and detailed submitter assertions with review statuses and citations. It also includes record metadata detailing versioning, updates, and how the input identifier was resolved.

### Use cases

- Verify the consensus pathogenicity and star rating for a specific variant before clinical reporting.
- Inspect individual submitter classifications and assertion criteria to resolve conflicting interpretations.
- Retrieve PubMed IDs associated with expert panel reviews and clinical testing submissions for a variant.
- Map a variant across coordinate systems, including GRCh37, GRCh38, canonical SPDI, and transcript HGVS expressions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/clinvar-ncbi-nlm-nih/get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"variant": "VCV000017661"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `submissions_limit` | number | No | Submissions to list; `submissions_total` counts all. |
| `variant` | string | Yes | `VCV000017661`, `VCV000017661.165`, `17661`, `https://www.ncbi.nlm.nih.gov/clinvar/variation/17661/`, `rs28897672` (when it names one variation), `NM_007294.4(BRCA1):c.181T>G`, `BRCA1 c.181T>G`, `NC_000017.11:43106486:A:C`, `RCV000019229` or `CA001182`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "license": {
    "attribution": "Data from ClinVar, National Center for Biotechnology Information, U.S. National Library of Medicine (https://www.ncbi.nlm.nih.gov/clinvar/). Cite ClinVar, e....",
    "disclaimer": "ClinVar's information is not intended for direct diagnostic use or medical decision-making without review by a genetics professional. NIH does not independen...",
    "name": "Public domain (NCBI)",
    "rights": "NCBI places no restrictions on the use or distribution of its molecular data; some submitters may claim rights in the data they submitted.",
    "terms_url": "https://www.ncbi.nlm.nih.gov/clinvar/docs/maintenance_use/",
    "url": "https://www.ncbi.nlm.nih.gov/home/about/policies/"
  },
  "observed_at_ms": 1798476294875,
  "rcv_total": 14,
  "rcvs": [
    {
      "clinical_impact": null,
      "conditions": [
        {
          "ids": [
            "MedGen:C2676676"
          ],
          "name": "Breast-ovarian cancer, familial, susceptibility to, 1"
        }
      ],
      "germline_classification": {
        "classification": "Pathogenic",
        "last_evaluated": "2015-08-10",
        "review_status": "reviewed by expert panel",
        "stars": 3,
        "submission_count": 27
      },
      "oncogenicity": null,
      "rcv_accession": "RCV000019229",
      "version": 64
    }
  ],
  "record": {
    "date_created": "2015-09-29",
    "date_last_updated": "2026-12-20",
    "germline_explanation": "Pathogenic (1)",
    "most_recent_submission": "2026-12-20",
    "record_status": "current",
    "record_type": "classified",
    "replaced_by": null,
    "replaces": [],
    "submission_count": 78,
    "submitter_count": 72,
    "version": 169
  },
  "resolution": {
    "input": "VCV000017661",
    "matched_on": "vcv_accession",
    "note": null,
    "requested_version": null
  },
  "submissions": [
    {
      "assertion_method": "ENIGMA BRCA1/2 Classification Criteria (2015)",
      "classification": "Pathogenic",
      "classification_type": "germline",
      "clinical_impact_significance": null,
      "clinical_impact_type": null,
      "conditions": [
        {
          "ids": [
            "OMIM:604370"
          ],
          "name": "Breast-ovarian cancer, familial 1"
        }
      ],
      "contributes_to_aggregate": true,
      "last_evaluated": "2015-08-10",
      "methods": [
        "curation"
      ],
      "origins": [
        "germline"
      ],
      "pmids": [
        "21990134"
      ],
      "record_status": "current",
      "review_status": "reviewed by expert panel",
      "scv_accession": "SCV000244308",
      "scv_version": 1,
      "stars": 3,
      "submitted": "2015-08-17",
      "submitter": "Evidence-based Network for the Interpretation of Germline Mutant Alleles (ENIGMA)",
      "submitter_org_id": "504863"
    }
  ],
  "submissions_total": 78,
  "variant": {
    "canonical_spdi": "NC_000017.11:43106486:A:C",
    "cdna_change": "c.181T>G",
    "clinical_impact": null,
    "gene_count": 1,
    "genes": [
      {
        "gene_id": "672",
        "hgnc_id": "HGNC:1100",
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
      "last_evaluated": "2015-08-10",
      "review_status": "reviewed by expert panel",
      "stars": 3
    },
    "location": {
      "grch37": {
        "chromosome": "17",
        "cytoband": "17q21.31",
        "start": 41258504,
        "stop": 41258504
      },
      "grch38": {
        "chromosome": "17",
        "cytoband": "17q21.31",
        "start": 43106487,
        "stop": 43106487
      }
    },
    "molecular_consequences": [
      "missense variant"
    ],
    "name": "NM_007294.4(BRCA1):c.181T>G (p.Cys61Gly)",
    "oncogenicity": null,
    "protein_changes": [
      "C61G"
    ],
    "record_status": "current",
    "rsids": [
      "rs28897672"
    ],
    "source_url": "https://www.ncbi.nlm.nih.gov/clinvar/variation/17661/",
    "submission_count": 78,
    "variant_type": "single nucleotide variant",
    "variation_id": "17661",
    "vcv_accession": "VCV000017661",
    "version": 169,
    "xrefs": [
      "BRCA1-HCI:BRCA1_00099"
    ]
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `variant.vcv_accession` | The ClinVar Variation-Condition-Value accession identifier assigned to the aggregate record. |
| `variant.germline_classification.classification` | The overall aggregated germline clinical significance, such as 'Pathogenic' or 'Benign'. |
| `variant.germline_classification.stars` | The ClinVar review status level represented as an integer from 0 to 4 stars. |
| `rcvs[].rcv_accession` | The accession string identifying a condition-specific aggregated classification record. |
| `rcvs[].conditions[].ids[]` | Curated ontology and database identifiers for the associated condition, prefixed with the authority such as 'MedGen:'. |
| `submissions[].scv_accession` | The ClinVar Submitter-Condition-Value accession identifying the individual submission record. |
| `submissions[].submitter` | The name of the laboratory, clinic, or expert panel that submitted the interpretation. |
| `submissions[].pmids[]` | A list of PubMed identifiers cited as supporting evidence for the individual submission. |
| `resolution.matched_on` | The field type that successfully resolved the input identifier, such as 'vcv_accession' or 'rsid'. |
| `variant.location.grch38.start` | The 1-based integer start coordinate of the variant on the GRCh38 assembly. |

### Notes

- Accepted input values for `variant` include VCV accessions, variation IDs, full NCBI variation URLs, single-match rsIDs, HGVS strings, canonical SPDIs, and ClinGen CA IDs.
- If an rsID or HGVS expression matches multiple variations across different alleles or transcripts, the request returns an `invalid_input` error listing candidate IDs.
- The `submissions` array returns records sorted by review status and evaluation date up to the number defined by `submissions_limit`, while `submissions_total` gives the full count.
- To look up variants across genes, disease phenotypes, or classification ranges rather than a single known ID, use [ClinVar Search](search.md).
- Data comes from ClinVar and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/clinvar-ncbi-nlm-nih/get.json`](../../../catalog/models/clinvar-ncbi-nlm-nih/get.json) · Store page: https://www.sandbase.ai/model/clinvar-ncbi-nlm-nih/get
