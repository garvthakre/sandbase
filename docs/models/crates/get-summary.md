# crates.io Registry Summary API: pricing, parameters and code examples

`crates/get-summary` · data API · crates.io · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/crates-io.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=crates%2Fget-summary#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

A snapshot of the registry: size, trending crates, popular keywords and categories.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=crates%2Fget-summary#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=crates%2Fget-summary#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "crates/get-summary"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('crates/get-summary', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("crates/get-summary", {});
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
	result, err := c.Run(ctx, "crates/get-summary", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/crates/get-summary` with the body above minus `model`.

## Details

This endpoint returns an aggregate snapshot of the crates.io package registry, including global package totals, overall download counts, and curated rankings of new and popular crates. It also lists the most frequently used categories and keywords across the ecosystem. The request requires no parameters or request body.

### Use cases

- Displaying global Rust package registry health metrics on an analytics dashboard.
- Monitoring recently published crates and new version updates in real time.
- Identifying trending crates based on recent versus all-time download counts.
- Exploring high-traffic crate categories and keywords to guide package catalog navigation.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/crates/get-summary" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "just_updated": [
    {
      "crate_url": "https://crates.io/crates/pq402-wire",
      "created_at": "2026-12-25T07:16:44.424185Z",
      "default_version": "0.9.2",
      "description": "Parses and verifies PQ402 payments: Solana TransactionV2 with two ML-DSA-44 signers",
      "documentation": "https://docs.rs/pq402-wire",
      "downloads": 10,
      "exact_match": false,
      "homepage": "https://pq402.com",
      "max_stable_version": "0.9.2",
      "max_version": "0.9.2",
      "name": "pq402-wire",
      "newest_version": "0.9.2",
      "num_versions": 7,
      "recent_downloads": 10,
      "repository": "https://github.com/pq402/pq402",
      "trustpub_only": false,
      "updated_at": "2026-12-28T16:27:41.152038Z",
      "yanked": false
    }
  ],
  "most_downloaded": [
    {
      "crate_url": "https://crates.io/crates/hashbrown",
      "created_at": "2018-10-29T14:28:15.767024Z",
      "default_version": "0.17.2",
      "description": "A Rust port of Google's SwissTable hash map",
      "documentation": null,
      "downloads": 3760462917,
      "exact_match": false,
      "homepage": null,
      "max_stable_version": "0.17.2",
      "max_version": "0.17.2",
      "name": "hashbrown",
      "newest_version": "0.17.2",
      "num_versions": 57,
      "recent_downloads": 1198191135,
      "repository": "https://github.com/rust-lang/hashbrown",
      "trustpub_only": true,
      "updated_at": "2026-11-22T01:08:02.018306Z",
      "yanked": false
    }
  ],
  "most_recently_downloaded": [
    {
      "crate_url": "https://crates.io/crates/syn",
      "created_at": "2016-09-07T15:22:40.491981Z",
      "default_version": "3.0.12",
      "description": "Parser for Rust source code",
      "documentation": "https://docs.rs/syn",
      "downloads": 3733447872,
      "exact_match": false,
      "homepage": null,
      "max_stable_version": "3.0.12",
      "max_version": "3.0.12",
      "name": "syn",
      "newest_version": "3.0.12",
      "num_versions": 365,
      "recent_downloads": 1220700878,
      "repository": "https://github.com/dtolnay/syn",
      "trustpub_only": false,
      "updated_at": "2026-12-28T01:22:05.538805Z",
      "yanked": false
    }
  ],
  "new_crates": [
    {
      "crate_url": "https://crates.io/crates/purifier",
      "created_at": "2026-12-28T16:26:19.711363Z",
      "default_version": "0.2.2",
      "description": "Clean user HTML like two common HTMLPurifier profiles: no HTML, or a few plain tags",
      "documentation": null,
      "downloads": 0,
      "exact_match": false,
      "homepage": null,
      "max_stable_version": "0.2.2",
      "max_version": "0.2.2",
      "name": "purifier",
      "newest_version": "0.2.2",
      "num_versions": 1,
      "recent_downloads": null,
      "repository": "https://github.com/lavluda/purifier-rs",
      "trustpub_only": false,
      "updated_at": "2026-12-28T16:26:19.711363Z",
      "yanked": false
    }
  ],
  "num_crates": 428859,
  "num_downloads": 665774877119,
  "observed_at_ms": 1798475261855,
  "popular_categories": [
    {
      "crates_count": 46183,
      "created_at": "2016-12-30T23:42:37.777395Z",
      "description": "Crates that provide developer-facing features such as testing, debugging, linting, performance profiling, autocompletion, formatting, and more.",
      "name": "Development tools",
      "slug": "development-tools"
    }
  ],
  "popular_keywords": [
    {
      "crates_count": 19935,
      "created_at": "2014-12-13T23:17:17.65177Z",
      "keyword": "cli"
    }
  ],
  "source_url": "https://crates.io/api/v1/summary"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `num_crates` | Total count of unique crates registered on crates.io. |
| `num_downloads` | Cumulative download count across all versions of all crates in the registry. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the summary snapshot was recorded. |
| `just_updated[].name` | Package name of a crate that received a recent version release. |
| `just_updated[].default_version` | The latest default semantic version string for the crate. |
| `most_downloaded[].downloads` | Total lifetime download count for the specified crate. |
| `most_recently_downloaded[].recent_downloads` | Total downloads recorded for the crate over the recent tracking window (the last 90 days). |
| `new_crates[].created_at` | ISO 8601 UTC timestamp recording when the crate was initially created. |
| `popular_categories[].slug` | URL-safe unique identifier for the category. |
| `popular_categories[].crates_count` | Total number of crates associated with the category. |

### Notes

- This endpoint does not accept query parameters or request headers for filtering; it returns a fixed, cached summary.
- All ranked collections (such as `new_crates`, `just_updated`, and `most_downloaded`) return fixed sets of up to 10 entries and do not support pagination.
- To retrieve individual crate details or historical download numbers, query [crates/get-crate](get-crate.md) or [crates/get-downloads](get-downloads.md).
- Data comes from crates.io and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/crates/get-summary.json`](../../../catalog/models/crates/get-summary.json) · Store page: https://www.sandbase.ai/model/crates/get-summary
