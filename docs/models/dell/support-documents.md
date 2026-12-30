# Dell Support Documents API: pricing, parameters and code examples

`dell/support-documents` · data API · Dell · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dell.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dell%2Fsupport-documents#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Given a support product code (from support_search) or a shop platform code (from search_products, lowercased), list the owner's manual, setup guide, statements and release notes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dell%2Fsupport-documents#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dell%2Fsupport-documents#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dell/support-documents", "product_code": "dell-pro-pb16250-laptop"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dell/support-documents', {'product_code': 'dell-pro-pb16250-laptop'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dell/support-documents", {
  "product_code": "dell-pro-pb16250-laptop"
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
	result, err := c.Run(ctx, "dell/support-documents", sandbase.Params{
		"product_code": "dell-pro-pb16250-laptop",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dell/support-documents` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `locale` | string |  | Pattern: ^[a-z]{2}-[a-z]{2}$.  |
| `source_type` | string |  | Support tab to list; only manuals is verified.  |
| `product_code` | string | yes | Support product code (dell-pro-pb16250-laptop) or shop platform code (dellproplus16laptoppb16250). Pattern: ^[A-Za-z0-9][A-Za-z0-9_-]{1,119}$.  |

## Details

The Dell Support Documents API retrieves support documentation, user guides, and release notes associated with a specific Dell product. It requires a Dell support product code or shop platform code, along with optional locale and source type parameters. The response provides metadata, document URLs, and identifiers required to retrieve individual manual chapters.

### Use cases

- Find direct links to official owner's manuals and setup guides for a specific Dell device.
- Retrieve the book ID and starting chapter GUID to fetch chapter contents using the manual chapter API.
- Identify software release notes and statements published for a given platform.
- Look up support taxonomy identifiers like tag ID, platform code, and line of business from a product code.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dell/support-documents" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_code": "dell-pro-pb16250-laptop"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `locale` | string | No | Pattern: ^[a-z]{2}-[a-z]{2}$. |
| `product_code` | string | Yes | Support product code (dell-pro-pb16250-laptop) or shop platform code (dellproplus16laptoppb16250). Pattern: ^[A-Za-z0-9][A-Za-z0-9_-]{1,119}$. |
| `source_type` | string | No | Support tab to list; only manuals is verified. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 14,
  "documents": [
    {
      "book_id": "dellpro16plus_pb-16250_om_arl",
      "description": "The Owner’s Manual is a guide for end users that includes features and specifications, hardware removal and replacement instructions, troubleshooting, and more.",
      "guid": "guid-d3cb1479-5af9-4e2f-9a8b-416fc88c775d",
      "kind": "html_manual",
      "title": "Dell Pro 16 Plus PB16250 (Intel Core Ultra 200U Series/Intel Core 100U and 200U Series) Owner's Manual",
      "updated": "August 31, 2026",
      "url": "https://www.dell.com/support/manuals/en-us/dell-pro-pb16250-laptop/dellpro16plus_pb-16250_om_arl/Views-of-Dell-Pro-16-Plus?guid=guid-d3cb1479-5af9-4e2f-9a8b-..."
    }
  ],
  "lob": "Dell Pro Laptops",
  "locale": "en-us",
  "observed_at_ms": 1798474360498,
  "platform_code": "dellproplus16laptoppb16250",
  "product_code": "dell-pro-pb16250-laptop",
  "product_name": "Dell Pro 16 Plus PB16250",
  "source_type": "manuals",
  "support_product_code": "dell-pro-pb16250-laptop",
  "support_url": "https://www.dell.com/support/product-details/en-us/product/dell-pro-pb16250-laptop/resources/manuals",
  "tag_id": "1061691",
  "total": 14
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of document items returned in the current response. |
| `documents[].book_id` | The unique identifier for an HTML manual, used to query chapter contents. |
| `documents[].guid` | The unique identifier for the document or initial chapter section. |
| `documents[].kind` | The document type classification, such as html_manual. |
| `documents[].title` | The display title of the document or manual. |
| `documents[].updated` | The human-readable publication or revision date of the document. |
| `documents[].url` | The canonical web URL to view the document on Dell Support. |
| `platform_code` | The Dell shop platform identifier associated with the product. |
| `support_product_code` | The Dell support product slug corresponding to the requested hardware. |
| `tag_id` | The internal Dell support tag identifier string for the product. |

### Notes

- The product_code parameter accepts either a support product code obtained from [dell/support-search](support-search.md) or a lowercased shop platform code from [dell/search-products](search-products.md).
- Passing an invalid or unrecognized product_code returns a not_found error response.
- For documents with a kind of html_manual, pass the returned book_id and guid into [dell/manual-chapter](manual-chapter.md) to access the document content.
- The locale parameter expects an ISO language and country code combination matching the pattern ^[a-z]{2}-[a-z]{2}$ (for example, en-us).
- Data comes from Dell and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dell/support-documents.json`](../../../catalog/models/dell/support-documents.json) · Store page: https://www.sandbase.ai/model/dell/support-documents
