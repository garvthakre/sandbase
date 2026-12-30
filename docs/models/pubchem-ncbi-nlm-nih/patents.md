# PubChem Patents API: pricing, parameters and code examples

`pubchem-ncbi-nlm-nih/patents` · data API · PubChem · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/pubchem.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pubchem-ncbi-nlm-nih%2Fpatents#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Which patents mention a compound, how its patenting spreads across offices, or a list of publication numbers to read on Google Patents.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pubchem-ncbi-nlm-nih%2Fpatents#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pubchem-ncbi-nlm-nih%2Fpatents#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pubchem-ncbi-nlm-nih/patents", "cid": 56843331}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pubchem-ncbi-nlm-nih/patents', {'cid': 56843331})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pubchem-ncbi-nlm-nih/patents", {
  "cid": 56843331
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
	result, err := c.Run(ctx, "pubchem-ncbi-nlm-nih/patents", sandbase.Params{
		"cid": 56843331,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/pubchem-ncbi-nlm-nih/patents` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cid` | number |  | A PubChem CID, instead of compound. Pass exactly one of compound or cid.  |
| `kind` | string |  | How to read compound; auto guesses from its shape. Set smiles for short SMILES that read as formulas or names ("CO").  |
| `limit` | number |  | Publications per page.  |
| `offset` | number |  | Publications to skip, from next_offset.  |
| `country` | array |  | Keep publications from these offices: two-letter codes such as US, EP, WO, CN, JP, KR.  |
| `compound` | string |  | The compound: a CID ("5291", "CID 5291"), a name or synonym PubChem knows exactly ("imatinib", "Ozempic", a CAS number "152459-95-5", "CHEMBL941"), an InChIKey, a SMILES, an InChI, or a…  |

## Details

This API returns patent publications linked to a chemical compound in PubChem, providing publication numbers, patent offices, kind codes, links to Google Patents, and breakdown counts by country office. It requires either a numeric PubChem Compound ID (`cid`) or a compound descriptor string (`compound`), such as a chemical name, CAS number, InChIKey, or SMILES.

### Use cases

- Compile a list of patent publication numbers associated with a specific active pharmaceutical ingredient.
- Analyze the geographic spread of patent filings for a chemical across offices such as the USPTO, EPO, and WIPO.
- Retrieve direct Google Patents links to access full patent documents for a compound.
- Screen existing patent filing volumes to support preliminary freedom-to-operate or prior art research.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pubchem-ncbi-nlm-nih/patents" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"cid": 56843331}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cid` | number | No | A PubChem CID, instead of compound. Pass exactly one of compound or cid. |
| `compound` | string | No | The compound: a CID ("5291", "CID 5291"), a name or synonym PubChem knows exactly ("imatinib", "Ozempic", a CAS number "152459-95-5", "CHEMBL941"), an InChIKey, a SMILES, an InChI, or a pubchem.ncbi.nlm.nih.gov/compound/ URL. A name naming several compounds takes PubChem's first and warns with the others. |
| `country` | array<string> | No | Keep publications from these offices: two-letter codes such as US, EP, WO, CN, JP, KR. |
| `kind` | string | No | How to read compound; auto guesses from its shape. Set smiles for short SMILES that read as formulas or names ("CO"). |
| `limit` | number | No | Publications per page. |
| `offset` | number | No | Publications to skip, from next_offset. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "by_country": [
    {
      "count": 3127,
      "country": "US"
    }
  ],
  "compound": {
    "cid": 56843331,
    "pubchem_url": "https://pubchem.ncbi.nlm.nih.gov/compound/56843331",
    "title": "Semaglutide"
  },
  "countries": [],
  "license": {
    "attribution": "Data from PubChem, National Center for Biotechnology Information, U.S. National Library of Medicine. Cite: Kim S, Chen J, Cheng T, et al. PubChem 2025 update...",
    "name": "NCBI data policy: no NCBI restrictions; depositors' terms apply",
    "terms": "Patent publication numbers are public identifiers. PubChem's compound-to-patent links are deposited by Google Patents (\"Google Patents Research Data\" by Goog...",
    "url": "https://www.ncbi.nlm.nih.gov/home/about/policies/"
  },
  "limit": 50,
  "linked_ids": 7715,
  "matched_on": "cid",
  "matching": 7699,
  "next_offset": 50,
  "observed_at_ms": 1798478768751,
  "offset": 0,
  "order": "WO, US, EP, then other offices alphabetically; within an office by publication number descending, then kind code",
  "patents": [
    {
      "country": "WO",
      "google_patents_url": "https://patents.google.com/patent/WO2026193483A1",
      "id": "WO-2026193483-A1",
      "kind": "A1",
      "number": "2026193483",
      "pubchem_url": "https://pubchem.ncbi.nlm.nih.gov/patent/WO-2026193483-A1"
    }
  ],
  "total": 7699
}
```

### Response fields

| Field | Meaning |
|---|---|
| `compound.cid` | The PubChem Compound Identification number associated with the query. |
| `compound.title` | The primary chemical name or title of the compound recorded in PubChem. |
| `by_country[].country` | The two-letter patent authority or office code, such as US, EP, or WO. |
| `by_country[].count` | The total number of linked patent publications filed with the corresponding patent office. |
| `patents[].id` | The complete patent publication identifier combining the office code, publication number, and kind code (e.g., WO-2026193483-A1). |
| `patents[].kind` | The patent publication kind code designating document stage or type (e.g., A1, A2). |
| `patents[].google_patents_url` | The direct web URL to inspect the publication on Google Patents. |
| `total` | The total number of patent publications matching the query and filter criteria. |
| `next_offset` | The numeric offset value to pass into the next request to retrieve the subsequent page of patents. |

### Notes

- You must pass exactly one identifier: either `cid` as an integer or `compound` as a string (such as an exact chemical name, CAS number, SMILES, or InChIKey).
- Responses return patent metadata, publication numbers, and links only; full patent claims, abstracts, and body text are not included.
- Compounds with high patent volume can return tens of thousands of records; use `limit` and `offset` alongside `next_offset` to paginate, or filter by specific jurisdictions using `country`.
- If you need to verify or look up a chemical identifier before fetching patent records, query [pubchem-ncbi-nlm-nih/search](search.md).
- Data comes from PubChem and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pubchem-ncbi-nlm-nih/patents.json`](../../../catalog/models/pubchem-ncbi-nlm-nih/patents.json) · Store page: https://www.sandbase.ai/model/pubchem-ncbi-nlm-nih/patents
