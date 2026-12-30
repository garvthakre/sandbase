# Arizona Registrar of Contractors Get Classification Description API: pricing, parameters and code examples

`azroc-my-site/get-classification-description` · data API · Arizona Registrar of Contractors · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/arizona-registrar-of-contractors.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=azroc-my-site%2Fget-classification-description#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_contractors or get_license, to explain what work a license's classification permits.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=azroc-my-site%2Fget-classification-description#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=azroc-my-site%2Fget-classification-description#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "azroc-my-site/get-classification-description", "license_id": "a0ot0000000NcO3AAK"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('azroc-my-site/get-classification-description', {'license_id': 'a0ot0000000NcO3AAK'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("azroc-my-site/get-classification-description", {
  "license_id": "a0ot0000000NcO3AAK"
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
	result, err := c.Run(ctx, "azroc-my-site/get-classification-description", sandbase.Params{
		"license_id": "a0ot0000000NcO3AAK",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/azroc-my-site/get-classification-description` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `license_id` | string | yes | Salesforce License__c id (15 or 18 characters) from search_contractors, or the detail page URL carrying ?licenseId=.  |

## Details

The Arizona Registrar of Contractors Get Classification Description API retrieves the official scope of work and trade descriptions associated with a specific contractor license. It takes a single Salesforce license ID obtained from contractor searches or license lookups. The response provides the license type, classification title, and detailed descriptions of authorized work in both plain text and HTML.

### Use cases

- Verify whether a specific contractor's license authorizes them to perform plumbing or other specialized trade work.
- Display the official Registrar of Contractors scope of work text inside a contractor compliance dashboard.
- Render formatted HTML descriptions of trade classifications directly onto customer-facing contractor profile pages.
- Audit contractor bids against their legally registered classification boundaries to ensure regulatory compliance.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/azroc-my-site/get-classification-description" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"license_id": "a0ot0000000NcO3AAK"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `license_id` | string | Yes | Salesforce License__c id (15 or 18 characters) from search_contractors, or the detail page URL carrying ?licenseId=. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "classifications": [
    {
      "classification": "C-37 Plumbing",
      "description": "C-37 PLUMBING\n\nInstallation, alteration, and repair of all plumbing when performed solely within property lines and not on public easements or right-of-ways,...",
      "description_html": "C-37 PLUMBING<br><br>Installation, alteration, and repair of all plumbing when performed solely within property lines and not on public easements or right-of...",
      "license_type": "Specialty Commercial"
    }
  ],
  "license_id": "a0ot0000000NcO3AAK",
  "observed_at_ms": 1798437753313,
  "source_url": "https://azroc.my.site.com/AZRoc/s/contractor-search?licenseId=a0ot0000000NcO3AAK"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `classifications[]` | List of license classification objects associated with the specified license. |
| `classifications[].classification` | The classification code and trade title, such as 'C-37 Plumbing'. |
| `classifications[].description` | Plain-text summary of the authorized scope of work with paragraph breaks preserved. |
| `classifications[].description_html` | HTML-formatted scope of work description containing break tags. |
| `classifications[].license_type` | The commercial or residential category of the license, such as 'Specialty Commercial'. |
| `license_id` | The 15- or 18-character Salesforce identifier for the queried license. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the data was retrieved. |
| `source_url` | The official Arizona Registrar of Contractors public search URL for this license record. |

### Notes

- Requires a valid 15- or 18-character Salesforce `license_id`, typically obtained by calling [azroc-my-site/search-contractors](search-contractors.md) or [azroc-my-site/get-license](get-license.md).
- Passing an invalid or unrecognized `license_id` results in a not found response.
- To view all possible trade categories across the state rather than for a single contractor, use [azroc-my-site/list-classifications](list-classifications.md).
- Data comes from Arizona Registrar of Contractors and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/azroc-my-site/get-classification-description.json`](../../../catalog/models/azroc-my-site/get-classification-description.json) · Store page: https://www.sandbase.ai/model/azroc-my-site/get-classification-description
