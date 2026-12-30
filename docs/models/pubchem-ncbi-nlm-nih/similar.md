# PubChem Similar API: pricing, parameters and code examples

`pubchem-ncbi-nlm-nih/similar` · data API · PubChem · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/pubchem.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pubchem-ncbi-nlm-nih%2Fsimilar#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find analogues, derivatives, salts-free relatives or scaffold matches of a known compound.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pubchem-ncbi-nlm-nih%2Fsimilar#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pubchem-ncbi-nlm-nih%2Fsimilar#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pubchem-ncbi-nlm-nih/similar", "cid": 5291}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pubchem-ncbi-nlm-nih/similar', {'cid': 5291})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pubchem-ncbi-nlm-nih/similar", {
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
	result, err := c.Run(ctx, "pubchem-ncbi-nlm-nih/similar", sandbase.Params{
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

Same call via the path form: `POST /v1/api/pubchem-ncbi-nlm-nih/similar` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cid` | number |  | A PubChem CID, instead of compound. Pass exactly one of compound or cid.  |
| `kind` | string |  | How to read compound; auto guesses from its shape. Set smiles for short SMILES that read as formulas or names ("CO").  |
| `mode` | string |  | similarity: Tanimoto at or above threshold; substructure: compounds containing the query; superstructure: compounds contained in the query.  |
| `limit` | number |  | Hits to return.  |
| `compound` | string |  | The compound: a CID ("5291", "CID 5291"), a name or synonym PubChem knows exactly ("imatinib", "Ozempic", a CAS number "152459-95-5", "CHEMBL941"), an InChIKey, a SMILES, an InChI, or a…  |
| `threshold` | number |  | Minimum Tanimoto similarity in percent, similarity mode only.  |

## Details

This API returns chemical compounds structurally related to a query compound using PubChem's 2D similarity, substructure, or superstructure searches. It requires either a PubChem CID or a compound identifier such as a name, SMILES string, InChIKey, InChI, or URL. Results exclude the query compound itself and sort similarity hits by Tanimoto score in descending order.

### Use cases

- Identify chemical analogues and structural derivatives of an active drug candidate.
- Find compounds that share a core molecular scaffold via substructure matching.
- Locate simpler precursor or fragment molecules contained within a complex query structure.
- Retrieve alternate salt forms and isotopically labeled variants of a known substance.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pubchem-ncbi-nlm-nih/similar" \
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
| `limit` | number | No | Hits to return. |
| `mode` | string | No | similarity: Tanimoto at or above threshold; substructure: compounds containing the query; superstructure: compounds contained in the query. |
| `threshold` | number | No | Minimum Tanimoto similarity in percent, similarity mode only. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "capped": false,
  "hits": 2943,
  "license": {
    "attribution": "Data from PubChem, National Center for Biotechnology Information, U.S. National Library of Medicine. Cite: Kim S, Chen J, Cheng T, et al. PubChem 2025 update...",
    "name": "NCBI data policy: no NCBI restrictions; depositors' terms apply",
    "terms": "Computed properties, CIDs, InChI, SMILES and synonyms are PubChem data. cross_references are identifiers only, each with the PubChem sources that supplied it...",
    "url": "https://www.ncbi.nlm.nih.gov/home/about/policies/"
  },
  "limit": 20,
  "mode": "similarity",
  "observed_at_ms": 1798478775182,
  "query": {
    "cid": 5291,
    "kind": "cid",
    "text": "5291",
    "title": "Imatinib"
  },
  "results": [
    {
      "cid": 10435761,
      "inchikey": "KTUFNOKKBVMGRW-JVVVGQRLSA-N",
      "molecular_formula": "C29H31N7O",
      "molecular_weight": 492.6,
      "pubchem_url": "https://pubchem.ncbi.nlm.nih.gov/compound/10435761",
      "smiles": "CC1=C(C=C(C=C1)NC(=O)C2=CC=C(C=C2)CN3CCN(CC3)[11CH3])NC4=NC=CC(=N4)C5=CN=CC=C5",
      "tanimoto": 1,
      "title": "4-[(4-(111C)methylpiperazin-1-yl)methyl]-N-[4-methyl-3-[(4-pyridin-3-ylpyrimidin-2-yl)amino]phenyl]benzamide"
    }
  ],
  "scored": 2943,
  "threshold": 90
}
```

### Response fields

| Field | Meaning |
|---|---|
| `capped` | Boolean flag indicating whether the search hit the internal ceiling of 3,000 matches in PubChem. |
| `hits` | Total count of matching compounds found by PubChem for the search criteria. |
| `mode` | The search strategy applied, such as similarity, substructure, or superstructure. |
| `threshold` | Minimum Tanimoto similarity cutoff used for filtering, expressed as an integer percentage. |
| `query.cid` | PubChem Compound ID resolved for the source query structure. |
| `results[].cid` | PubChem Compound ID of the matching structurally related compound. |
| `results[].inchikey` | Standard 27-character hashed InChIKey representation of the matching compound. |
| `results[].molecular_weight` | Calculated molecular weight of the compound in grams per mole. |
| `results[].smiles` | Canonical SMILES string representing the matched chemical structure. |
| `results[].tanimoto` | Tanimoto similarity coefficient scored against the query fingerprint, normalized between 0 and 1. |

### Notes

- Pass exactly one identifier: either `cid` as a number or `compound` as a string (such as a common name, CAS number, SMILES, or InChIKey).
- Searches cap at 3,000 internal candidates; if `capped` is true, increase the `threshold` parameter to produce a fully exhaustive ranking.
- When querying structures not indexed in PubChem, provide a SMILES or InChI; matches will be returned without calculated Tanimoto scores.
- To retrieve comprehensive properties and metadata for any returned CID, query [pubchem-ncbi-nlm-nih/get](get.md).
- Data comes from PubChem and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pubchem-ncbi-nlm-nih/similar.json`](../../../catalog/models/pubchem-ncbi-nlm-nih/similar.json) · Store page: https://www.sandbase.ai/model/pubchem-ncbi-nlm-nih/similar
