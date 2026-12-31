# Coursera Partner Details API: pricing, parameters and code examples

`coursera/get-partner` · data API · Coursera · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/coursera.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=coursera%2Fget-partner#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Looking up a Coursera partner institution's official description, website, and location.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=coursera%2Fget-partner#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=coursera%2Fget-partner#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "coursera/get-partner", "partner": "stanford"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('coursera/get-partner', {'partner': 'stanford'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("coursera/get-partner", {
  "partner": "stanford"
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
	result, err := c.Run(ctx, "coursera/get-partner", sandbase.Params{
		"partner": "stanford",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/coursera/get-partner` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `partner` | string | yes | Partner shortName (e.g. stanford, google, deeplearning-ai) or Coursera partner URL.  |

## Details

The Coursera Get Partner API returns organizational profile details for a university or industry partner on Coursera. It requires a single parameter specifying the partner's shortName or its public Coursera partner URL.

### Use cases

- Displaying an institution's official name, branding logo, and location on an educational directory.
- Resolving a Coursera partner URL into a unique internal partner ID and structured metadata.
- Linking external course listings back to the official website of the offering institution.
- Verifying organization descriptions and affiliations for accredited content providers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/coursera/get-partner" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"partner": "stanford"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `partner` | string | Yes | Partner shortName (e.g. stanford, google, deeplearning-ai) or Coursera partner URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "description": "Stanford Online is Stanford University's online education portal, providing worldwide access to flexible learning opportunities taught by Stanford faculty an...",
  "id": "1",
  "location": "Stanford,us",
  "logo": "https://d3njjcbhbojbot.cloudfront.net/api/utilities/v1/imageproxy/http://coursera-university-assets.s3.amazonaws.com/59/a46dd76be04ce8b5577ce63747275a/160x60...",
  "name": "Stanford Online",
  "short_name": "stanford",
  "source_url": "https://api.coursera.org/api/partners.v1?q=shortName&shortName=stanford&fields=name%2CshortName%2Cdescription%2Clinks%2Clocation%2Clogo",
  "url": "https://www.coursera.org/partners/stanford",
  "website": "http://online.stanford.edu/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique numeric identifier for the partner institution as a string. |
| `name` | Official display name of the university or corporate partner. |
| `short_name` | Unique alphanumeric slug identifying the partner on Coursera. |
| `description` | Full text biography or overview of the institution. |
| `location` | City or region and two-letter country code of the institution, separated by a comma. |
| `logo` | HTTPS URL pointing to the partner's hosted logo image asset. |
| `website` | External HTTP or HTTPS URL to the institution's primary website. |
| `url` | Canonical Coursera web page URL for the partner's catalog. |
| `source_url` | Coursera API endpoint used to query the underlying partner fields. |

### Notes

- The `partner` input accepts either a slug like `stanford` or a full Coursera URL like `https://www.coursera.org/partners/stanford`.
- This endpoint returns details for a single organization; it does not list individual courses offered by the partner.
- To retrieve course content provided by an institution, use [coursera/list-courses](list-courses.md) or look up a specific course with [coursera/get-course](get-course.md).
- Data comes from Coursera and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/coursera/get-partner.json`](../../../catalog/models/coursera/get-partner.json) · Store page: https://www.sandbase.ai/model/coursera/get-partner
