# UniProt Protein Search API: pricing, parameters and code examples

`uniprot/search` · data API · UniProt · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/uniprot.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=uniprot%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find the UniProt accession of a protein or gene ("human CD52", "insulin receptor", `gene_exact:TP53`), then call `get` for its function, subcellular location with evidence, GO terms, diseases and…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=uniprot%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=uniprot%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "uniprot/search", "query": "CD52"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('uniprot/search', {'query': 'CD52'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("uniprot/search", {
  "query": "CD52"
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
	result, err := c.Run(ctx, "uniprot/search", sandbase.Params{
		"query": "CD52",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/uniprot/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Results per page.  |
| `query` | string | yes | Free text or UniProt query syntax (uniprot.org/help/query-fields), e.g. `CD52`, `insulin receptor`, `gene_exact:TP53`, `protein_name:"CAMPATH-1 antigen"`, `cc_scl_term:SL-0039` (subcellular location term),…  |
| `cursor` | string |  | `next_cursor` from the previous page. Repeat the same query, organism, reviewed and limit with it.  |
| `organism` | string |  | Restrict to an organism: an NCBI taxonomy ID (`9606` for human, `10090` mouse, `562` E. coli with all strains) or a name (`Homo sapiens`, `human`).  |
| `reviewed` | boolean |  | true: only reviewed Swiss-Prot entries (curated, the usual choice); false: only unreviewed TrEMBL entries. Omit for both.  |

## Details

Searches the UniProtKB protein knowledgebase by free text or standard UniProt query syntax. It returns matching protein entries with their accession numbers, gene names, organism details, review status, and curated metadata. Queries can optionally be filtered by organism taxonomy or restricted to reviewed Swiss-Prot versus unreviewed TrEMBL records.

### Use cases

- Find the primary UniProt accession for a specific gene symbol or protein alias.
- Retrieve all reviewed human proteins associated with a particular disease or phenotype.
- Filter protein candidates within a specific organism taxonomy ID such as mouse or E. coli.
- Identify proteins localized to specific cellular compartments using subcellular location query terms.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/uniprot/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "CD52"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | `next_cursor` from the previous page. Repeat the same query, organism, reviewed and limit with it. |
| `limit` | number | No | Results per page. |
| `organism` | string | No | Restrict to an organism: an NCBI taxonomy ID (`9606` for human, `10090` mouse, `562` E. coli with all strains) or a name (`Homo sapiens`, `human`). |
| `query` | string | Yes | Free text or UniProt query syntax (uniprot.org/help/query-fields), e.g. `CD52`, `insulin receptor`, `gene_exact:TP53`, `protein_name:"CAMPATH-1 antigen"`, `cc_scl_term:SL-0039` (subcellular location term), `cc_disease:"Li-Fraumeni syndrome"`, `go:0005886`, `ec:2.7.11.1`, combined with AND/OR/NOT. |
| `reviewed` | boolean | No | true: only reviewed Swiss-Prot entries (curated, the usual choice); false: only unreviewed TrEMBL entries. Omit for both. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "license": {
    "attribution": "UniProt Consortium, UniProtKB release 2026_04 (https://www.uniprot.org), licensed under CC BY 4.0",
    "name": "CC BY 4.0",
    "url": "https://creativecommons.org/licenses/by/4.0/"
  },
  "limit": 10,
  "next_cursor": "67fjdpb2tj2ipm72qiqdd42csndaf4frd5cglc5gozqiv0al.e8518a0696858b7c",
  "observed_at_ms": 1798476306025,
  "query": "CD52",
  "release": "2026_04",
  "release_date": "04-November-2026",
  "results": [
    {
      "accession": "P31358",
      "annotation_score": 5,
      "entry_name": "CD52_HUMAN",
      "gene_name": "CD52",
      "gene_synonyms": [
        "CDW52"
      ],
      "length": 61,
      "license": "CC BY 4.0",
      "organism": {
        "common_name": "Human",
        "scientific_name": "Homo sapiens",
        "taxon_id": 9606
      },
      "protein_existence": "1: Evidence at protein level",
      "protein_name": "CAMPATH-1 antigen",
      "protein_synonyms": [
        "CDw52"
      ],
      "reviewed": true,
      "source_url": "https://www.uniprot.org/uniprotkb/P31358/entry",
      "subcellular_locations": [
        "Cell membrane"
      ]
    }
  ],
  "source_url": "https://www.uniprot.org/uniprotkb?query=CD52",
  "total_count": 118,
  "uniprot_query": "CD52"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | Total number of entries matching the search query across the entire database. |
| `next_cursor` | Opaque pagination string used to retrieve the next page of results. |
| `results[].accession` | Primary UniProtKB identifier for the protein entry, such as P31358. |
| `results[].entry_name` | Unique mnemonic entry name combining protein identifier and organism code, such as CD52_HUMAN. |
| `results[].gene_name` | Recommended official gene symbol associated with the protein. |
| `results[].protein_name` | Recommended standard name of the protein. |
| `results[].organism.taxon_id` | NCBI taxonomy identifier for the source organism, such as 9606 for human. |
| `results[].length` | Length of the canonical protein sequence in amino acid residues. |
| `results[].annotation_score` | Quality score of the entry's annotation on an integer scale from 1 to 5. |
| `results[].reviewed` | Boolean indicating whether the entry is curated in Swiss-Prot (true) or unreviewed in TrEMBL (false). |

### Notes

- To paginate, pass `next_cursor` as the `cursor` parameter while keeping the original `query`, `organism`, `reviewed`, and `limit` values unchanged.
- An empty `results` array represents a valid search with zero matches.
- After retrieving a protein accession, call [uniprot/get](get.md) for detailed sequence features, functional annotations, and cross-references, or use [uniprot/map-ids](map-ids.md) to convert multiple gene symbols at once.
- Data comes from UniProt and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/uniprot/search.json`](../../../catalog/models/uniprot/search.json) · Store page: https://www.sandbase.ai/model/uniprot/search
