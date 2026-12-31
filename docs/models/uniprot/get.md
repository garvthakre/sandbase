# UniProt Protein Details API: pricing, parameters and code examples

`uniprot/get` · data API · UniProt · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/uniprot.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=uniprot%2Fget#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After `search` or `map_ids` gives an accession, or when you have one: where a protein is located in the cell and on what evidence, what it does, which reaction an enzyme catalyzes and with what KM and Vmax, which…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=uniprot%2Fget#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=uniprot%2Fget#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "uniprot/get", "accession": "P31358"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('uniprot/get', {'accession': 'P31358'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("uniprot/get", {
  "accession": "P31358"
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
	result, err := c.Run(ctx, "uniprot/get", sandbase.Params{
		"accession": "P31358",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/uniprot/get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | UniProtKB entry URL, e.g. `https://www.uniprot.org/uniprotkb/P04637/entry`. Exactly one of `accession` and `url`.  |
| `accession` | string |  | UniProtKB accession (`P04637`, `A0A000`), isoform accession (`P04637-2`) or entry name (`P53_HUMAN`); case-insensitive.  |
| `include_sequence` | boolean |  | Also return the amino-acid sequence in `sequence.value`.  |
| `include_references` | boolean |  | Also return the entry's cited references in `references`: every paper or submission UniProt cites, with PubMed ID and DOI, so that `PubMed` and `Ref.N` evidence can be joined to its full citation. Off by default:…  |

## Details

Returns a single curated UniProtKB entry containing protein names, gene symbols, functional annotations, GO terms, subcellular locations, and external database cross-references. It requires either a UniProtKB accession identifier or a uniprot.org entry URL as input. Optional flags include full cited literature references and the complete amino-acid sequence.

### Use cases

- Retrieve experimental subcellular location and membrane topology details for a targeted protein.
- Look up structural and chemical database identifiers in PDB, AlphaFold, and ChEMBL using a UniProt accession.
- Inspect Gene Ontology (GO) terms alongside their associated ECO evidence codes and PubMed IDs.
- Fetch canonical gene symbols, synonyms, and organism taxonomy for an identified sequence.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/uniprot/get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"accession": "P31358"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `accession` | string | No | UniProtKB accession (`P04637`, `A0A000`), isoform accession (`P04637-2`) or entry name (`P53_HUMAN`); case-insensitive. |
| `include_references` | boolean | No | Also return the entry's cited references in `references`: every paper or submission UniProt cites, with PubMed ID and DOI, so that `PubMed` and `Ref.N` evidence can be joined to its full citation. Off by default: heavily studied entries cite hundreds. |
| `include_sequence` | boolean | No | Also return the amino-acid sequence in `sequence.value`. |
| `url` | string | No | UniProtKB entry URL, e.g. `https://www.uniprot.org/uniprotkb/P04637/entry`. Exactly one of `accession` and `url`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "accession": "P31358",
  "annotation_score": 5,
  "catalytic_activity": [],
  "cross_references": {
    "alphafold": [
      "P31358"
    ],
    "chembl": [
      "CHEMBL1912"
    ],
    "ensembl": [
      {
        "gene": "ENSG00000169442.9",
        "isoform": null,
        "protein": "ENSP00000363330.2",
        "transcript": "ENST00000374213.3"
      }
    ],
    "hgnc": [
      "HGNC:1804"
    ],
    "ncbi_gene": [
      "1043"
    ],
    "pdb": [
      {
        "chains": "E/F=27-36",
        "id": "6OBD",
        "method": "X-ray",
        "resolution": "2.20 A"
      }
    ]
  },
  "diseases": [],
  "ec_numbers": [],
  "entry_name": "CD52_HUMAN",
  "entry_version": 190,
  "function": [
    {
      "evidence": [],
      "text": "May play a role in carrying and orienting carbohydrate, as well as having a more specific role"
    }
  ],
  "gene_name": "CD52",
  "gene_synonyms": [
    "CDW52"
  ],
  "genes": [
    {
      "name": "CD52",
      "ordered_locus_names": [],
      "orf_names": [],
      "synonyms": [
        "CDW52"
      ]
    }
  ],
  "go_terms": [
    {
      "aspect": "cellular_component",
      "assigned_by": "Reactome",
      "evidence": [],
      "evidence_code": "TAS",
      "id": "GO:0005576",
      "term": "extracellular region"
    }
  ],
  "kinetics": [],
  "last_annotation_update": "2026-11-04",
  "license": {
    "attribution": "UniProt Consortium, UniProtKB release 2026_04 (https://www.uniprot.org), licensed under CC BY 4.0",
    "name": "CC BY 4.0",
    "url": "https://creativecommons.org/licenses/by/4.0/"
  },
  "observed_at_ms": 1798478817020,
  "organism": {
    "common_name": "Human",
    "lineage": [
      "Eukaryota"
    ],
    "scientific_name": "Homo sapiens",
    "taxon_id": 9606
  },
  "protein_existence": "1: Evidence at protein level",
  "protein_name": "CAMPATH-1 antigen",
  "protein_name_source": "recommended",
  "protein_synonyms": [
    "CDw52"
  ],
  "release": "2026_04",
  "release_date": "04-November-2026",
  "requested_id": "P31358",
  "reviewed": true,
  "sequence": {
    "length": 61,
    "mass_da": 6614
  },
  "source_url": "https://www.uniprot.org/uniprotkb/P31358/entry",
  "subcellular_location": [
    {
      "locations": [
        {
          "evidence": [],
          "location": "Cell membrane",
          "location_id": "SL-0039",
          "orientation": null,
          "topology": "Lipid-anchor, GPI-anchor"
        }
      ],
      "molecule": null,
      "note": null,
      "note_evidence": []
    }
  ],
  "subcellular_locations": [
    "Cell membrane"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `accession` | The canonical primary UniProtKB accession identifier for the entry. |
| `protein_name` | The recommended full protein name assigned by UniProt curators. |
| `genes[].name` | The primary gene symbol associated with the protein coding sequence. |
| `organism.taxon_id` | The NCBI Taxonomy identifier for the host organism. |
| `function[].text` | Curated free-text summary describing the biological function of the protein. |
| `go_terms[].id` | The Gene Ontology identifier, such as GO:0005886. |
| `subcellular_location[].locations[].location` | Curated cellular compartment where the protein or isoform is localized. |
| `cross_references.pdb[].id` | The 4-character Protein Data Bank (PDB) structure identifier. |
| `sequence.mass_da` | The calculated molecular mass of the protein sequence in Daltons. |

### Notes

- Provide exactly one of `accession` (such as `P04637`, `P04637-2`, or `P53_HUMAN`) or `url`; accessions from [uniprot/search](search.md) or [uniprot/map-ids](map-ids.md) are accepted.
- Secondary or merged accessions automatically resolve to the canonical current entry, while invalid or deleted IDs return a `not_found` response.
- The amino-acid sequence string is omitted by default and requires setting `include_sequence` to `true`.
- Literature references in `references` are excluded unless `include_references` is explicitly set to `true`.
- Data comes from UniProt and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/uniprot/get.json`](../../../catalog/models/uniprot/get.json) · Store page: https://www.sandbase.ai/model/uniprot/get
