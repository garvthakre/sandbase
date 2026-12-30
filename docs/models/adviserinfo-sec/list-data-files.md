# SEC Investment Adviser Public Disclosure List Data Files API: pricing, parameters and code examples

`adviserinfo-sec/list-data-files` · data API · SEC Investment Adviser Public Disclosure · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sec-investment-adviser-public-disclosure.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=adviserinfo-sec%2Flist-data-files#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find the download URL of a bulk Form ADV data file or the latest compilation feed.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=adviserinfo-sec%2Flist-data-files#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=adviserinfo-sec%2Flist-data-files#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "adviserinfo-sec/list-data-files"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('adviserinfo-sec/list-data-files', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("adviserinfo-sec/list-data-files", {});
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
	result, err := c.Run(ctx, "adviserinfo-sec/list-data-files", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/adviserinfo-sec/list-data-files` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number |  | Only FOIA files of this year (compilation feeds carry no year grouping and are unaffected).  |
| `section` | string |  | `compilation` (daily IA firm/individual XML feeds) or a FOIA Form ADV data-file section: `advFilingData` (Part 1), `advBrochures` (Part 2), `advFirmCRS`/`advFirmCRSDocs` (Part 3), `advW` (ADV-W). Default: all sections.  |

## Details

This API returns direct download URLs, file names, and metadata for SEC Investment Adviser Public Disclosure (IAPD) bulk data archives. It indexes daily compilation feeds for investment adviser firms and individuals as well as historical FOIA Form ADV data sections. Requests can be submitted empty to retrieve all sections or filtered using section names and filing years.

### Use cases

- Locate the latest daily XML compilation feed URLs for SEC-registered and state-registered investment adviser firms.
- Retrieve download links for monthly Form ADV Part 1 historical filing data archives for a specific calendar year.
- Access bulk Form ADV Part 2 brochure zip archives for investment adviser research.
- Check file sizes and release dates before initiating automated downloads of bulk IAPD archives.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/adviserinfo-sec/list-data-files" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `section` | string | No | `compilation` (daily IA firm/individual XML feeds) or a FOIA Form ADV data-file section: `advFilingData` (Part 1), `advBrochures` (Part 2), `advFirmCRS`/`advFirmCRSDocs` (Part 3), `advW` (ADV-W). Default: all sections. |
| `year` | number | No | Only FOIA files of this year (compilation feeds carry no year grouping and are unaffected). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "observed_at_ms": 1798441267338,
  "sections": [
    {
      "display_order": null,
      "files": [
        {
          "date": "12/27/2026",
          "display_name": null,
          "name": "IA_FIRM_SEC_Feed_12_27_2026.xml.gz",
          "size_bytes": null,
          "size_label": "79 MB",
          "uploaded_on": null,
          "url": "https://reports.adviserinfo.sec.gov/reports/CompilationReports/IA_FIRM_SEC_Feed_12_27_2026.xml.gz",
          "year": null
        }
      ],
      "key": "compilation",
      "name": "Compilation reports (daily IA firm and individual feeds)",
      "source_url": "https://reports.adviserinfo.sec.gov/reports/CompilationReports/CompilationReports.manifest.json"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the file manifests were retrieved. |
| `sections[].key` | Identifier for the file category, such as compilation, advFilingData, or advBrochures. |
| `sections[].name` | Human-readable label describing the data section. |
| `sections[].source_url` | Direct URL to the SEC manifest or metadata JSON file used to build the index. |
| `sections[].files[].name` | Full filename of the downloadable compressed archive. |
| `sections[].files[].url` | Direct HTTPS download link for the archive file. |
| `sections[].files[].size_bytes` | File size in bytes, provided for FOIA section archives. |
| `sections[].files[].size_label` | Human-readable file size string, provided for daily compilation feeds. |
| `sections[].files[].uploaded_on` | Timestamp indicating when the file was posted, formatted as YYYY-MM-DD HH:MM:SS. |
| `sections[].files[].year` | Four-digit reporting year associated with the FOIA data archive. |

### Notes

- This API returns file index metadata and download links; it does not stream or download the archive contents directly.
- The year parameter filters only FOIA sections (advFilingData, advBrochures, advFirmCRS, advFirmCRSDocs, advW) and does not filter the compilation section.
- To look up details on individual advisers rather than bulk files, use [adviserinfo-sec/get-firm](get-firm.md) or [adviserinfo-sec/get-individual](get-individual.md).
- Data comes from SEC Investment Adviser Public Disclosure and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/adviserinfo-sec/list-data-files.json`](../../../catalog/models/adviserinfo-sec/list-data-files.json) · Store page: https://www.sandbase.ai/model/adviserinfo-sec/list-data-files
