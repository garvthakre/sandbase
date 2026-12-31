# Reserve Bank of Australia Release and Speech Text API: pricing, parameters and code examples

`rba-gov-au/get-page` · data API · Reserve Bank of Australia · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/reserve-bank-of-australia.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=rba-gov-au%2Fget-page#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading the full text of a specific RBA media release, monetary policy decision, or speech.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=rba-gov-au%2Fget-page#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=rba-gov-au%2Fget-page#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "rba-gov-au/get-page", "url": "https://www.rba.gov.au/media-releases/2026/mr-26-35.html"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('rba-gov-au/get-page', {'url': 'https://www.rba.gov.au/media-releases/2026/mr-26-35.html'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("rba-gov-au/get-page", {
  "url": "https://www.rba.gov.au/media-releases/2026/mr-26-35.html"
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
	result, err := c.Run(ctx, "rba-gov-au/get-page", sandbase.Params{
		"url": "https://www.rba.gov.au/media-releases/2026/mr-26-35.html",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/rba-gov-au/get-page` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Full rba.gov.au URL or site path (e.g. '/media-releases/2026/mr-26-35.html' or 'https://www.rba.gov.au/media-releases/2026/mr-26-35.html').  |

## Details

This API retrieves the full text and metadata of a specific webpage, speech, or media release from the Reserve Bank of Australia website. It requires a single target URL or site path. The response provides structured page content including the title, publication date, overview description, and an array of body paragraphs.

### Use cases

- Extracting full-text statements on monetary policy decisions for macroeconomic research and policy analysis.
- Archiving official RBA speeches and board appointment notices into an internal regulatory database.
- Displaying complete RBA press releases directly within financial news feeds or investment research portals.
- Parsing central bank announcements into automated natural language processing pipelines for financial sentiment tracking.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/rba-gov-au/get-page" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.rba.gov.au/media-releases/2026/mr-26-35.html"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Full rba.gov.au URL or site path (e.g. '/media-releases/2026/mr-26-35.html' or 'https://www.rba.gov.au/media-releases/2026/mr-26-35.html'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "description": "The Reserve Bank of Australia welcomes the announcement by the Treasurer of appointments to the Payments System Board.",
  "paragraphs": [
    "The Reserve Bank of Australia welcomes the announcement by the Treasurer of appointments to the Payments System Board."
  ],
  "published_date": "10 December 2026",
  "title": "Media Release Appointments to the Payments System Board",
  "url": "https://www.rba.gov.au/media-releases/2026/mr-26-35.html"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `description` | A short summary or introductory overview of the media release or webpage content. |
| `paragraphs` | An array containing the body text of the page separated into individual paragraph strings. |
| `paragraphs[]` | A single text paragraph extracted from the main body of the webpage. |
| `published_date` | The publication date of the page as presented on the site, such as '10 December 2026'. |
| `title` | The primary headline or document title of the publication. |
| `url` | The full canonical URL of the retrieved RBA webpage. |

### Notes

- The `url` parameter accepts either an absolute address like 'https://www.rba.gov.au/media-releases/2026/mr-26-35.html' or a relative path such as '/media-releases/2026/mr-26-35.html'.
- Body text in `paragraphs` is cleaned of raw HTML formatting while preserving original paragraph divisions.
- To discover available article URLs and release paths, use [rba-gov-au/list-feed](list-feed.md).
- Data comes from Reserve Bank of Australia and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/rba-gov-au/get-page.json`](../../../catalog/models/rba-gov-au/get-page.json) · Store page: https://www.sandbase.ai/model/rba-gov-au/get-page
