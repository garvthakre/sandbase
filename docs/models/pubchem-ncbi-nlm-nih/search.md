# PubChem Compound Search API: pricing, parameters and code examples

`pubchem-ncbi-nlm-nih/search` · data API · PubChem · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/pubchem.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pubchem-ncbi-nlm-nih%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to turn a drug, chemical or structure into a PubChem CID for get, similar, bioassays, targets and patents.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pubchem-ncbi-nlm-nih%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pubchem-ncbi-nlm-nih%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pubchem-ncbi-nlm-nih/search", "query": "Ozempic"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pubchem-ncbi-nlm-nih/search', {'query': 'Ozempic'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pubchem-ncbi-nlm-nih/search", {
  "query": "Ozempic"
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
	result, err := c.Run(ctx, "pubchem-ncbi-nlm-nih/search", sandbase.Params{
		"query": "Ozempic",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/pubchem-ncbi-nlm-nih/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `kind` | string |  | How to read query; auto guesses from its shape (a formula is Hill order with counts, "CO" reads as a formula, so set smiles for methanol written that way).  |
| `limit` | number |  | Compounds per page.  |
| `query` | string | yes | A name or synonym ("Ozempic", "aspirin", "152459-95-5"), SMILES ("CC(=O)OC1=CC=CC=C1C(=O)O"), InChI, InChIKey, molecular formula in Hill order ("C9H8O4") or CID.  |
| `offset` | number |  | Compounds to skip, from next_offset.  |

## Details

The PubChem Search API looks up chemical compounds in PubChem using names, synonyms, SMILES, InChI, InChIKey, molecular formulas, or PubChem CIDs. It returns matching compound records containing molecular formulas, weights, computed chemical properties, structural identifiers, and CIDs. The query string is required, while input type hints and pagination controls are optional.

### Use cases

- Resolve a drug brand name or CAS registry number into a standard PubChem CID for downstream database queries.
- Retrieve the exact 2D structure (SMILES) and InChIKey for a known chemical name or molecular formula.
- Fetch computed physical and chemical properties like molecular weight, XLogP, and TPSA for a specific chemical input.
- Identify all compound records registered under an exact molecular formula written in Hill system order.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pubchem-ncbi-nlm-nih/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Ozempic"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `kind` | string | No | How to read query; auto guesses from its shape (a formula is Hill order with counts, "CO" reads as a formula, so set smiles for methanol written that way). |
| `limit` | number | No | Compounds per page. |
| `offset` | number | No | Compounds to skip, from next_offset. |
| `query` | string | Yes | A name or synonym ("Ozempic", "aspirin", "152459-95-5"), SMILES ("CC(=O)OC1=CC=CC=C1C(=O)O"), InChI, InChIKey, molecular formula in Hill order ("C9H8O4") or CID. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "kind": "name",
  "license": {
    "attribution": "Data from PubChem, National Center for Biotechnology Information, U.S. National Library of Medicine. Cite: Kim S, Chen J, Cheng T, et al. PubChem 2025 update...",
    "name": "NCBI data policy: no NCBI restrictions; depositors' terms apply",
    "terms": "Computed properties, CIDs, InChI, SMILES and synonyms are PubChem data. cross_references are identifiers only, each with the PubChem sources that supplied it...",
    "url": "https://www.ncbi.nlm.nih.gov/home/about/policies/"
  },
  "limit": 10,
  "next_offset": null,
  "observed_at_ms": 1798476208392,
  "offset": 0,
  "query": "Ozempic",
  "results": [
    {
      "cid": 56843331,
      "exact_mass": 4112.1187318,
      "inchikey": "DLSWIYLPEUIQAV-CCUURXOWSA-N",
      "matched_on": "name",
      "molecular_formula": "C187H291N45O59",
      "molecular_weight": 4114,
      "pubchem_url": "https://pubchem.ncbi.nlm.nih.gov/compound/56843331",
      "smiles": "CC[C@H](C)[C@@H](C(=O)N[C@@H](C)C(=O)N[C@@H](CC1=CNC2=CC=CC=C21)C(=O)N[C@@H](CC(C)C)C(=O)N[C@@H](C(C)C)C(=O)N[C@@H](CCCNC(=N)N)C(=O)NCC(=O)N[C@@H](CCCNC(=N)N...",
      "title": "Semaglutide",
      "tpsa": 1650,
      "xlogp": -5.8
    }
  ],
  "total": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `kind` | The query type used to perform the search, either detected automatically or specified in the request. |
| `total` | The total number of compound records matching the search query. |
| `results[].cid` | The PubChem Compound Identification number (CID) assigned to the compound. |
| `results[].title` | The preferred or standard chemical name for the compound record. |
| `results[].matched_on` | The field or mechanism that triggered the match, such as 'name'. |
| `results[].molecular_formula` | The chemical formula of the compound represented in standard Hill system notation. |
| `results[].molecular_weight` | The molecular weight of the compound in grams per mole (g/mol). |
| `results[].exact_mass` | The computed exact monoisotopic mass of the compound in atomic mass units (Da). |
| `results[].smiles` | The canonical or isomeric SMILES string representing the 2D chemical structure. |
| `results[].xlogp` | The computed octanol-water partition coefficient indicating compound lipophilicity. |

### Notes

- Use the returned CID with [pubchem-ncbi-nlm-nih/get](get.md) for full record details, or [pubchem-ncbi-nlm-nih/similar](similar.md) to find structurally related compounds.
- When query input is ambiguous (for example, 'CO' representing carbon monoxide as a formula versus methanol in SMILES notation), set `kind` explicitly instead of relying on 'auto'.
- Pagination is controlled using `limit` and `offset`; pass the integer from `next_offset` into subsequent requests until it returns null.
- Unknown names, unrecognized formulas, and structures not present in PubChem return an empty results list, while an unparseable SMILES or InChI string generates an invalid_input error.
- Data comes from PubChem and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pubchem-ncbi-nlm-nih/search.json`](../../../catalog/models/pubchem-ncbi-nlm-nih/search.json) · Store page: https://www.sandbase.ai/model/pubchem-ncbi-nlm-nih/search
