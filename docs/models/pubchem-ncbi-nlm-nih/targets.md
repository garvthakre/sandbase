# PubChem Targets API: pricing, parameters and code examples

`pubchem-ncbi-nlm-nih/targets` · data API · PubChem · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/pubchem.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pubchem-ncbi-nlm-nih%2Ftargets#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

What a compound hits: its primary and off-targets across all PubChem depositors, for target profiling or selectivity.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pubchem-ncbi-nlm-nih%2Ftargets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pubchem-ncbi-nlm-nih%2Ftargets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pubchem-ncbi-nlm-nih/targets", "cid": 5291}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pubchem-ncbi-nlm-nih/targets', {'cid': 5291})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pubchem-ncbi-nlm-nih/targets", {
  "cid": 5291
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
	result, err := c.Run(ctx, "pubchem-ncbi-nlm-nih/targets", sandbase.Params{
		"cid": 5291,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/pubchem-ncbi-nlm-nih/targets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cid` | number |  | A PubChem CID, instead of compound. Pass exactly one of compound or cid.  |
| `kind` | string |  | How to read compound; auto guesses from its shape. Set smiles for short SMILES that read as formulas or names ("CO").  |
| `limit` | number |  | Targets per page.  |
| `offset` | number |  | Targets to skip, from next_offset.  |
| `compound` | string |  | The compound: a CID ("5291", "CID 5291"), a name or synonym PubChem knows exactly ("imatinib", "Ozempic", a CAS number "152459-95-5", "CHEMBL941"), an InChIKey, a SMILES, an InChI, or a…  |

## Details

This API returns the biological protein and gene targets that a chemical compound has shown activity against in PubChem bioassays. It requires either a numeric PubChem Compound ID (CID) or a compound identifier such as a name, synonym, SMILES string, or InChIKey. Results include target accessions, NCBI Gene IDs, gene symbols, assay counts, top potency values, and PubMed citations.

### Use cases

- Profile a drug candidate against primary and secondary off-targets to evaluate selectivity.
- Map small-molecule active targets to UniProt accessions and NCBI Gene IDs for pathway enrichment analysis.
- Extract the lowest reported potency values (IC50, Kd, or Ki) and their corresponding assay IDs for a compound.
- Gather PubMed IDs for published bioassays that confirm activity against a specific target.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pubchem-ncbi-nlm-nih/targets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"cid": 5291}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cid` | number | No | A PubChem CID, instead of compound. Pass exactly one of compound or cid. |
| `compound` | string | No | The compound: a CID ("5291", "CID 5291"), a name or synonym PubChem knows exactly ("imatinib", "Ozempic", a CAS number "152459-95-5", "CHEMBL941"), an InChIKey, a SMILES, an InChI, or a pubchem.ncbi.nlm.nih.gov/compound/ URL. A name naming several compounds takes PubChem's first and warns with the others. |
| `kind` | string | No | How to read compound; auto guesses from its shape. Set smiles for short SMILES that read as formulas or names ("CO"). |
| `limit` | number | No | Targets per page. |
| `offset` | number | No | Targets to skip, from next_offset. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "active_rows": 1028,
  "compound": {
    "cid": 5291,
    "pubchem_url": "https://pubchem.ncbi.nlm.nih.gov/compound/5291",
    "title": "Imatinib"
  },
  "excluded": {
    "aids": [
      2061329
    ],
    "reason": "Depositor restricts commercial use: NIAID ChemDB (\"cannot be sold and is only to be used for research purposes\")",
    "rows": 1
  },
  "license": {
    "attribution": "Data from PubChem, National Center for Biotechnology Information, U.S. National Library of Medicine. Cite: Kim S, Chen J, Cheng T, et al. PubChem 2025 update...",
    "name": "NCBI data policy: no NCBI restrictions; depositors' terms apply",
    "terms": "Bioassay results are deposited in PubChem by the depositor named on each row, whose terms apply (ChEMBL CC BY-SA 3.0, BindingDB CC BY 3.0, IUPHAR/BPS Guide t...",
    "url": "https://www.ncbi.nlm.nih.gov/home/about/policies/"
  },
  "limit": 25,
  "matched_on": "cid",
  "next_offset": 25,
  "observed_at_ms": 1798478775187,
  "offset": 0,
  "targets": [
    {
      "accession": "P00519",
      "accession_type": "uniprot",
      "active_assays": 187,
      "active_rows": 195,
      "best_activity": {
        "activity_name": "Kd",
        "aid": 1524397,
        "value_um": 0.001
      },
      "gene_id": 25,
      "gene_name": "ABL proto-oncogene 1, non-receptor tyrosine kinase",
      "gene_symbol": "ABL1",
      "organism": "Homo sapiens (human)",
      "pmids": [
        39935096
      ],
      "protein_name": "Tyrosine-protein kinase ABL1",
      "refseq_accession": null,
      "taxonomy_id": 9606,
      "uniprot_accession": "P00519"
    }
  ],
  "total": 129,
  "untargeted_active_rows": 338
}
```

### Response fields

| Field | Meaning |
|---|---|
| `compound.cid` | The PubChem Compound ID (CID) resolved from the input. |
| `active_rows` | Total count of active bioassay result rows recorded across all targets for the compound. |
| `total` | Total number of unique targets found with active assay results. |
| `targets[].accession` | Primary sequence accession for the target, such as a UniProt or RefSeq ID. |
| `targets[].gene_symbol` | Official gene symbol for the target, such as ABL1 or KIT. |
| `targets[].gene_id` | NCBI Gene identifier corresponding to the target. |
| `targets[].best_activity.activity_name` | Measurement type for the most potent activity reported, such as Kd, IC50, or GI50. |
| `targets[].best_activity.value_um` | Concentration of the most potent activity measurement, in micromolar (µM). |
| `targets[].pmids[]` | PubMed publication identifiers linked to the bioassays for the target. |

### Notes

- Pass exactly one of 'cid' (numeric) or 'compound' (string name, InChIKey, or SMILES).
- Pagination is controlled using 'limit' and 'offset', with the next page index given by 'next_offset'.
- Compounds with no confirmed active targets return an empty targets array, while unrecognized compounds return a not_found error.
- To retrieve individual assay measurement rows and protocols for a target, pass its accession or Gene ID to [pubchem-ncbi-nlm-nih/bioassays](bioassays.md).
- Data comes from PubChem and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pubchem-ncbi-nlm-nih/targets.json`](../../../catalog/models/pubchem-ncbi-nlm-nih/targets.json) · Store page: https://www.sandbase.ai/model/pubchem-ncbi-nlm-nih/targets
