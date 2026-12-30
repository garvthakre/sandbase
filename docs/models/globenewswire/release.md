# GlobeNewswire latest press releases Release API: pricing, parameters and code examples

`globenewswire/release` · data API · GlobeNewswire latest press releases · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/globenewswire-latest-press-releases.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=globenewswire%2Frelease#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pull full article text, headlines, issuing company details, categories, and UTC timestamps for any GlobeNewswire press release using its page URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=globenewswire%2Frelease#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=globenewswire%2Frelease#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "globenewswire/release", "url": "https://www.globenewswire.com/news-release/2026/10/27/3389790/0/en/fog%C3%A3o-ga%C3%BAcho-brazilian-steakhouse-surpasses-1-200-google-reviews-reinforcing-its-reputation-as-the-go-to-elk-grove-restaurant.html"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('globenewswire/release', {'url': 'https://www.globenewswire.com/news-release/2026/10/27/3389790/0/en/fog%C3%A3o-ga%C3%BAcho-brazilian-steakhouse-surpasses-1-200-google-reviews-reinforcing-its-reputation-as-the-go-to-elk-grove-restaurant.html'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("globenewswire/release", {
  "url": "https://www.globenewswire.com/news-release/2026/10/27/3389790/0/en/fog%C3%A3o-ga%C3%BAcho-brazilian-steakhouse-surpasses-1-200-google-reviews-reinforcing-its-reputation-as-the-go-to-elk-grove-restaurant.html"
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
	result, err := c.Run(ctx, "globenewswire/release", sandbase.Params{
		"url": "https://www.globenewswire.com/news-release/2026/10/27/3389790/0/en/fog%C3%A3o-ga%C3%BAcho-brazilian-steakhouse-surpasses-1-200-google-reviews-reinforcing-its-reputation-as-the-go-to-elk-grove-restaurant.html",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/globenewswire/release` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | A globenewswire.com release URL: https://www.globenewswire.com/news-release/{yyyy}/{mm}/{dd}/{id}/{org}/{lang}/{slug}.html (an /en/, /fr/ or /de/ prefix is accepted). Query and fragment are ignored.  |

## Details

This API retrieves the full article content and metadata for a single GlobeNewswire press release using its page URL. It returns structured details including the headline, subtitle, body text, issuing company, categories, and UTC timestamps. If the target release ID does not exist, the API returns a not found response.

### Use cases

- Ingesting full press release text into media monitoring and sentiment analysis pipelines.
- Fetching full release content for URLs discovered through the [globenewswire/latest](latest.md) endpoint.
- Tracking corporate disclosures and exact publication timestamps for regulatory compliance.
- Aggregating industry announcements categorized by subjects and keywords.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/globenewswire/release" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.globenewswire.com/news-release/2026/10/27/3389790/0/en/fog%C3%A3o-ga%C3%BAcho-brazilian-steakhouse-surpasses-1-200-google-reviews-reinforcing-its-reputation-as-the-go-to-elk-grove-restaurant.html"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | A globenewswire.com release URL: https://www.globenewswire.com/news-release/{yyyy}/{mm}/{dd}/{id}/{org}/{lang}/{slug}.html (an /en/, /fr/ or /de/ prefix is accepted). Query and fragment are ignored. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "body_text": "Elk Grove, CALIFORNIA, Oct. 27, 2026 (GLOBE NEWSWIRE) -- Fogão Gaúcho Brazilian Steakhouse, an Elk Grove restaurant serving rodízio dinners with unlimited ta...",
  "company": "Fogão Gaúcho Brazilian Steakhouse",
  "dateline": "Sacramento, California, UNITED STATES",
  "keywords": [
    "Fogão Gaúcho Brazilian Steakhouse"
  ],
  "language": "en",
  "modifiedAt": "2026-10-27T22:24:00Z",
  "publishedAt": "2026-10-27T22:24:00Z",
  "source": "globenewswire",
  "subjects": [
    "Food"
  ],
  "subtitle": "Google reviewers rate the Elk Grove dinner restaurant 4.8 stars, citing tableside meats, a stocked salad bar and attentive service",
  "title": "Fogão Gaúcho Brazilian Steakhouse Surpasses 1,200 Google Reviews, Reinforcing Its Reputation as the Go-To Elk Grove Restaurant",
  "url": "https://www.globenewswire.com/news-release/2026/10/27/3389790/0/en/fog%c3%a3o-ga%c3%bacho-brazilian-steakhouse-surpasses-1-200-google-reviews-reinforcing-its..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The main headline of the press release. |
| `subtitle` | The sub-headline providing supplementary context for the release. |
| `body_text` | The full plain-text content of the press release. |
| `company` | The name of the company or organization that issued the release. |
| `dateline` | The geographic location where the news release originated. |
| `publishedAt` | The original publication instant in RFC 3339 UTC format, resolved to the second. |
| `modifiedAt` | The last modification instant in RFC 3339 UTC format, resolved to the second. |
| `language` | The language code of the press release text (such as 'en'). |
| `subjects[]` | Topic and industry classifications assigned to the news release. |
| `keywords[]` | Tags and keyword terms associated with the press release. |

### Notes

- The input url must match the standard GlobeNewswire format: https://www.globenewswire.com/news-release/{yyyy}/{mm}/{dd}/{id}/{org}/{lang}/{slug}.html (prefixes like /en/, /fr/, or /de/ are accepted).
- Any query parameters or fragment identifiers attached to the submitted URL are automatically ignored.
- If the release ID cannot be found on GlobeNewswire, the endpoint returns a not_found error status.
- Release URLs can be discovered in bulk using [globenewswire/latest](latest.md).
- Data comes from GlobeNewswire latest press releases and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/globenewswire/release.json`](../../../catalog/models/globenewswire/release.json) · Store page: https://www.sandbase.ai/model/globenewswire/release
