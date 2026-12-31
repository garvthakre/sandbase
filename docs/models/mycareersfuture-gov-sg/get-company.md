# MyCareersFuture Singapore Company Profile API: pricing, parameters and code examples

`mycareersfuture-gov-sg/get-company` · data API · MyCareersFuture Singapore · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mycareersfuture-singapore.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mycareersfuture-gov-sg%2Fget-company#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Retrieving an employer's official name, SSIC 2020 industry classification, company description, and logo by Singapore UEN.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mycareersfuture-gov-sg%2Fget-company#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mycareersfuture-gov-sg%2Fget-company#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mycareersfuture-gov-sg/get-company", "uen": "196800306E"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mycareersfuture-gov-sg/get-company', {'uen': '196800306E'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mycareersfuture-gov-sg/get-company", {
  "uen": "196800306E"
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
	result, err := c.Run(ctx, "mycareersfuture-gov-sg/get-company", sandbase.Params{
		"uen": "196800306E",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mycareersfuture-gov-sg/get-company` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `uen` | string | yes | Singapore Unique Entity Number (e.g. 196800306E for DBS Bank).  |

## Details

This API retrieves an employer's profile details from MyCareersFuture Singapore by their Unique Entity Number (UEN). It returns corporate data including the registered legal name, company description, hosted logo URL, and Singapore Standard Industrial Classification (SSIC) codes.

### Use cases

- Enriching business databases with standardized Singapore Standard Industrial Classification (SSIC) codes and descriptions.
- Displaying official employer branding and logo assets within job board interfaces or HR applications.
- Verifying registered company names against official Singapore business entity identifiers.
- Supplementing job posting data retrieved from [Search Jobs](search-jobs.md) with detailed employer background information.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mycareersfuture-gov-sg/get-company" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"uen": "196800306E"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `uen` | string | Yes | Singapore Unique Entity Number (e.g. 196800306E for DBS Bank). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "company_url": null,
  "description": "DBS is a leading financial services group in Asia, with over 280 branches across 18 markets. Headquartered and listed in Singapore, DBS has a growing presenc...",
  "employee_count": null,
  "logo_url": "https://static.mycareersfuture.gov.sg/images/company/logos/2b89cb9072e74f2a78d55907ebf093d5/dbs-bank.png",
  "name": "DBS BANK LTD.",
  "source_url": "https://api.mycareersfuture.gov.sg/v2/companies/196800306E",
  "ssic_code": "64120",
  "ssic_description": "FULL BANKS",
  "uen": "196800306E"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `uen` | The Singapore Unique Entity Number identifying the business. |
| `name` | The registered legal name of the company. |
| `description` | A text summary describing the company's business and background. |
| `ssic_code` | The five-digit Singapore Standard Industrial Classification (SSIC) industry code. |
| `ssic_description` | The official industry activity name corresponding to the SSIC code. |
| `logo_url` | The HTTPS URL to the employer's hosted logo image, or null if no logo is available. |
| `company_url` | The company's external website link, or null if not provided. |
| `employee_count` | The reported employee headcount bracket or number, or null if unspecified. |
| `source_url` | The direct platform API reference URL for this employer's profile. |

### Notes

- The `uen` parameter must be provided as a standard Singapore Unique Entity Number string (such as `196800306E`).
- Fields such as `company_url` and `employee_count` may return `null` if the employer did not complete those sections on their profile.
- To find individual job vacancies associated with an employer, use [Search Jobs](search-jobs.md) or fetch specific vacancy details with [Get Job](get-job.md).
- Data comes from MyCareersFuture Singapore and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mycareersfuture-gov-sg/get-company.json`](../../../catalog/models/mycareersfuture-gov-sg/get-company.json) · Store page: https://www.sandbase.ai/model/mycareersfuture-gov-sg/get-company
