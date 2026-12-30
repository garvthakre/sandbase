# Serpstat Backlinks Summary API: pricing, parameters and code examples

`serpstat/backlinks-summary` · data API · Serpstat · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/serpstat.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=serpstat%2Fbacklinks-summary#inspect)

**Price:** variable (reference: $0.04) · **Modes:** sync

Summarise a domain's backlink profile: Serpstat domain rank, referring domains, IPs and subnets, backlinks by type, and recent changes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.04)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=serpstat%2Fbacklinks-summary#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=serpstat%2Fbacklinks-summary#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "serpstat/backlinks-summary", "query": "serpstat.com"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('serpstat/backlinks-summary', {'query': 'serpstat.com'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("serpstat/backlinks-summary", {
  "query": "serpstat.com"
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
	result, err := c.Run(ctx, "serpstat/backlinks-summary", sandbase.Params{
		"query": "serpstat.com",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/serpstat/backlinks-summary` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Domain to analyse, such as serpstat.com.  |
| `searchType` | string |  | domain or domain_with_subdomains (Serpstat's default). URL modes are not supported here.  |

## Details

The Serpstat Backlinks Summary API returns an aggregated overview of a domain's link profile, including total backlink counts, link types, referring network infrastructure, and recent deltas. It requires a target domain query and a search scope parameter. URL-level lookups are not supported by this endpoint.

### Use cases

- Audit the net gain or loss of backlinks and referring domains over recent reporting periods.
- Evaluate the structural distribution of a backlink profile across text, image, redirect, and canonical link types.
- Assess backlink network diversity by monitoring unique referring IP addresses and subnets.
- Check a domain's overall authority score using the Serpstat domain rank metric.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/serpstat/backlinks-summary" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "serpstat.com", "searchType": "domain_with_subdomains"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Domain to analyse, such as serpstat.com. |
| `searchType` | string | No | domain or domain_with_subdomains (Serpstat's default). URL modes are not supported here. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "id": "1",
  "result": {
    "data": {
      "alternate_backlinks": 0,
      "alternate_backlinks_change": 0,
      "backlinks": 219892,
      "backlinks_change": -344,
      "backlinks_from_mainpages": 253,
      "backlinks_from_mainpages_change": 3,
      "canonical_backlinks": 16,
      "canonical_backlinks_change": 0,
      "dofollow_backlinks": 114769,
      "dofollow_backlinks_change": -837,
      "external_domains": 3110,
      "external_domains_change": 36,
      "external_links": 98936,
      "external_links_change": 532,
      "external_malicious_domains": 0,
      "external_malicious_domains_change": 0,
      "form_backlinks": 86,
      "form_backlinks_change": 0,
      "frame_backlinks": 0,
      "frame_backlinks_change": 0,
      "image_backlinks": 188442,
      "image_backlinks_change": -118,
      "nofollow_backlinks": 105123,
      "nofollow_backlinks_change": 493,
      "redirect_backlinks": 540,
      "redirect_backlinks_change": 0,
      "redirected_domains": 0,
      "referring_domains": 5808,
      "referring_domains_change": -25,
      "referring_ip_addresses": 3406,
      "referring_ip_addresses_change": -17,
      "referring_malicious_domains": 1,
      "referring_malicious_domains_change": 1,
      "referring_subnets": 2121,
      "referring_subnets_change": -8,
      "rss_backlinks": 0,
      "rss_backlinks_change": 0,
      "sersptat_domain_rank": 58,
      "text_backlinks": 30808,
      "text_backlinks_change": -226
    },
    "summary_info": {
      "order": null,
      "sort": null
    }
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `result.data.sersptat_domain_rank` | Serpstat domain rank score representing the overall link authority of the analyzed domain. |
| `result.data.backlinks` | Total count of external backlinks pointing to the target domain. |
| `result.data.backlinks_change` | Net change in total backlink count compared to the previous measurement period. |
| `result.data.dofollow_backlinks` | Total number of backlinks that do not carry the nofollow attribute. |
| `result.data.referring_domains` | Number of unique domains linking to the target domain. |
| `result.data.referring_ip_addresses` | Total number of unique IP addresses hosting referring domains. |
| `result.data.referring_subnets` | Total number of unique C-class subnets hosting referring domains. |
| `result.data.image_backlinks` | Total number of backlinks originating from image tags. |
| `result.data.referring_malicious_domains` | Number of referring domains identified as malicious. |

### Notes

- The searchType parameter must be set to either 'domain' or 'domain_with_subdomains'; specific URL paths are not accepted.
- Every aggregate count metric in the result.data object has an accompanying *_change field indicating the delta since the prior crawl update.
- The endpoint returns a single summary object per query and does not use pagination.
- Data comes from Serpstat and is returned as the source publishes it.

### Pricing

$0.04 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/serpstat/backlinks-summary.json`](../../../catalog/models/serpstat/backlinks-summary.json) · Store page: https://www.sandbase.ai/model/serpstat/backlinks-summary
