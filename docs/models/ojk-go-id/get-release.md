# Indonesia Financial Services Authority Get Release API: pricing, parameters and code examples

`ojk-go-id/get-release` · data API · Indonesia Financial Services Authority · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/indonesia-financial-services-authority.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ojk-go-id%2Fget-release#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Retrieving the complete text and downloadable PDF attachments of a specific OJK press release or publication.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ojk-go-id%2Fget-release#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ojk-go-id%2Fget-release#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ojk-go-id/get-release", "url": "https://www.ojk.go.id/en/berita-dan-kegiatan/siaran-pers/Pages/OJK-Sanctions-Three-Securities-Companies-and-Eight-Parties-Related-to-DSSA-Transactions.aspx"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ojk-go-id/get-release', {'url': 'https://www.ojk.go.id/en/berita-dan-kegiatan/siaran-pers/Pages/OJK-Sanctions-Three-Securities-Companies-and-Eight-Parties-Related-to-DSSA-Transactions.aspx'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ojk-go-id/get-release", {
  "url": "https://www.ojk.go.id/en/berita-dan-kegiatan/siaran-pers/Pages/OJK-Sanctions-Three-Securities-Companies-and-Eight-Parties-Related-to-DSSA-Transactions.aspx"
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
	result, err := c.Run(ctx, "ojk-go-id/get-release", sandbase.Params{
		"url": "https://www.ojk.go.id/en/berita-dan-kegiatan/siaran-pers/Pages/OJK-Sanctions-Three-Securities-Companies-and-Eight-Parties-Related-to-DSSA-Transactions.aspx",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ojk-go-id/get-release` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Full www.ojk.go.id page URL.  |
| `path` | string |  | OJK page path (e.g. /en/berita-dan-kegiatan/siaran-pers/Pages/OJK-Issues-POJK-Number-19-of-2026.aspx).  |

## Details

This API retrieves the full content of a specific Otoritas Jasa Keuangan (OJK) press release or publication page. It accepts either a relative website path or a full www.ojk.go.id URL as input. The response provides the document title, the complete text body, and direct links to any associated file attachments.

### Use cases

- Extracting full regulatory announcements for compliance archiving.
- Retrieving downloadable official PDF circulars and enforcement notices.
- Feeding raw text from OJK releases into internal financial monitoring systems.
- Fetching detailed press release statements discovered via search or list endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ojk-go-id/get-release" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.ojk.go.id/en/berita-dan-kegiatan/siaran-pers/Pages/OJK-Sanctions-Three-Securities-Companies-and-Eight-Parties-Related-to-DSSA-Transactions.aspx"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | No | OJK page path (e.g. /en/berita-dan-kegiatan/siaran-pers/Pages/OJK-Issues-POJK-Number-19-of-2026.aspx). |
| `url` | string | No | Full www.ojk.go.id page URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attachments": [
    "https://www.ojk.go.id/en/berita-dan-kegiatan/siaran-pers/Documents/Pages/OJK-Sanctions-Three-Securities-Companies-and-Eight-Parties-Related-to-DSSA-Transacti..."
  ],
  "body_text": "PR 266 OJK Sanctions Three Securities Companies and Eight Parties Related to DSSA Transactions.pdf\nSP 266/DKPU/OJK/XII/2026 PRESS RELEASE OJK SANCTIONS THREE...",
  "title": "Press Release: OJK Sanctions Three Securities Companies and Eight Parties Related to DSSA Transactions",
  "url": "https://www.ojk.go.id/en/berita-dan-kegiatan/siaran-pers/Pages/OJK-Sanctions-Three-Securities-Companies-and-Eight-Parties-Related-to-DSSA-Transactions.aspx"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The headline or title of the OJK press release or publication page as a string. |
| `body_text` | The complete plain text content extracted from the page, formatted with newline characters. |
| `url` | The canonical web URL of the requested OJK page. |
| `attachments` | An array containing URLs for documents and files attached to the publication. |
| `attachments[]` | A direct URL string to a downloadable document, typically a PDF hosted on ojk.go.id. |

### Notes

- You can specify target pages using either the full URL via 'url' or the relative site route via 'path'.
- Target page URLs and paths can be discovered using [ojk-go-id/list-press-releases](list-press-releases.md) or [ojk-go-id/list-publications](list-publications.md).
- The 'attachments' array will be empty if the underlying release page does not host any downloadable documents.
- Data comes from Indonesia Financial Services Authority and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ojk-go-id/get-release.json`](../../../catalog/models/ojk-go-id/get-release.json) · Store page: https://www.sandbase.ai/model/ojk-go-id/get-release
