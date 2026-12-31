# Mevzuat Turkey Legislation Details API: pricing, parameters and code examples

`mevzuat-gov-tr/get-legislation` · data API · Mevzuat Turkey · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mevzuat-turkey.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mevzuat-gov-tr%2Fget-legislation#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Get full text, titles, and document URLs for Turkish laws by legislation number, with options to filter by type, tertip, and character limits.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mevzuat-gov-tr%2Fget-legislation#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mevzuat-gov-tr%2Fget-legislation#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mevzuat-gov-tr/get-legislation", "mevzuat_no": "4857"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mevzuat-gov-tr/get-legislation', {'mevzuat_no': '4857'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mevzuat-gov-tr/get-legislation", {
  "mevzuat_no": "4857"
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
	result, err := c.Run(ctx, "mevzuat-gov-tr/get-legislation", sandbase.Params{
		"mevzuat_no": "4857",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mevzuat-gov-tr/get-legislation` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `tertip` | number |  | Düstur tertip number (default 5).  |
| `max_chars` | number |  | Maximum characters of plain text to return.  |
| `mevzuat_no` | string | yes | Legislation number (e.g. '4857') or full mevzuat.gov.tr legislation URL.  |
| `mevzuat_tur` | number |  | Numeric legislation type (1 = Kanun).  |

## Details

This API retrieves the full text, title, and document URLs for specific Turkish laws and regulations published on mevzuat.gov.tr. Requests require the legislation number, and can optionally take the legislation type, düstur tertip, and a character limit for the text output.

### Use cases

- Extracting the text of a specific Turkish statute, such as Labor Law No. 4857, for legal compliance analysis.
- Fetching direct links to official PDF versions of Turkish laws for document archiving.
- Previewing initial sections of a regulation by setting character count limits.
- Resolving full canonical mevzuat.gov.tr URLs and metadata from a raw legislation number.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mevzuat-gov-tr/get-legislation" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"mevzuat_no": "4857"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_chars` | number | No | Maximum characters of plain text to return. |
| `mevzuat_no` | string | Yes | Legislation number (e.g. '4857') or full mevzuat.gov.tr legislation URL. |
| `mevzuat_tur` | number | No | Numeric legislation type (1 = Kanun). |
| `tertip` | number | No | Düstur tertip number (default 5). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "mevzuat_no": "4857",
  "mevzuat_tur": 1,
  "pdf_url": "https://www.mevzuat.gov.tr/MevzuatMetin/1.5.4857.pdf",
  "tertip": 5,
  "text": "İŞ KANUNU\nKanun Numarası : 4857\nKabul Tarihi : 22/5/2003\nYayımlandığı Resmî Gazete : Tarih: 10/6/2003 Sayı: 25134\nYayımlandığı Düstur : Tertip: 5 Cilt: 42\nBİ...",
  "title": "İŞ KANUNU",
  "total_chars": 140926,
  "truncated": true,
  "url": "https://www.mevzuat.gov.tr/mevzuat?MevzuatNo=4857&MevzuatTur=1&MevzuatTertip=5"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `mevzuat_no` | The official legislation number as a string. |
| `mevzuat_tur` | The numeric code representing the legislation type, where 1 indicates a law (Kanun). |
| `pdf_url` | The direct URL to the official PDF file of the legislation on mevzuat.gov.tr. |
| `tertip` | The Düstur edition or series number (tertip) for the document, typically 5. |
| `text` | The plain text content of the legislation, which may be truncated based on request parameters. |
| `title` | The official title of the law or regulation in Turkish. |
| `total_chars` | The total character count of the full, untruncated legislation text. |
| `truncated` | A boolean indicating whether the returned text was cut short to respect the max_chars limit. |
| `url` | The canonical web page URL for the document on mevzuat.gov.tr. |

### Notes

- The `mevzuat_no` parameter accepts either a standalone law number (such as '4857') or a complete mevzuat.gov.tr URL.
- If the text exceeds `max_chars`, the `truncated` field is set to true while `total_chars` reports the full document length.
- If you do not know the exact legislation number, find it first using the [mevzuat-gov-tr/search-legislation](search-legislation.md) API.
- Data comes from Mevzuat Turkey and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mevzuat-gov-tr/get-legislation.json`](../../../catalog/models/mevzuat-gov-tr/get-legislation.json) · Store page: https://www.sandbase.ai/model/mevzuat-gov-tr/get-legislation
