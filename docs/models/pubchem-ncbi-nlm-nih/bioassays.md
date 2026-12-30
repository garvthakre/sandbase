# PubChem Bioassays API: pricing, parameters and code examples

`pubchem-ncbi-nlm-nih/bioassays` · data API · PubChem · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/pubchem.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pubchem-ncbi-nlm-nih%2Fbioassays#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Which assays a compound was tested in and what they found, across all PubChem depositors including high-throughput screens ChEMBL does not curate; filter by target for one protein's results.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pubchem-ncbi-nlm-nih%2Fbioassays#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pubchem-ncbi-nlm-nih%2Fbioassays#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pubchem-ncbi-nlm-nih/bioassays", "cid": 5291}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pubchem-ncbi-nlm-nih/bioassays', {'cid': 5291})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pubchem-ncbi-nlm-nih/bioassays", {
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
	result, err := c.Run(ctx, "pubchem-ncbi-nlm-nih/bioassays", sandbase.Params{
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

Same call via the path form: `POST /v1/api/pubchem-ncbi-nlm-nih/bioassays` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cid` | number |  | A PubChem CID, instead of compound. Pass exactly one of compound or cid.  |
| `kind` | string |  | How to read compound; auto guesses from its shape. Set smiles for short SMILES that read as formulas or names ("CO").  |
| `limit` | number |  | Rows per page.  |
| `offset` | number |  | Rows to skip, from next_offset.  |
| `target` | string |  | Keep rows against this target: a protein accession (UniProt "P00519", RefSeq "NP_005148", GenBank, PDB chain "1IEP_A") or an NCBI Gene ID ("25", "GeneID:25"). Gene symbols are not accepted; look up the Gene ID in…  |
| `outcome` | string |  | Keep rows with this outcome.  |
| `compound` | string |  | The compound: a CID ("5291", "CID 5291"), a name or synonym PubChem knows exactly ("imatinib", "Ozempic", a CAS number "152459-95-5", "CHEMBL941"), an InChIKey, a SMILES, an InChI, or a…  |
| `assay_type` | string |  | Keep rows from assays of this type.  |

## Details

This API returns bioassay test records for a chemical compound in PubChem, detailing observed outcomes, target proteins, and reported activity concentrations. Queries require identifying the compound using either a PubChem CID or an identifier string such as a chemical name, SMILES, InChIKey, or CAS registry number. Results include metadata such as the assay identifier, assay type, test depositor, and literature references.

### Use cases

- Retrieve all confirmatory and primary screening assays where a compound demonstrated biological activity.
- Look up quantitative potency values such as IC50 or Ki in micromolar concentrations against a specific protein target.
- Evaluate compound selectivity by querying negative or inactive assay outcomes across different protein families.
- Trace experimental assay results back to original data depositors such as ChEMBL, NCATS, or BindingDB.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pubchem-ncbi-nlm-nih/bioassays" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"cid": 5291}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `assay_type` | string | No | Keep rows from assays of this type. |
| `cid` | number | No | A PubChem CID, instead of compound. Pass exactly one of compound or cid. |
| `compound` | string | No | The compound: a CID ("5291", "CID 5291"), a name or synonym PubChem knows exactly ("imatinib", "Ozempic", a CAS number "152459-95-5", "CHEMBL941"), an InChIKey, a SMILES, an InChI, or a pubchem.ncbi.nlm.nih.gov/compound/ URL. A name naming several compounds takes PubChem's first and warns with the others. |
| `kind` | string | No | How to read compound; auto guesses from its shape. Set smiles for short SMILES that read as formulas or names ("CO"). |
| `limit` | number | No | Rows per page. |
| `offset` | number | No | Rows to skip, from next_offset. |
| `outcome` | string | No | Keep rows with this outcome. |
| `target` | string | No | Keep rows against this target: a protein accession (UniProt "P00519", RefSeq "NP_005148", GenBank, PDB chain "1IEP_A") or an NCBI Gene ID ("25", "GeneID:25"). Gene symbols are not accepted; look up the Gene ID in gene-ncbi-nlm-nih-gov. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "compound": {
    "cid": 5291,
    "pubchem_url": "https://pubchem.ncbi.nlm.nih.gov/compound/5291",
    "title": "Imatinib"
  },
  "counts": {
    "active": 1028,
    "assays": 4668,
    "inactive": 1019,
    "inconclusive": 167,
    "probe": 0,
    "rows": 5474,
    "unspecified": 3260
  },
  "excluded": {
    "aids": [
      2061329
    ],
    "reason": "Depositor restricts commercial use: NIAID ChemDB (\"cannot be sold and is only to be used for research purposes\")",
    "rows": 1
  },
  "filters": {
    "assay_type": null,
    "outcome": "active",
    "target": null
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
  "observed_at_ms": 1798478766091,
  "offset": 0,
  "results": [
    {
      "activity_name": null,
      "activity_value_um": null,
      "aid": 121,
      "assay_name": "NCI human tumor cell line growth inhibition assay. Data for the K-562 Leukemia cell line",
      "assay_type": "confirmatory",
      "assay_url": "https://pubchem.ncbi.nlm.nih.gov/bioassay/121",
      "depositor": "DTP/NCI",
      "outcome": "active",
      "panel_member_id": null,
      "pmid": null,
      "sid": 91146949,
      "target_accession": null,
      "target_accession_type": null,
      "target_gene_id": null
    }
  ],
  "total": 1028
}
```

### Response fields

| Field | Meaning |
|---|---|
| `counts.rows` | Total count of bioassay result rows recorded for the compound across all outcomes. |
| `results[].aid` | PubChem BioAssay record identifier (AID). |
| `results[].assay_type` | Experimental classification of the assay, such as confirmatory, screening, or other. |
| `results[].outcome` | Reported activity outcome for the compound, such as active, inactive, inconclusive, probe, or unspecified. |
| `results[].activity_value_um` | Reported activity or potency measurement expressed in micromolar (µM), or null if not reported. |
| `results[].target_accession` | Accession identifier for the tested target protein, such as a RefSeq, GenBank, or UniProt code. |
| `results[].target_gene_id` | NCBI Gene ID associated with the assay target. |
| `results[].depositor` | Organization or database that submitted the bioassay dataset to PubChem. |
| `next_offset` | Row offset number to pass into subsequent requests to fetch the next page of results. |

### Notes

- Supply exactly one identifier parameter: either `cid` as a number or `compound` as a name, SMILES, InChI, InChIKey, or CAS number.
- Results filter to `active` outcomes by default; set `outcome` to another status or filter by `target` or `assay_type` to adjust the returned rows.
- Assays with terms that restrict commercial usage (such as NIAID ChemDB) are excluded from `results` and tallied under `excluded`.
- For aggregated target profiles instead of raw per-assay screening rows, use [pubchem-ncbi-nlm-nih/targets](targets.md).
- Data comes from PubChem and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pubchem-ncbi-nlm-nih/bioassays.json`](../../../catalog/models/pubchem-ncbi-nlm-nih/bioassays.json) · Store page: https://www.sandbase.ai/model/pubchem-ncbi-nlm-nih/bioassays
