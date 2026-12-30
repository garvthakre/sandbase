# NCBI GEO Platform API: pricing, parameters and code examples

`geo-ncbi-nlm-nih/platform` · data API · NCBI GEO · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ncbi-geo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=geo-ncbi-nlm-nih%2Fplatform#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a GPL accession (from a series or sample) and need to know which array or sequencer it is and how widely it was used; search with `platform` to list its series.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=geo-ncbi-nlm-nih%2Fplatform#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=geo-ncbi-nlm-nih%2Fplatform#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "geo-ncbi-nlm-nih/platform", "accession": "GPL25244"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('geo-ncbi-nlm-nih/platform', {'accession': 'GPL25244'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("geo-ncbi-nlm-nih/platform", {
  "accession": "GPL25244"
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
	result, err := c.Run(ctx, "geo-ncbi-nlm-nih/platform", sandbase.Params{
		"accession": "GPL25244",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/geo-ncbi-nlm-nih/platform` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | GEO accession viewer URL, e.g. `https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GPL96`. Exactly one of `accession` and `url`.  |
| `accession` | string |  | GEO GPL accession, e.g. `GPL96` (case-insensitive). Exactly one of `accession` and `url`. Pattern: ^\s*[Gg][Pp][Ll][0-9]{1,9}\s*$.  |

## Details

This API retrieves metadata for a single Gene Expression Omnibus (GEO) platform (GPL) record parsed from the GEO accession viewer's SOFT text. It provides hardware details, sequencing or microarray technology, target organisms, manufacturer protocols, and usage counts across GEO series and samples. Requests require either a GEO GPL accession code or a full GEO accession viewer URL.

### Use cases

- Identify the specific sequencing instrument or microarray model referenced by a dataset's GPL identifier.
- Check how widely an experimental platform is adopted by viewing total associated series and sample counts.
- Look up the target organism and NCBI taxonomy ID for an unknown platform accession.
- Determine whether a platform represents physical hardware, commercial arrays, or a virtual curation.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/geo-ncbi-nlm-nih/platform" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"accession": "GPL25244"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `accession` | string | No | GEO GPL accession, e.g. `GPL96` (case-insensitive). Exactly one of `accession` and `url`. Pattern: ^\s*[Gg][Pp][Ll][0-9]{1,9}\s*$. |
| `url` | string | No | GEO accession viewer URL, e.g. `https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GPL96`. Exactly one of `accession` and `url`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "accession": "GPL25244",
  "contact": {
    "country": "USA",
    "institute": null,
    "name": "GEO"
  },
  "data_row_count": 0,
  "description": null,
  "distribution": "virtual",
  "last_update_date": "2018-06-26",
  "manufacture_protocol": null,
  "manufacturer": null,
  "observed_at_ms": 1798478799317,
  "organisms": [
    {
      "name": "Drosophila melanogaster",
      "taxid": "7227"
    }
  ],
  "public_date": "2018-06-26",
  "relations": [],
  "sample_count": 34669,
  "series_count": 1127,
  "status": "Public on Jun 26 2018",
  "submission_date": "2018-06-26",
  "technology": "high-throughput sequencing",
  "terms_url": "https://www.ncbi.nlm.nih.gov/geo/info/disclaimer.html",
  "title": "Illumina NovaSeq 6000 (Drosophila melanogaster)",
  "url": "https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GPL25244",
  "web_links": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `accession` | The unique GEO platform identifier, matching the pattern GPL followed by numeric digits. |
| `title` | The official name of the platform, typically detailing the instrument model or array name and organism. |
| `technology` | The underlying experimental technology, such as 'high-throughput sequencing' or spotted DNA/microarray types. |
| `distribution` | The distribution type of the platform, such as 'commercial', 'non-commercial', or 'virtual'. |
| `organisms[].name` | The scientific name of an organism targeted or sequenced by this platform. |
| `organisms[].taxid` | The NCBI Taxonomy database identifier corresponding to the target organism. |
| `series_count` | Total count of GEO series (GSX/GSE) experiments utilizing this platform. |
| `sample_count` | Total count of individual GEO samples (GSM) processed on this platform. |
| `data_row_count` | Number of rows in the platform's annotation definition table. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the platform data was extracted. |

### Notes

- Provide exactly one lookup parameter: either `accession` (case-insensitive GPL ID, e.g., 'GPL25244') or a complete GEO `url`.
- If the requested platform accession does not exist in NCBI GEO, the response returns a `not_found` error status.
- To discover series datasets that utilize a specific platform, query [geo-ncbi-nlm-nih/search](search.md) filtering by platform accession.
- To inspect sample-level records that run on this platform, use [geo-ncbi-nlm-nih/sample](sample.md).
- Data comes from NCBI GEO and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/geo-ncbi-nlm-nih/platform.json`](../../../catalog/models/geo-ncbi-nlm-nih/platform.json) · Store page: https://www.sandbase.ai/model/geo-ncbi-nlm-nih/platform
