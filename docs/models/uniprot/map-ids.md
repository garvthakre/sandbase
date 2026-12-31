# UniProt ID Mapping API: pricing, parameters and code examples

`uniprot/map-ids` · data API · UniProt · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/uniprot.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=uniprot%2Fmap-ids#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look up UniProtKB accessions from external database IDs or gene symbols. Pass source types, organism filters, and ID lists to receive matched entries.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=uniprot%2Fmap-ids#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=uniprot%2Fmap-ids#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "uniprot/map-ids", "ids": ["TP53", "CD52"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('uniprot/map-ids', {'ids': ['TP53', 'CD52']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("uniprot/map-ids", {
  "ids": [
    "TP53",
    "CD52"
  ]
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
	result, err := c.Run(ctx, "uniprot/map-ids", sandbase.Params{
		"ids": []any{"TP53", "CD52"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/uniprot/map-ids` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `ids` | array | yes | Identifiers of one kind, e.g. `["TP53", "CD52"]` or `["ENSG00000141510"]`.  |
| `from` | string |  | Kind of the identifiers: `gene` (gene symbols and synonyms), `ensembl` (ENSG/ENST/ENSP IDs), `ncbi_gene` (Entrez Gene IDs such as `7157`), `pdb` (4-character PDB IDs), `chembl` (ChEMBL target IDs).  |
| `organism` | string |  | Restrict to an organism: NCBI taxonomy ID (`9606` human, `10090` mouse) or name. Strongly recommended for gene symbols.  |
| `reviewed_only` | boolean |  | Only reviewed Swiss-Prot entries (default). false also returns unreviewed TrEMBL entries, which can be many per gene.  |

## Details

This API maps up to 50 gene symbols or external database identifiers to their corresponding UniProtKB accessions. It accepts a list of identifiers, the identifier source type, and an optional organism filter. It returns matching UniProt entries, details on which attribute matched, and a list of any unmatched input values.

### Use cases

- Translate gene symbols from expression matrices into UniProtKB accessions for downstream analysis.
- Map Ensembl gene, transcript, or protein IDs to canonical protein records.
- Resolve PDB structure identifiers or ChEMBL target IDs to their primary protein accessions.
- Convert Entrez Gene identifiers from NCBI datasets into UniProt accessions filtered by taxon.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/uniprot/map-ids" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"from": "gene", "ids": ["TP53", "CD52"], "organism": "9606"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `from` | string | No | Kind of the identifiers: `gene` (gene symbols and synonyms), `ensembl` (ENSG/ENST/ENSP IDs), `ncbi_gene` (Entrez Gene IDs such as `7157`), `pdb` (4-character PDB IDs), `chembl` (ChEMBL target IDs). |
| `ids` | array<string> | Yes | Identifiers of one kind, e.g. `["TP53", "CD52"]` or `["ENSG00000141510"]`. |
| `organism` | string | No | Restrict to an organism: NCBI taxonomy ID (`9606` human, `10090` mouse) or name. Strongly recommended for gene symbols. |
| `reviewed_only` | boolean | No | Only reviewed Swiss-Prot entries (default). false also returns unreviewed TrEMBL entries, which can be many per gene. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "from": "gene",
  "license": {
    "attribution": "UniProt Consortium, UniProtKB release 2026_04 (https://www.uniprot.org), licensed under CC BY 4.0",
    "name": "CC BY 4.0",
    "url": "https://creativecommons.org/licenses/by/4.0/"
  },
  "mappings": [
    {
      "input": "TP53",
      "matches": [
        {
          "accession": "P04637",
          "entry_name": "P53_HUMAN",
          "gene_name": "TP53",
          "license": "CC BY 4.0",
          "matched_on": "gene_name",
          "organism": {
            "common_name": "Human",
            "scientific_name": "Homo sapiens",
            "taxon_id": 9606
          },
          "protein_name": "Cellular tumor antigen p53",
          "reviewed": true,
          "source_url": "https://www.uniprot.org/uniprotkb/P04637/entry"
        }
      ]
    }
  ],
  "matched_count": 2,
  "observed_at_ms": 1798478820600,
  "organism": "9606",
  "release": "2026_04",
  "release_date": "04-November-2026",
  "reviewed_only": true,
  "total_count": 2,
  "uniprot_query": "(gene_exact:\"TP53\" OR gene_exact:\"CD52\") AND taxonomy_id:9606 AND reviewed:true",
  "unmatched": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `from` | The type of input identifier supplied in the request, such as `gene`, `ensembl`, `ncbi_gene`, `pdb`, or `chembl`. |
| `mappings[].input` | The exact input identifier string that was queried. |
| `mappings[].matches[].accession` | The primary UniProtKB accession assigned to the matching entry. |
| `mappings[].matches[].entry_name` | The unique mnemonic entry identifier in UniProtKB, such as P53_HUMAN. |
| `mappings[].matches[].matched_on` | The specific field or cross-reference type that matched the query, such as primary gene name or synonym. |
| `mappings[].matches[].reviewed` | Boolean flag indicating whether the entry belongs to reviewed Swiss-Prot (true) or unreviewed TrEMBL (false). |
| `mappings[].matches[].organism.taxon_id` | NCBI taxonomy ID of the organism associated with the matched protein. |
| `matched_count` | The number of submitted identifiers that successfully resolved to at least one UniProtKB entry. |
| `unmatched` | An array containing any input identifiers that failed to match any UniProtKB record. |

### Notes

- Accepts a maximum of 50 identifiers per call in the `ids` array.
- Specifying an `organism` parameter (like `9606` for human) is strongly recommended when querying gene symbols because symbols often repeat across species.
- By default, `reviewed_only` is true to return only Swiss-Prot entries; set it to false to include unreviewed TrEMBL records.
- Use resolved accessions to fetch full protein records with [uniprot/get](get.md).
- Data comes from UniProt and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/uniprot/map-ids.json`](../../../catalog/models/uniprot/map-ids.json) · Store page: https://www.sandbase.ai/model/uniprot/map-ids
