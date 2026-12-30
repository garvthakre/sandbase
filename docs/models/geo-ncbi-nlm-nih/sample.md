# NCBI GEO Sample API: pricing, parameters and code examples

`geo-ncbi-nlm-nih/sample` · data API · NCBI GEO · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ncbi-geo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=geo-ncbi-nlm-nih%2Fsample#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a GSM accession (from a series' `samples`) and need what was measured: tissue, cell type, treatment, disease state, protocols or the sequencing run.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=geo-ncbi-nlm-nih%2Fsample#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=geo-ncbi-nlm-nih%2Fsample#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "geo-ncbi-nlm-nih/sample", "accession": "GSM36777"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('geo-ncbi-nlm-nih/sample', {'accession': 'GSM36777'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("geo-ncbi-nlm-nih/sample", {
  "accession": "GSM36777"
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
	result, err := c.Run(ctx, "geo-ncbi-nlm-nih/sample", sandbase.Params{
		"accession": "GSM36777",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/geo-ncbi-nlm-nih/sample` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | GEO accession viewer URL, e.g. `https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM36777`. Exactly one of `accession` and `url`.  |
| `accession` | string |  | GEO GSM accession, e.g. `GSM36777` (case-insensitive). Exactly one of `accession` and `url`. Pattern: ^\s*[Gg][Ss][Mm][0-9]{1,9}\s*$.  |

## Details

The NCBI GEO Sample API retrieves experimental and biological metadata for a single Gene Expression Omnibus sample (GSM accession). It returns sample-level characteristics, organism taxonomy, source tissue, library preparation details, assay platform, parent series, and supplementary file URLs. Requests require either a GSM accession string or a full NCBI GEO sample query URL.

### Use cases

- Extract clinical variables and sample characteristics such as tissue type, relapse status, and treatment conditions.
- Retrieve download links for raw assay data files such as Affymetrix CEL or sequencing run files.
- Identify the parent GEO series and microarray or sequencing platform associated with a specific sample.
- Inspect experimental protocols for RNA extraction, labeling, hybridization, and data processing.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/geo-ncbi-nlm-nih/sample" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"accession": "GSM36777"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `accession` | string | No | GEO GSM accession, e.g. `GSM36777` (case-insensitive). Exactly one of `accession` and `url`. Pattern: ^\s*[Gg][Ss][Mm][0-9]{1,9}\s*$. |
| `url` | string | No | GEO accession viewer URL, e.g. `https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM36777`. Exactly one of `accession` and `url`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "accession": "GSM36777",
  "channel_count": 1,
  "channels": [
    {
      "channel": 1,
      "characteristics": [
        {
          "tag": "bone relapses (1=yes, 0=no)",
          "value": "0"
        }
      ],
      "extract_protocol": null,
      "growth_protocol": null,
      "label": null,
      "label_protocol": null,
      "molecule": "total RNA",
      "organisms": [
        {
          "name": "Homo sapiens",
          "taxid": "9606"
        }
      ],
      "source_name": "Breast",
      "treatment_protocol": null
    }
  ],
  "data_processing": null,
  "data_row_count": 22283,
  "description": "RNA was extracted from a fresh-frozen primary breast tumor. Target cRNA was prepared and hybridized using standard Affymetrix procedures.  Image was globally...",
  "hyb_protocol": null,
  "instrument_model": null,
  "last_update_date": "2013-05-31",
  "library_selection": null,
  "library_source": null,
  "library_strategy": null,
  "observed_at_ms": 1798478798611,
  "platform": "GPL96",
  "public_date": "2005-02-23",
  "relations": [
    {
      "target": "GSE47561",
      "type": "Reanalyzed by"
    }
  ],
  "scan_protocol": null,
  "series": [
    "GSE2034"
  ],
  "status": "Public on Feb 23 2005",
  "submission_date": "2004-12-03",
  "supplementary_files": [
    "https://ftp.ncbi.nlm.nih.gov/geo/samples/GSM36nnn/GSM36777/suppl/GSM36777.CEL.gz"
  ],
  "terms_url": "https://www.ncbi.nlm.nih.gov/geo/info/disclaimer.html",
  "title": "Wang4812_JA_277",
  "type": "RNA",
  "url": "https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM36777"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `accession` | The unique GEO sample accession identifier, prefixed with GSM. |
| `channels[].source_name` | The biological source material or tissue description for the sample channel. |
| `channels[].characteristics[].tag` | The name of the sample attribute or clinical variable, such as disease state or relapse indicator. |
| `channels[].characteristics[].value` | The recorded measurement or value corresponding to the characteristic tag. |
| `channels[].organisms[].name` | The scientific name of the sample's source organism, such as Homo sapiens. |
| `platform` | The GEO platform accession (GPL prefix) specifying the array design or sequencing configuration. |
| `series[]` | An array of parent GEO series accession identifiers (GSE prefix) that group this sample. |
| `supplementary_files[]` | A list of direct download URLs for supplementary raw or processed data files associated with the sample. |
| `data_row_count` | The total integer count of data rows included in the sample's primary expression data table. |

### Notes

- Requests must include exactly one parameter: either `accession` (case-insensitive string matching pattern `^\s*[Gg][Ss][Mm][0-9]{1,9}\s*$`) or `url`.
- Accessions that do not exist or are still held in private status return a `not_found` result.
- To look up the broader experiment or platform hardware referenced in `series` or `platform`, use [geo-ncbi-nlm-nih/series](series.md) and [geo-ncbi-nlm-nih/platform](platform.md).
- Data comes from NCBI GEO and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/geo-ncbi-nlm-nih/sample.json`](../../../catalog/models/geo-ncbi-nlm-nih/sample.json) · Store page: https://www.sandbase.ai/model/geo-ncbi-nlm-nih/sample
