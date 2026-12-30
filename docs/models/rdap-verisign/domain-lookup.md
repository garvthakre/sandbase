# Verisign RDAP Domain Lookup API: pricing, parameters and code examples

`rdap-verisign/domain-lookup` · data API · Verisign RDAP · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/verisign-rdap.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=rdap-verisign%2Fdomain-lookup#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here for any question about one specific .com/.net/.cc/.name domain.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=rdap-verisign%2Fdomain-lookup#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=rdap-verisign%2Fdomain-lookup#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "rdap-verisign/domain-lookup", "domain": "verisign.com"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('rdap-verisign/domain-lookup', {'domain': 'verisign.com'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("rdap-verisign/domain-lookup", {
  "domain": "verisign.com"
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
	result, err := c.Run(ctx, "rdap-verisign/domain-lookup", sandbase.Params{
		"domain": "verisign.com",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/rdap-verisign/domain-lookup` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A Verisign RDAP domain URL, e.g. https://rdap.verisign.com/com/v1/domain/google.com. Mutually exclusive with domain. Pattern: ^https?://.  |
| `domain` | string |  | Second-level domain name with its TLD, e.g. noahsconstruction.com, verisign.net, nic.cc. Case-insensitive; Unicode (U-label) names are accepted and converted to punycode. Give domain or url.  |

## Details

Returns registry RDAP metadata for a single domain name within Verisign-operated TLDs, including .com, .net, .cc, and .name. Each record contains registration and expiration dates, sponsoring registrar contact details, active nameservers, EPP status codes, and DNSSEC DS records. Requests require either a domain name or a direct Verisign RDAP URL.

### Use cases

- Look up the expiration date and lifecycle timestamps for an existing .com or .net domain.
- Retrieve the sponsoring registrar's IANA ID, abuse contact email, and registrar RDAP endpoint.
- Check whether a domain is actively delegation-signed and extract its DNSSEC DS records.
- Inspect EPP status flags to identify domain transfer, update, or deletion locks.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/rdap-verisign/domain-lookup" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"domain": "verisign.com"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `domain` | string | No | Second-level domain name with its TLD, e.g. noahsconstruction.com, verisign.net, nic.cc. Case-insensitive; Unicode (U-label) names are accepted and converted to punycode. Give domain or url. |
| `url` | string | No | A Verisign RDAP domain URL, e.g. https://rdap.verisign.com/com/v1/domain/google.com. Mutually exclusive with domain. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "dnssec": {
    "delegation_signed": true,
    "ds_records": [
      {
        "algorithm": 8,
        "digest": "206D88653C43D99BF4567BBD7DF9C078DB357F59AA183741024D345723052E88",
        "digest_type": 2,
        "key_tag": 55204
      }
    ]
  },
  "domain": "verisign.com",
  "expiration_date": "2034-06-01T04:00:00Z",
  "handle": "2703255_DOMAIN_COM-VRSN",
  "last_changed_at": "2025-02-07T17:08:30Z",
  "nameservers": [
    "av1.nstld.com"
  ],
  "observed_at_ms": 1798477865053,
  "rdap_updated_at": "2026-12-28T17:10:48Z",
  "registered": true,
  "registrar": {
    "abuse_email": "domainabuse@cscglobal.com",
    "abuse_phone": "tel:8887802723",
    "iana_id": "299",
    "name": "CSC Corporate Domains, Inc.",
    "rdap_url": "https://rdap.cscglobal.com/dbs/rdap-api/v1/domain/VERISIGN.COM",
    "website": "http://cscdbs.com"
  },
  "registration_date": "1995-06-02T04:00:00Z",
  "source_url": "https://rdap.verisign.com/com/v1/domain/verisign.com",
  "status": [
    "client delete prohibited"
  ],
  "tld": "com",
  "unicode_name": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `domain` | The queried second-level domain and TLD in lowercase ASCII representation. |
| `registration_date` | Initial domain registration timestamp in ISO 8601 UTC format. |
| `expiration_date` | Registry expiration timestamp in ISO 8601 UTC format. |
| `last_changed_at` | Timestamp when the domain record was last updated in the registry database, formatted as ISO 8601 UTC. |
| `status[]` | EPP status code string applied to the domain, such as client transfer prohibited. |
| `nameservers[]` | Fully qualified host name of an authoritative nameserver delegated for the domain. |
| `registrar.iana_id` | IANA registrar identifier number for the sponsoring registrar as a string. |
| `registrar.abuse_email` | Designated email address for reporting domain abuse to the sponsoring registrar. |
| `dnssec.delegation_signed` | Boolean flag indicating whether DNSSEC delegation signer records are active at the registry. |
| `dnssec.ds_records[].key_tag` | Numeric identifier matching the corresponding DNSKEY record in the delegated zone. |

### Notes

- Inputs are normalized automatically: trailing dots are removed, uppercase characters are lowercased, and internationalized domain names (U-labels) are converted to punycode A-labels.
- The parameters domain and url are mutually exclusive; pass exactly one per request.
- Unregistered domains return a not_found error, while subdomains, invalid syntax, or unsupported non-Verisign TLDs return an invalid_input error.
- To check availability across multiple candidate domains at once, use [rdap-verisign/check-registration-status](check-registration-status.md).
- Data comes from Verisign RDAP and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/rdap-verisign/domain-lookup.json`](../../../catalog/models/rdap-verisign/domain-lookup.json) · Store page: https://www.sandbase.ai/model/rdap-verisign/domain-lookup
