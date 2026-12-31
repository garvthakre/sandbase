# NCBI GEO Accession Search API: pricing, parameters and code examples

`geo-ncbi-nlm-nih/search` · data API · NCBI GEO · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ncbi-geo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=geo-ncbi-nlm-nih%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find GEO accessions for a disease, gene, tissue, organism, assay or platform; then call `series` for the design, samples and files of a GSE, `sample` for one GSM's characteristics and protocols, or…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=geo-ncbi-nlm-nih%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=geo-ncbi-nlm-nih%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "geo-ncbi-nlm-nih/search"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('geo-ncbi-nlm-nih/search', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("geo-ncbi-nlm-nih/search", {});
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
	result, err := c.Run(ctx, "geo-ncbi-nlm-nih/search", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/geo-ncbi-nlm-nih/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Results per page.  |
| `query` | string |  | Entrez query over GEO DataSets: free text or field-tagged terms such as `brca1[Gene Name]`, `liver[Title]`, `smith j[Author]`, with AND/OR/NOT. Optional when a filter is given.  |
| `offset` | number |  | Zero-based index of the first result.  |
| `max_date` | string |  | Latest release (public) date, same forms as `min_date`. Pattern: ^[0-9]{4}(/[0-9]{2}(/[0-9]{2})?)?$.  |
| `min_date` | string |  | Earliest release (public) date, `YYYY`, `YYYY/MM` or `YYYY/MM/DD`. Pattern: ^[0-9]{4}(/[0-9]{2}(/[0-9]{2})?)?$.  |
| `organism` | string |  | Organism, scientific or common name (`Homo sapiens`, `mouse`); includes sub-taxa.  |
| `platform` | string |  | Platform accession (`GPL570`); restricts results to records using that platform. Pattern: ^\s*[Gg][Pp][Ll][0-9]{1,9}\s*$.  |
| `entry_type` | string |  | Record type: `GSE` series (default), `GDS` curated DataSets, `GPL` platforms, `GSM` samples, or `all`.  |
| `dataset_type` | string |  | Experiment type exactly as GEO names it, e.g. `Expression profiling by array`, `Expression profiling by high throughput sequencing`, `Methylation profiling by high throughput sequencing`, `Genome binding/occupancy…  |

## Details

This API queries the NCBI Gene Expression Omnibus (GEO) DataSets database using Entrez query syntax and targeted metadata filters. It accepts parameters such as search queries, organism names, platform accessions, record types, experiment types, and date ranges. Responses return aggregate match counts alongside summary records containing accession IDs, titles, summaries, platform associations, and direct FTP directories.

### Use cases

- Find series accessions (GSE) investigating specific gene targets or diseases across transcriptomic experiments.
- Identify datasets generated using a designated sequencing or microarray platform accession.
- Filter high-throughput genomic studies published within a specific release window for an organism of interest.
- Locate experiment records by assay type, such as expression profiling or occupancy profiling.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/geo-ncbi-nlm-nih/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dataset_type` | string | No | Experiment type exactly as GEO names it, e.g. `Expression profiling by array`, `Expression profiling by high throughput sequencing`, `Methylation profiling by high throughput sequencing`, `Genome binding/occupancy profiling by high throughput sequencing`. |
| `entry_type` | string | No | Record type: `GSE` series (default), `GDS` curated DataSets, `GPL` platforms, `GSM` samples, or `all`. |
| `limit` | number | No | Results per page. |
| `max_date` | string | No | Latest release (public) date, same forms as `min_date`. Pattern: ^[0-9]{4}(/[0-9]{2}(/[0-9]{2})?)?$. |
| `min_date` | string | No | Earliest release (public) date, `YYYY`, `YYYY/MM` or `YYYY/MM/DD`. Pattern: ^[0-9]{4}(/[0-9]{2}(/[0-9]{2})?)?$. |
| `offset` | number | No | Zero-based index of the first result. |
| `organism` | string | No | Organism, scientific or common name (`Homo sapiens`, `mouse`); includes sub-taxa. |
| `platform` | string | No | Platform accession (`GPL570`); restricts results to records using that platform. Pattern: ^\s*[Gg][Pp][Ll][0-9]{1,9}\s*$. |
| `query` | string | No | Entrez query over GEO DataSets: free text or field-tagged terms such as `brca1[Gene Name]`, `liver[Title]`, `smith j[Author]`, with AND/OR/NOT. Optional when a filter is given. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "ids": [
    "200362122"
  ],
  "limit": 20,
  "messages": [],
  "next_offset": 20,
  "observed_at_ms": 1798476258844,
  "offset": 0,
  "query": null,
  "query_translation": "gse[ETYP]",
  "results": [
    {
      "accession": "GSE362122",
      "bioproject": "PRJNA1583884",
      "datasets": [],
      "entry_type": "GSE",
      "ftp_url": "https://ftp.ncbi.nlm.nih.gov/geo/series/GSE362nnn/GSE362122/",
      "organisms": [
        "Drosophila melanogaster"
      ],
      "platforms": [
        "GPL25244"
      ],
      "public_date": "2026-12-27",
      "pubmed_ids": [],
      "sample_count": 18,
      "series": [],
      "series_count": 0,
      "summary": "Hematopoiesis is a well-characterized multi-step process governed by complex signaling pathways; however, the metabolic frameworks supporting hematopoietic c...",
      "supplementary_file_types": [
        "TXT"
      ],
      "title": "Distinct TCA cycle architectures support successive stages of Drosophila hematopoiesis",
      "types": [
        "Expression profiling by high throughput sequencing"
      ],
      "uid": "200362122",
      "url": "https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE362122"
    }
  ],
  "source_url": "https://www.ncbi.nlm.nih.gov/gds/?term=gse%5BETYP%5D",
  "term": "gse[ETYP]",
  "terms_url": "https://www.ncbi.nlm.nih.gov/geo/info/disclaimer.html",
  "total_count": 304490
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | The total number of records matching the query and filter criteria across the entire database. |
| `query_translation` | The full Entrez query expression after translation and application of default filters. |
| `next_offset` | The zero-based index to supply to offset to retrieve the next page of results. |
| `results[].accession` | The unique GEO accession identifier for the record, such as a GSE series code. |
| `results[].entry_type` | The GEO entry category of the record, such as GSE, GDS, GPL, or GSM. |
| `results[].title` | The study title describing the experimental scope and objectives. |
| `results[].organisms` | A list of scientific organism names associated with the biological samples. |
| `results[].platforms` | A list of platform accession IDs (GPL) used to generate the dataset. |
| `results[].public_date` | The date when the record was made publicly accessible, formatted as YYYY-MM-DD. |
| `results[].ftp_url` | The direct URL to the NCBI FTP directory containing raw and supplementary files for the record. |

### Notes

- Pagination uses zero-based offset indexing paired with limit; when no matches are found, results returns an empty list.
- Date parameters (min_date and max_date) accept partial or complete calendar strings formatted as YYYY, YYYY/MM, or YYYY/MM/DD.
- Accessions found through search can be queried for full details using the [geo-ncbi-nlm-nih/series](series.md), [geo-ncbi-nlm-nih/sample](sample.md), and [geo-ncbi-nlm-nih/platform](platform.md) endpoints.
- Data comes from NCBI GEO and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/geo-ncbi-nlm-nih/search.json`](../../../catalog/models/geo-ncbi-nlm-nih/search.json) · Store page: https://www.sandbase.ai/model/geo-ncbi-nlm-nih/search
