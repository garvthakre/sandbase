# PubChem Compound Properties API: pricing, parameters and code examples

`pubchem-ncbi-nlm-nih/get` · data API · PubChem · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/pubchem.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pubchem-ncbi-nlm-nih%2Fget#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read a compound's identity and computed properties once you have a CID, name or structure, or to map between CAS, ChEMBL, DrugBank, UNII and ChEBI identifiers.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pubchem-ncbi-nlm-nih%2Fget#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pubchem-ncbi-nlm-nih%2Fget#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pubchem-ncbi-nlm-nih/get", "cid": 5291}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pubchem-ncbi-nlm-nih/get', {'cid': 5291})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pubchem-ncbi-nlm-nih/get", {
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
	result, err := c.Run(ctx, "pubchem-ncbi-nlm-nih/get", sandbase.Params{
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

Same call via the path form: `POST /v1/api/pubchem-ncbi-nlm-nih/get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cid` | number |  | A PubChem CID, instead of compound. Pass exactly one of compound or cid.  |
| `url` | string |  | A PubChem compound page, https://pubchem.ncbi.nlm.nih.gov/compound/5291 or /compound/Imatinib, instead of compound. Pattern: ^https?://.  |
| `kind` | string |  | How to read compound; auto guesses from its shape. Set smiles for short SMILES that read as formulas or names ("CO").  |
| `compound` | string |  | The compound: a CID ("5291", "CID 5291"), a name or synonym PubChem knows exactly ("imatinib", "Ozempic", a CAS number "152459-95-5", "CHEMBL941"), an InChIKey, a SMILES, an InChI, or a…  |
| `synonyms_limit` | number |  | Synonyms to return; synonyms.total counts them all.  |

## Details

The PubChem Get API returns detailed chemical data for a single PubChem compound, including calculated physical properties, structural representations, synonyms, and external database cross-references. It accepts a PubChem compound identifier (CID), chemical name, InChIKey, SMILES, InChI string, or a PubChem compound URL. Pass exactly one identifier using the cid, compound, or url parameter.

### Use cases

- Retrieve computed molecular descriptors such as molecular weight, XLogP, and topological polar surface area (TPSA) for a known drug or chemical.
- Map a chemical name or PubChem CID to external identifiers like CAS registry numbers, FDA UNIIs, and EC numbers.
- Obtain standardized chemical structure representations including Canonical SMILES, InChI, and InChIKey.
- Resolve a common brand or generic name to its primary IUPAC nomenclature and chemical formula.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pubchem-ncbi-nlm-nih/get" \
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
| `synonyms_limit` | number | No | Synonyms to return; synonyms.total counts them all. |
| `url` | string | No | A PubChem compound page, https://pubchem.ncbi.nlm.nih.gov/compound/5291 or /compound/Imatinib, instead of compound. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "atom_stereo_count": 0,
  "bond_stereo_count": 0,
  "charge": 0,
  "cid": 5291,
  "complexity": 706,
  "connectivity_smiles": "CC1=C(C=C(C=C1)NC(=O)C2=CC=C(C=C2)CN3CCN(CC3)C)NC4=NC=CC(=N4)C5=CN=CC=C5",
  "covalent_unit_count": 1,
  "cross_references": [
    {
      "id": "152459-95-5",
      "sources": [
        "CAS Common Chemistry"
      ],
      "type": "CAS",
      "url": "https://commonchemistry.cas.org/detail?cas_rn=152459-95-5"
    }
  ],
  "defined_atom_stereo_count": 0,
  "defined_bond_stereo_count": 0,
  "exact_mass": 493.25900864,
  "h_bond_acceptor_count": 7,
  "h_bond_donor_count": 2,
  "heavy_atom_count": 37,
  "inchi": "InChI=1S/C29H31N7O/c1-21-5-10-25(18-27(21)34-29-31-13-11-26(33-29)24-4-3-12-30-19-24)32-28(37)23-8-6-22(7-9-23)20-36-16-14-35(2)15-17-36/h3-13,18-19H,14-17,2...",
  "inchikey": "KTUFNOKKBVMGRW-UHFFFAOYSA-N",
  "isotope_atom_count": 0,
  "iupac_name": "4-[(4-methylpiperazin-1-yl)methyl]-N-[4-methyl-3-[(4-pyridin-3-ylpyrimidin-2-yl)amino]phenyl]benzamide",
  "license": {
    "attribution": "Data from PubChem, National Center for Biotechnology Information, U.S. National Library of Medicine. Cite: Kim S, Chen J, Cheng T, et al. PubChem 2025 update...",
    "name": "NCBI data policy: no NCBI restrictions; depositors' terms apply",
    "terms": "Computed properties, CIDs, InChI, SMILES and synonyms are PubChem data. cross_references are identifiers only, each with the PubChem sources that supplied it...",
    "url": "https://www.ncbi.nlm.nih.gov/home/about/policies/"
  },
  "matched_on": "cid",
  "molecular_formula": "C29H31N7O",
  "molecular_weight": 493.6,
  "monoisotopic_mass": 493.25900864,
  "observed_at_ms": 1798478769827,
  "pubchem_url": "https://pubchem.ncbi.nlm.nih.gov/compound/5291",
  "rotatable_bond_count": 7,
  "smiles": "CC1=C(C=C(C=C1)NC(=O)C2=CC=C(C=C2)CN3CCN(CC3)C)NC4=NC=CC(=N4)C5=CN=CC=C5",
  "synonyms": {
    "items": [
      "Imatinib"
    ],
    "total": 202
  },
  "title": "Imatinib",
  "tpsa": 86.3,
  "undefined_atom_stereo_count": 0,
  "undefined_bond_stereo_count": 0,
  "xlogp": 3.5
}
```

### Response fields

| Field | Meaning |
|---|---|
| `cid` | The PubChem Compound Identification number as an integer. |
| `molecular_formula` | The chemical formula representing the elemental composition of the compound. |
| `molecular_weight` | The average molecular mass of the compound in grams per mole (g/mol). |
| `xlogp` | The computed octanol-water partition coefficient representing molecular lipophilicity. |
| `tpsa` | The topological polar surface area of the molecule expressed in square angstroms (Å²). |
| `smiles` | The canonical Simplified Molecular Input Line Entry System (SMILES) string describing the structure. |
| `inchikey` | The hashed 27-character fixed-length digital representation of the compound's InChI. |
| `cross_references[].id` | The external database identifier, such as a CAS registry number, UNII, or EC number. |
| `cross_references[].sources` | A list of depository organizations or databases that supplied the cross-reference identifier. |
| `synonyms.items` | A list of known alternative names, trade names, and registry numbers for the compound. |

### Notes

- You must pass exactly one identifier via 'cid', 'compound', or 'url'; set 'kind' to 'smiles' explicitly if querying with short SMILES that resemble chemical formulas (such as 'CO').
- If a name resolves to multiple PubChem compounds, the response returns the first match along with a 'several_compounds' warning; unrecognized queries return a 'not_found' error.
- Synonym output is limited by the 'synonyms_limit' parameter, while 'synonyms.total' tracks the total count available.
- To find related structures, follow up with [pubchem-ncbi-nlm-nih/similar](similar.md), or explore biological activity via [pubchem-ncbi-nlm-nih/bioassays](bioassays.md).
- Data comes from PubChem and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pubchem-ncbi-nlm-nih/get.json`](../../../catalog/models/pubchem-ncbi-nlm-nih/get.json) · Store page: https://www.sandbase.ai/model/pubchem-ncbi-nlm-nih/get
