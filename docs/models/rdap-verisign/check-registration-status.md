# Verisign RDAP Check Registration Status API: pricing, parameters and code examples

`rdap-verisign/check-registration-status` · data API · Verisign RDAP · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/verisign-rdap.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=rdap-verisign%2Fcheck-registration-status#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Screening several candidate .com/.net names for availability.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=rdap-verisign%2Fcheck-registration-status#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=rdap-verisign%2Fcheck-registration-status#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "rdap-verisign/check-registration-status", "domains": ["verisign.com"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('rdap-verisign/check-registration-status', {'domains': ['verisign.com']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("rdap-verisign/check-registration-status", {
  "domains": [
    "verisign.com"
  ]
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
	result, err := c.Run(ctx, "rdap-verisign/check-registration-status", sandbase.Params{
		"domains": []any{"verisign.com"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/rdap-verisign/check-registration-status` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `domains` | array | yes | Candidate names with TLD, e.g. ["noahsconstruction.com", "noahs-construction.com"]. Duplicates are collapsed.  |

## Details

This API checks the Verisign registry registration status for up to 25 domain names in a single batch request. It accepts a list of domain names and returns whether each name is currently registered, along with basic registration details or error states.

### Use cases

- Screening lists of candidate .com and .net domain names for immediate availability during branding exercises.
- Checking the expiration dates and assigned registrars across multiple existing portfolio domains.
- Filtering bulk name suggestions down to unregistered candidates before deeper analysis.
- Monitoring when specific registered domains transition to an unregistered or error status.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/rdap-verisign/check-registration-status" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"domains": ["verisign.com"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `domains` | array<string> | Yes | Candidate names with TLD, e.g. ["noahsconstruction.com", "noahs-construction.com"]. Duplicates are collapsed. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "error_count": 0,
  "observed_at_ms": 1798477860115,
  "registered_count": 1,
  "results": [
    {
      "domain": "verisign.com",
      "error": null,
      "expiration_date": "2034-06-01T04:00:00Z",
      "input": "verisign.com",
      "registered": true,
      "registrar_iana_id": "299",
      "registrar_name": "CSC Corporate Domains, Inc.",
      "source_url": "https://rdap.verisign.com/com/v1/domain/verisign.com",
      "status": [
        "client delete prohibited"
      ]
    }
  ],
  "unregistered_count": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of domain names processed in the response. |
| `observed_at_ms` | Unix timestamp in milliseconds when the registry lookups were executed. |
| `registered_count` | Number of queried domains confirmed as registered in the registry. |
| `unregistered_count` | Number of queried domains that returned a 404 from the registry. |
| `results[].domain` | Normalized domain name that was queried. |
| `results[].registered` | Boolean flag indicating whether the domain is present in the registry, or null if an error occurred. |
| `results[].expiration_date` | ISO 8601 timestamp representing the domain's current expiration date. |
| `results[].registrar_name` | Name of the accredited registrar managing the domain. |
| `results[].status[]` | Array of EPP status strings currently applied to the domain in the registry. |
| `results[].error` | Error code such as invalid_syntax, unsupported_tld, or upstream_error if the lookup failed, otherwise null. |

### Notes

- Accepts an array of up to 25 candidate domain names per request; duplicate domains in the input are automatically collapsed.
- A registered value of false indicates the domain is absent from the Verisign registry, but does not guarantee it can be purchased, as reserved or premium names cannot be distinguished.
- For the complete RDAP record of a single domain name, use [rdap-verisign/domain-lookup](domain-lookup.md).
- Data comes from Verisign RDAP and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/rdap-verisign/check-registration-status.json`](../../../catalog/models/rdap-verisign/check-registration-status.json) · Store page: https://www.sandbase.ai/model/rdap-verisign/check-registration-status
