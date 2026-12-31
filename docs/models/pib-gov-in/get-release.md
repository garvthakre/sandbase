# Press Information Bureau India Release Details API: pricing, parameters and code examples

`pib-gov-in/get-release` · data API · Press Information Bureau India · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/press-information-bureau-india.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pib-gov-in%2Fget-release#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Get full PIB India press release details, including title, ministry, timestamp, and text, using a release ID with optional language and region IDs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pib-gov-in%2Fget-release#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pib-gov-in%2Fget-release#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pib-gov-in/get-release", "prid": "2079998"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pib-gov-in/get-release', {'prid': '2079998'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pib-gov-in/get-release", {
  "prid": "2079998"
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
	result, err := c.Run(ctx, "pib-gov-in/get-release", sandbase.Params{
		"prid": "2079998",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/pib-gov-in/get-release` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `prid` | string | yes | Numeric PIB Press Release ID (e.g. '2079998') or a pib.gov.in URL containing PRID=...  |
| `lang_id` | number |  | Optional language ID (default 1 = English).  |
| `region_id` | number |  | Optional region ID (default 3 = PIB Delhi).  |

## Details

This API retrieves the full details of a single Press Information Bureau (PIB) India release, including its title, issuing ministry, publication timestamp, and cleaned text body. It requires a PIB Press Release ID (PRID) or a direct pib.gov.in URL, with optional parameters for language and region.

### Use cases

- Extracting the full text of an official government statement using a PRID obtained from a news alert.
- Archiving official ministerial press releases by their unique release identifier.
- Ingesting cleaned government statements into an internal policy analysis pipeline.
- Retrieving language-specific versions of a known press release using the language ID parameter.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pib-gov-in/get-release" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prid": "2079998"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `lang_id` | number | No | Optional language ID (default 1 = English). |
| `prid` | string | Yes | Numeric PIB Press Release ID (e.g. '2079998') or a pib.gov.in URL containing PRID=... |
| `region_id` | number | No | Optional region ID (default 3 = PIB Delhi). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "body": "The President of India, Smt Droupadi Murmu paid floral tributes to Dr Rajendra Prasad, the first President of India on his birth anniversary at Rashtrapati B...",
  "ministry": "President's Secretariat",
  "posted_on": "Posted On: 03 DEC 2024 11:54AM by PIB Delhi",
  "prid": "2079998",
  "subtitle": null,
  "title": "President of India pays floral tributes to Dr Rajendra Prasad on his birth anniversary",
  "url": "https://www.pib.gov.in/PressReleasePage.aspx?PRID=2079998"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `body` | The cleaned, full-text content of the press release. |
| `ministry` | The name of the government department or ministry that issued the release. |
| `posted_on` | The formatted timestamp and issuing office string, indicating the date, time, and PIB bureau. |
| `prid` | The unique numeric identifier of the press release as a string. |
| `subtitle` | The secondary headline of the release, or null if no subtitle is provided. |
| `title` | The primary headline or title of the press release. |
| `url` | The canonical web URL on pib.gov.in for the press release. |

### Notes

- The `prid` parameter accepts either a standalone numeric ID (e.g., '2079998') or a full URL from pib.gov.in that contains a PRID query parameter.
- If omitted, `lang_id` defaults to 1 (English) and `region_id` defaults to 3 (PIB Delhi).
- To discover available release IDs, use [pib-gov-in/list-releases](list-releases.md) or track new announcements via [pib-gov-in/get-rss-feed](get-rss-feed.md).
- Data comes from Press Information Bureau India and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pib-gov-in/get-release.json`](../../../catalog/models/pib-gov-in/get-release.json) · Store page: https://www.sandbase.ai/model/pib-gov-in/get-release
