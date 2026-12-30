# FCC Consumer Guide API: pricing, parameters and code examples

`fcc/consumer-guide` · data API · FCC · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fcc.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fcc%2Fconsumer-guide#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get FCC consumer guide text, summaries, metadata tags, outbound links, and printable PDF URLs by submitting a page slug or guide URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fcc%2Fconsumer-guide#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fcc%2Fconsumer-guide#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fcc/consumer-guide", "slug": "dial-211-essential-community-services"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fcc/consumer-guide', {'slug': 'dial-211-essential-community-services'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fcc/consumer-guide", {
  "slug": "dial-211-essential-community-services"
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
	result, err := c.Run(ctx, "fcc/consumer-guide", sandbase.Params{
		"slug": "dial-211-essential-community-services",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fcc/consumer-guide` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted https://www.fcc.gov/consumers/guides/{slug} URL; alternative to `slug`.  |
| `slug` | string |  | Guide slug, the last path segment of the guide URL. Pattern: ^[a-z0-9][a-z0-9-]{1,150}$.  |

## Details

The FCC Consumer Guide API retrieves structured content from an official FCC consumer guide page. It accepts either the guide's URL slug or the full FCC guide URL as input. The returned data includes the guide's title, full body text, summary, metadata tags, extracted outbound links, and a direct link to the printable PDF version.

### Use cases

- Verify official FCC guidance and recommendations on consumer telecom topics like 211, 988, or robocall protections.
- Extract and audit external resource links and agency contact points published within a consumer guide.
- Retrieve the direct link to the official printable PDF version of a guide for offline distribution.
- Track update dates and bureau authorship for FCC consumer advisory materials.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fcc/consumer-guide" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "dial-211-essential-community-services"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | No | Guide slug, the last path segment of the guide URL. Pattern: ^[a-z0-9][a-z0-9-]{1,150}$. |
| `url` | string | No | A pasted https://www.fcc.gov/consumers/guides/{slug} URL; alternative to `slug`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "body_text": "In many states, dialing \"211\" provides individuals and families in need with a shortcut through what can be a bewildering maze of health and human service ag...",
  "bureau": "Consumer and Governmental Affairs",
  "date_updated": "2024-04-18T12:00:00Z",
  "links": [
    {
      "href": "https://www.211.org/",
      "text": "211.org"
    }
  ],
  "observed_at_ms": 1798476791689,
  "printable_pdf_url": "https://www.fcc.gov/sites/default/files/dial_211_for_essential_community_services.pdf",
  "slug": "dial-211-essential-community-services",
  "summary": "In many states, dialing “211” provides individuals and families in need with a shortcut through what may be a bewildering maze of health and human service ag...",
  "tags": [
    "Consumers"
  ],
  "title": "Dial 211 for Essential Community Services",
  "url": "https://www.fcc.gov/consumers/guides/dial-211-essential-community-services"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The headline title of the FCC consumer guide. |
| `summary` | A short introductory synopsis or abstract of the guide. |
| `body_text` | The complete narrative text of the consumer guide. |
| `bureau` | The FCC bureau or office responsible for publishing the guide, such as Consumer and Governmental Affairs. |
| `date_updated` | The ISO 8601 UTC timestamp indicating when the guide was last revised on the FCC website. |
| `links[].href` | The target URL of a link embedded in the guide's body. |
| `links[].text` | The anchor text associated with the embedded link. |
| `printable_pdf_url` | The direct URL to the official downloadable PDF version of the guide. |
| `tags[]` | Topic categories assigned to the guide by the FCC. |
| `observed_at_ms` | Unix millisecond timestamp recording when the guide content was fetched. |

### Notes

- Requests accept either a `slug` (matching `^[a-z0-9][a-z0-9-]{1,150}$`) or a full guide `url` on `https://www.fcc.gov/consumers/guides/`.
- If a provided slug or URL does not exist on the FCC site, the endpoint returns a `not_found` error rather than a 200 HTML error page.
- For regulatory dockets related to consumer guide topics, search filings using [fcc/ecfs-filings](ecfs-filings.md).
- Data comes from FCC and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fcc/consumer-guide.json`](../../../catalog/models/fcc/consumer-guide.json) · Store page: https://www.sandbase.ai/model/fcc/consumer-guide
