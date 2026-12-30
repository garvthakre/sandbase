# Verisign RDAP Registrar Lookup API: pricing, parameters and code examples

`rdap-verisign/registrar-lookup` · data API · Verisign RDAP · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/verisign-rdap.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=rdap-verisign%2Fregistrar-lookup#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Follow registrar.iana_id from domain_lookup to the registrar's published contact details.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=rdap-verisign%2Fregistrar-lookup#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=rdap-verisign%2Fregistrar-lookup#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "rdap-verisign/registrar-lookup", "iana_id": "299"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('rdap-verisign/registrar-lookup', {'iana_id': '299'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("rdap-verisign/registrar-lookup", {
  "iana_id": "299"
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
	result, err := c.Run(ctx, "rdap-verisign/registrar-lookup", sandbase.Params{
		"iana_id": "299",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/rdap-verisign/registrar-lookup` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `tld` | string |  | Registry base path to query; the registrar record is the same under both.  |
| `iana_id` | string | yes | IANA registrar id, e.g. 1441 (NameBright), 292 (MarkMonitor), 299 (CSC). Pattern: ^[0-9]{1,10}$.  |

## Details

This API retrieves registrar entity details from the Verisign RDAP registry for .com and .net domains. Given an IANA registrar ID and an optional TLD base path, it returns the registrar's official organization name, postal address, phone, fax, and email contact information. An invalid or non-existent registrar ID results in a not found response.

### Use cases

- Resolve full registrar contact and address details using an IANA ID returned by a domain lookup.
- Automate the collection of official abuse or admin contact channels for accredited registrars.
- Verify legal entity names and corporate jurisdictions for registrars managing .com or .net domains.
- Enrich domain intelligence pipelines with registrar contact metadata.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/rdap-verisign/registrar-lookup" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"iana_id": "299"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `iana_id` | string | Yes | IANA registrar id, e.g. 1441 (NameBright), 292 (MarkMonitor), 299 (CSC). Pattern: ^[0-9]{1,10}$. |
| `tld` | string | No | Registry base path to query; the registrar record is the same under both. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": {
    "city": "Wilmington",
    "country": "US",
    "postal_code": "19808",
    "region": "DE",
    "street": [
      "251 Little Falls Drive"
    ]
  },
  "email": "admin@internationaladmin.com",
  "fax": "tel:302-636-5454",
  "iana_id": "299",
  "name": "CSC Corporate Domains, Inc.",
  "observed_at_ms": 1798474982092,
  "phone": "tel:1 302 636 5400 Ext. 63651",
  "rdap_updated_at": "2026-12-28T16:22:48Z",
  "source_url": "https://rdap.verisign.com/com/v1/entity/299",
  "tld": "com"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `iana_id` | The unique numerical identifier assigned to the registrar by IANA as a string. |
| `name` | The legal name of the accredited domain registrar entity. |
| `email` | The public contact email address registered for the entity. |
| `phone` | The registrar's contact telephone number, formatted with a tel: URI prefix. |
| `fax` | The registrar's contact facsimile number, formatted with a tel: URI prefix. |
| `address.street[]` | Street address lines indicating the physical or mailing location of the registrar. |
| `address.city` | The city where the registrar's office is located. |
| `address.country` | The two-letter ISO country code of the registrar's address. |
| `rdap_updated_at` | The ISO 8601 UTC timestamp indicating when the registry last updated this entity record. |
| `observed_at_ms` | The Unix timestamp in milliseconds when this record was captured. |

### Notes

- The iana_id parameter must be a string containing 1 to 10 numerical digits matching pattern ^[0-9]{1,10}$.
- Registrar data is identical across both .com and .net base paths.
- You can obtain the registrar ID for a specific domain using [rdap-verisign/domain-lookup](domain-lookup.md).
- Data comes from Verisign RDAP and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/rdap-verisign/registrar-lookup.json`](../../../catalog/models/rdap-verisign/registrar-lookup.json) · Store page: https://www.sandbase.ai/model/rdap-verisign/registrar-lookup
