# Office of the US Trade Representative Get Document API: pricing, parameters and code examples

`ustr/get-document` · data API · Office of the US Trade Representative · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/office-of-the-us-trade-representative.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ustr%2Fget-document#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading the full text of a specific ustr.gov press release, trade agreement overview, or tariff action page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ustr%2Fget-document#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ustr%2Fget-document#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ustr/get-document", "url": "https://ustr.gov/trade-agreements/free-trade-agreements/united-states-mexico-canada-agreement"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ustr/get-document', {'url': 'https://ustr.gov/trade-agreements/free-trade-agreements/united-states-mexico-canada-agreement'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ustr/get-document", {
  "url": "https://ustr.gov/trade-agreements/free-trade-agreements/united-states-mexico-canada-agreement"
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
	result, err := c.Run(ctx, "ustr/get-document", sandbase.Params{
		"url": "https://ustr.gov/trade-agreements/free-trade-agreements/united-states-mexico-canada-agreement",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ustr/get-document` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Canonical https://ustr.gov/... page URL.  |

## Details

This API extracts structured content and metadata from a specified Office of the United States Trade Representative (USTR) webpage. It requires a single canonical ustr.gov URL representing a press release, trade agreement, or policy document. The response returns the extracted title, summary, publication date, body text, and source URL.

### Use cases

- Extracting the full text of a free trade agreement overview to store in a regulatory compliance archive.
- Reading the text of a newly announced USTR press release retrieved from a listing endpoint.
- Ingesting Section 301 tariff policy updates into an automated trade monitoring pipeline.
- Populating an internal search index with official USTR trade policy summaries and statements.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ustr/get-document" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://ustr.gov/trade-agreements/free-trade-agreements/united-states-mexico-canada-agreement"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Canonical https://ustr.gov/... page URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "body": "The United States-Mexico-Canada Agreement (USMCA) entered into force on July 1, 2020. The USMCA, which substituted the North America Free Trade Agreement (NA...",
  "published_date": null,
  "summary": "The United States-Mexico-Canada Agreement (USMCA) entered into force on July 1, 2020. The USMCA, which substituted the North America Free Trade Agreement (NA...",
  "title": "United States-Mexico-Canada Agreement",
  "url": "https://ustr.gov/trade-agreements/free-trade-agreements/united-states-mexico-canada-agreement"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The main headline or title of the USTR document. |
| `summary` | An introductory excerpt or overview text extracted from the top of the page. |
| `body` | The complete plain text content extracted from the body of the webpage. |
| `published_date` | The document's publication date, or null if the page does not provide an explicit timestamp. |
| `url` | The canonical ustr.gov URL of the fetched page. |

### Notes

- The request body requires a fully qualified canonical URL starting with https://ustr.gov/.
- Pages without explicit release dates, such as static agreement overviews, will return null for published_date.
- You can discover target URLs by querying [ustr/list-press-releases](list-press-releases.md) or [ustr/list-free-trade-agreements](list-free-trade-agreements.md).
- Data comes from Office of the US Trade Representative and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ustr/get-document.json`](../../../catalog/models/ustr/get-document.json) · Store page: https://www.sandbase.ai/model/ustr/get-document
