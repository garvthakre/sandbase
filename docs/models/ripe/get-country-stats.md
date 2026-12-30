# RIPE NCC / RIPEstat Get Country Stats API: pricing, parameters and code examples

`ripe/get-country-stats` · data API · RIPE NCC / RIPEstat · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ripe-ncc-ripestat.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ripe%2Fget-country-stats#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

When you want the latest routed IPv4/IPv6 prefix counts and ASN counts for an ISO 3166-1 alpha-2 country code.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ripe%2Fget-country-stats#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ripe%2Fget-country-stats#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ripe/get-country-stats", "country": "CH"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ripe/get-country-stats', {'country': 'CH'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ripe/get-country-stats", {
  "country": "CH"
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
	result, err := c.Run(ctx, "ripe/get-country-stats", sandbase.Params{
		"country": "CH",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ripe/get-country-stats` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Number of most recent historical snapshots to include (default 5, max 30).  |
| `country` | string | yes | Two-letter ISO 3166-1 alpha-2 country code (for example 'CH', 'DE', 'NL').  |

## Details

This API returns Internet routing and resource statistics for a specified country, including counts of routed IPv4 and IPv6 prefixes alongside registered and active Autonomous System Numbers (ASNs). It supplies both the most recent data point and a configurable sequence of historical weekly snapshots. Requests require a two-letter ISO 3166-1 alpha-2 country code and optionally accept a limit for historical records.

### Use cases

- Tracking the growth and adoption of routed IPv6 prefixes relative to IPv4 within a country over time.
- Auditing national routing expansion by monitoring active versus allocated Autonomous System Numbers.
- Benchmarking national telecommunications infrastructure and routing footprint against neighboring countries.
- Detecting macro-level routing disruptions or prefix withdraws on a national scale.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ripe/get-country-stats" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"country": "CH"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | Yes | Two-letter ISO 3166-1 alpha-2 country code (for example 'CH', 'DE', 'NL'). |
| `limit` | number | No | Number of most recent historical snapshots to include (default 5, max 30). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country": "CH",
  "history": [
    {
      "asns_ris": 768,
      "asns_stats": 1072,
      "stats_date": "2026-12-28T00:00:00",
      "v4_prefixes_ris": 4985,
      "v6_prefixes_ris": 2678
    }
  ],
  "latest": {
    "asns_ris": 768,
    "asns_stats": 1072,
    "stats_date": "2026-12-28T00:00:00",
    "v4_prefixes_ris": 4985,
    "v6_prefixes_ris": 2678
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `country` | Two-letter ISO 3166-1 alpha-2 country code representing the queried nation. |
| `latest.stats_date` | ISO 8601 timestamp representing the date and time of the most recent data snapshot. |
| `latest.asns_ris` | Number of ASNs associated with the country that are observed actively routing traffic by the Routing Information Service (RIS). |
| `latest.asns_stats` | Total number of ASNs assigned to the country according to Regional Internet Registry (RIR) statistics. |
| `latest.v4_prefixes_ris` | Count of unique IPv4 prefixes routed by networks in the country and detected by RIS collectors. |
| `latest.v6_prefixes_ris` | Count of unique IPv6 prefixes routed by networks in the country and detected by RIS collectors. |
| `history[].stats_date` | ISO 8601 timestamp corresponding to a specific historical snapshot. |
| `history[].asns_ris` | Count of active routed ASNs observed by RIS for that historical date. |
| `history[].v4_prefixes_ris` | Number of routed IPv4 prefixes observed by RIS on that historical date. |
| `history[].v6_prefixes_ris` | Number of routed IPv6 prefixes observed by RIS on that historical date. |

### Notes

- The country parameter expects a standard two-letter ISO 3166-1 alpha-2 code, such as 'CH', 'DE', or 'NL'.
- The limit parameter controls the size of the history array, defaulting to 5 snapshots with a maximum allowed value of 30.
- Historical records are sampled at weekly intervals, as indicated by the seven-day spacing in stats_date.
- To inspect routing details for individual autonomous systems found in these country aggregates, query [ripe/get-asn-overview](get-asn-overview.md) or [ripe/list-announced-prefixes](list-announced-prefixes.md).
- Data comes from RIPE NCC / RIPEstat and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ripe/get-country-stats.json`](../../../catalog/models/ripe/get-country-stats.json) · Store page: https://www.sandbase.ai/model/ripe/get-country-stats
