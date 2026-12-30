# Box Office Mojo Release API: pricing, parameters and code examples

`boxofficemojo/release` · data API · Box Office Mojo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/box-office-mojo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=boxofficemojo%2Frelease#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pass release_id (rl2908456449, from release_group, a chart or title links), a /release/ URL or an old /movies/?id= link, and breakdown daily, weekend (default) or weekly.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=boxofficemojo%2Frelease#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=boxofficemojo%2Frelease#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "boxofficemojo/release", "release_id": "rl2479981313"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('boxofficemojo/release', {'release_id': 'rl2479981313'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("boxofficemojo/release", {
  "release_id": "rl2479981313"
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
	result, err := c.Run(ctx, "boxofficemojo/release", sandbase.Params{
		"release_id": "rl2479981313",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/boxofficemojo/release` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Box Office Mojo /release/ page URL, or an old-site /movies/?id= link, which the site redirects to the film's domestic release. Pattern: ^https?://(www\.)?boxofficemojo\.com/(release\|movies)/.  |
| `breakdown` | string |  | How the run is broken down.  |
| `release_id` | string |  | Release id. Pattern: ^rl[0-9]+$.  |

## Details

This API returns box office performance and release metadata for a single market run of a film. It delivers overall details like distributor, runtime, opening gross, and cumulative earnings alongside a table of daily, weekend, or weekly box office rows. You query it by passing either a release identifier or a Box Office Mojo release URL.

### Use cases

- Analyze a movie's box office hold or percentage drop across consecutive weekends.
- Track theater count expansions and per-theater averages throughout a theatrical run.
- Compare a film's opening weekend gross against its cumulative domestic or worldwide total.
- Retrieve core theatrical metadata including distributor, MPA rating, runtime, and release date.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/boxofficemojo/release" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"release_id": "rl2479981313"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `breakdown` | string | No | How the run is broken down. |
| `release_id` | string | No | Release id. Pattern: ^rl[0-9]+$. |
| `url` | string | No | Box Office Mojo /release/ page URL, or an old-site /movies/?id= link, which the site redirects to the film's domestic release. Pattern: ^https?://(www\.)?boxofficemojo\.com/(release/movies)/. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "area": "Domestic",
  "breakdown": "weekend",
  "details": {
    "budget": null,
    "distributor": "Walt Disney Studios Motion Pictures",
    "genres": [
      "Action"
    ],
    "mpaa_rating": "PG-13",
    "opening": 365317242,
    "opening_theaters": 4020,
    "release_areas": null,
    "release_date": "2026-12-18",
    "release_date_end": null,
    "running_time_minutes": 150,
    "widest_release_theaters": 4020
  },
  "imdb_id": "tt21357150",
  "observed_at_ms": 1798478126727,
  "release_group_grosses": {
    "domestic": 637183377,
    "domestic_percent": 41.2,
    "international": 908000000,
    "international_percent": 58.8,
    "worldwide": 1545183377
  },
  "release_group_id": null,
  "release_group_name": "Original Release",
  "release_id": "rl2479981313",
  "rows": [
    {
      "average": 90874,
      "change_last_week_percent": null,
      "change_previous_day_percent": null,
      "date": null,
      "estimated": false,
      "gross": 365317242,
      "number": 1,
      "period": "Dec 18-20",
      "period_id": "2026W51",
      "rank": 1,
      "theater_change": null,
      "theaters": 4020,
      "to_date": 365317242
    }
  ],
  "title": "Avengers: Doomsday",
  "total_gross": 637183377,
  "url": "https://www.boxofficemojo.com/release/rl2479981313/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `details.distributor` | The company that distributed the release in this market. |
| `details.opening` | Gross box office revenue earned during the opening weekend. |
| `details.opening_theaters` | Number of theaters screening the film during its opening weekend. |
| `details.running_time_minutes` | Film runtime expressed in minutes. |
| `release_group_grosses.worldwide` | Total cumulative earnings across domestic and international releases within the film's release group. |
| `total_gross` | Total cumulative box office revenue earned by this specific market release. |
| `rows[].period` | Calendar label identifying the tracked day, weekend, or week. |
| `rows[].gross` | Box office revenue earned during the specified period. |
| `rows[].theaters` | Number of theaters that screened the film during the period. |
| `rows[].to_date` | Cumulative box office earnings accumulated up to and including this period. |

### Notes

- Provide either a `release_id` (such as `rl2479981313`) or a valid Box Office Mojo `/release/` or legacy `/movies/?id=` page URL.
- The `breakdown` parameter accepts `daily`, `weekend` (default), or `weekly`; most international releases only support weekend reporting and fall back to it automatically.
- For wider aggregations across all international territories of a film, use [boxofficemojo/release-group](release-group.md) or [boxofficemojo/title](title.md).
- Data comes from Box Office Mojo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/boxofficemojo/release.json`](../../../catalog/models/boxofficemojo/release.json) · Store page: https://www.sandbase.ai/model/boxofficemojo/release
