# NCBI GEO Series API: pricing, parameters and code examples

`geo-ncbi-nlm-nih/series` · data API · NCBI GEO · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ncbi-geo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=geo-ncbi-nlm-nih%2Fseries#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a GSE accession (from `search`, a paper or a GEO URL) and need its design, samples, publications or downloadable files.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=geo-ncbi-nlm-nih%2Fseries#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=geo-ncbi-nlm-nih%2Fseries#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "geo-ncbi-nlm-nih/series", "accession": "GSE2034"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('geo-ncbi-nlm-nih/series', {'accession': 'GSE2034'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("geo-ncbi-nlm-nih/series", {
  "accession": "GSE2034"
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
	result, err := c.Run(ctx, "geo-ncbi-nlm-nih/series", sandbase.Params{
		"accession": "GSE2034",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/geo-ncbi-nlm-nih/series` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | GEO accession viewer URL, e.g. `https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE2034`. Exactly one of `accession` and `url`.  |
| `accession` | string |  | GEO GSE accession, e.g. `GSE2034` (case-insensitive). Exactly one of `accession` and `url`. Pattern: ^\s*[Gg][Ss][Ee][0-9]{1,9}\s*$.  |
| `sample_limit` | number |  | Most samples to list (`samples_truncated` says when more exist).  |

## Details

This API retrieves metadata and sample listings for an individual NCBI Gene Expression Omnibus (GEO) series (GSE). It accepts either a series accession code or a full GEO accession viewer URL. Returned data includes experiment summaries, associated organisms, platform IDs, sample counts, publication links, and file download directories.

### Use cases

- Retrieve the complete list of sample GSM accessions and titles belonging to a study found via literature or search.
- Locate FTP directories and supplementary raw file archives for automated bulk dataset downloads.
- Map a GEO series record to related external databases such as PubMed IDs and BioProject targets.
- Inspect study design, experimental methods, and update history prior to downstream re-analysis.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/geo-ncbi-nlm-nih/series" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"accession": "GSE2034"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `accession` | string | No | GEO GSE accession, e.g. `GSE2034` (case-insensitive). Exactly one of `accession` and `url`. Pattern: ^\s*[Gg][Ss][Ee][0-9]{1,9}\s*$. |
| `sample_limit` | number | No | Most samples to list (`samples_truncated` says when more exist). |
| `url` | string | No | GEO accession viewer URL, e.g. `https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE2034`. Exactly one of `accession` and `url`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "accession": "GSE2034",
  "contact": {
    "country": "USA",
    "institute": "Veridex",
    "name": "Tim Jatkoe"
  },
  "contributors": [],
  "ftp_url": "https://ftp.ncbi.nlm.nih.gov/geo/series/GSE2nnn/GSE2034/",
  "last_update_date": "2018-08-10",
  "observed_at_ms": 1798478799443,
  "organisms": [
    {
      "name": "Homo sapiens",
      "taxid": "9606"
    }
  ],
  "overall_design": null,
  "platforms": [
    "GPL96"
  ],
  "public_date": "2005-02-23",
  "pubmed_ids": [
    "15721472"
  ],
  "relations": [
    {
      "target": "https://www.ncbi.nlm.nih.gov/bioproject/PRJNA91859",
      "type": "BioProject"
    }
  ],
  "sample_count": 286,
  "samples": [
    {
      "accession": "GSM36777",
      "title": "Wang4812_JA_277"
    }
  ],
  "samples_truncated": false,
  "status": "Public on Feb 23 2005",
  "submission_date": "2004-12-03",
  "summary": "This series represents 180 lymph-node negative relapse free patients and 106 lymph-node negate patients that developed a distant metastasis.\nPlease see attac...",
  "supplementary_files": [
    "https://ftp.ncbi.nlm.nih.gov/geo/series/GSE2nnn/GSE2034/suppl/GSE2034_RAW.tar"
  ],
  "terms_url": "https://www.ncbi.nlm.nih.gov/geo/info/disclaimer.html",
  "title": "Breast cancer relapse free survival",
  "types": [
    "Expression profiling by array"
  ],
  "url": "https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE2034"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `accession` | The unique GEO Series identifier, formatted with a GSE prefix. |
| `title` | The descriptive title of the experiment or study. |
| `sample_count` | The total number of samples contained within the series. |
| `samples[]` | An array of individual sample records associated with the series. |
| `samples[].accession` | The unique GEO Sample identifier, formatted with a GSM prefix. |
| `samples_truncated` | A boolean indicating whether the returned sample list was cut off by the `sample_limit` parameter. |
| `organisms[].taxid` | The NCBI taxonomy identifier for the organism studied, such as '9606' for Homo sapiens. |
| `platforms[]` | List of GEO Platform accessions (GPL prefixes) used in the experiment. |
| `supplementary_files[]` | Direct URLs to downloadable supplementary archive files hosted on the NCBI FTP server. |
| `relations[].target` | URL linking this series to an external database resource, such as BioProject or SRA. |

### Notes

- Provide exactly one lookup key: either `accession` (case-insensitive GSE code matching pattern `^\s*[Gg][Ss][Ee][0-9]{1,9}\s*$`) or a full `url`.
- Unknown, invalid, or private accessions return a `not_found` status.
- Use `sample_limit` to cap the number of items returned in `samples`; check `samples_truncated` to verify if additional samples exist.
- To inspect metadata for specific array designs or individual samples, use [geo-ncbi-nlm-nih/platform](platform.md) and [geo-ncbi-nlm-nih/sample](sample.md).
- Data comes from NCBI GEO and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/geo-ncbi-nlm-nih/series.json`](../../../catalog/models/geo-ncbi-nlm-nih/series.json) · Store page: https://www.sandbase.ai/model/geo-ncbi-nlm-nih/series
