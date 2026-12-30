# ChemicalBook Chemical & CAS Database Get Cas API: pricing, parameters and code examples

`chemicalbook/get-cas` · data API · ChemicalBook Chemical & CAS Database · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/chemicalbook-chemical-cas-database.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=chemicalbook%2Fget-cas#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Looking up full chemical identification, structure strings (SMILES/InChI), and physical/safety properties for a known CAS number like '50-78-2'.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=chemicalbook%2Fget-cas#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=chemicalbook%2Fget-cas#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "chemicalbook/get-cas", "cas_number": "50-78-2"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('chemicalbook/get-cas', {'cas_number': '50-78-2'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("chemicalbook/get-cas", {
  "cas_number": "50-78-2"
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
	result, err := c.Run(ctx, "chemicalbook/get-cas", sandbase.Params{
		"cas_number": "50-78-2",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/chemicalbook/get-cas` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cas_number` | string | yes | CAS registry number (e.g. '50-78-2' for aspirin). Pattern: ^[0-9]{2,7}-[0-9]{2}-[0-9]$.  |

## Details

This API retrieves complete chemical records from the ChemicalBook CAS database for a given CAS registry number. The response includes chemical names, identifier codes like EINECS and MDL numbers, chemical structure formats, molecular details, and documented physicochemical properties. It requires a single formatted CAS registry number as input.

### Use cases

- Retrieve SMILES, InChI, and InChIKey strings to render 2D or 3D molecular structures in cheminformatics applications.
- Verify regulatory and catalog identifiers such as EINECS and MDL numbers for chemical inventory management.
- Look up experimental and estimated physical properties like melting and boiling points for laboratory data sheets.
- Resolve a CAS number into standard substance names and molecular formulas for compound validation workflows.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/chemicalbook/get-cas" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"cas_number": "50-78-2"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cas_number` | string | Yes | CAS registry number (e.g. '50-78-2' for aspirin). Pattern: ^[0-9]{2,7}-[0-9]{2}-[0-9]$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "cas_number": "50-78-2",
  "einecs": "200-064-1",
  "inchi": "1S/C9H8O4/c1-6(10)13-8-5-3-2-4-7(8)9(11)12/h2-5H,1H3,(H,11,12)",
  "inchikey": "BSYNRYMUTXBXSQ-UHFFFAOYSA-N",
  "mdl_number": "MFCD00002430",
  "molecular_formula": "C9H8O4",
  "molecular_weight": "180.16",
  "name": "Acetylsalicylic acid",
  "properties": [
    {
      "name": "Appearance",
      "value": "Acetylsalicylic acid is a white crystalline solid with a slightly bitter taste. It is odorless but hydrolyzes in moist air to give an acetic acid odor"
    }
  ],
  "smiles": "CC(=O)Oc1ccccc1C(O)=O",
  "url": "https://www.chemicalbook.com/CASEN_50-78-2.htm"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `cas_number` | The CAS registry number of the substance in hyphenated format. |
| `name` | The primary chemical name of the substance. |
| `einecs` | The European Inventory of Existing Commercial Chemical Substances (EINECS) identifier. |
| `mdl_number` | The MDL unique chemical identifier code. |
| `molecular_formula` | The Hill-system molecular formula of the compound. |
| `molecular_weight` | The molecular weight of the substance represented as a string in g/mol. |
| `smiles` | The simplified molecular-input line-entry system (SMILES) representation of the chemical structure. |
| `inchi` | The standard IUPAC International Chemical Identifier string. |
| `inchikey` | The 27-character hashed InChIKey representation of the InChI string. |
| `properties[].name` | The label for a reported physical or chemical property, such as 'Melting point' or 'Appearance'. |

### Notes

- The `cas_number` parameter must follow the standard hyphenated CAS format: between 2 and 7 digits, followed by a hyphen, 2 digits, a hyphen, and a single check digit (`^[0-9]{2,7}-[0-9]{2}-[0-9]$`).
- Physical properties in the `properties` array provide unstructured text descriptions and may include citation notes or estimation qualifiers alongside measured values.
- If you only have a compound name or keyword instead of a CAS number, use [chemicalbook/search-chemicals](search-chemicals.md) to find matching entries first.
- Data comes from ChemicalBook Chemical & CAS Database and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/chemicalbook/get-cas.json`](../../../catalog/models/chemicalbook/get-cas.json) · Store page: https://www.sandbase.ai/model/chemicalbook/get-cas
