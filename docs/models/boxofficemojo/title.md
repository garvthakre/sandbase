# Box Office Mojo Title API: pricing, parameters and code examples

`boxofficemojo/title` · data API · Box Office Mojo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/box-office-mojo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=boxofficemojo%2Ftitle#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pass the film's title as query, such as {"query":"Oppenheimer"}, adding year when several films share the title; no IMDb id is needed.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=boxofficemojo%2Ftitle#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=boxofficemojo%2Ftitle#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "boxofficemojo/title", "imdb_id": "tt15398776"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('boxofficemojo/title', {'imdb_id': 'tt15398776'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("boxofficemojo/title", {
  "imdb_id": "tt15398776"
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
	result, err := c.Run(ctx, "boxofficemojo/title", sandbase.Params{
		"imdb_id": "tt15398776",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/boxofficemojo/title` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Box Office Mojo /title/ page URL. Pattern: ^https?://(www\.)?boxofficemojo\.com/title/.  |
| `year` | number |  | Release year to pick between films of the same title (The Lion King 1994 or 2019). Only with query.  |
| `query` | string |  | Film title, such as Oppenheimer or The Lion King. Resolved through Box Office Mojo search; no IMDb id needed.  |
| `imdb_id` | string |  | IMDb title id. Pattern: ^tt[0-9]+$.  |

## Details

This API returns comprehensive box office metrics, metadata, release groups, and territory-level earnings for a single film. Requests accept a film title string with an optional release year, a standard IMDb title ID, or a Box Office Mojo title URL.

### Use cases

- Comparing domestic versus international box office splits for theatrical releases.
- Populating movie catalog pages with running time, MPA rating, poster URLs, and domestic distributor names.
- Tracking lifetime earnings broken down across individual international country markets.
- Retrieving release group identifiers to inspect original theatrical runs versus subsequent re-releases.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/boxofficemojo/title" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"imdb_id": "tt15398776"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `imdb_id` | string | No | IMDb title id. Pattern: ^tt[0-9]+$. |
| `query` | string | No | Film title, such as Oppenheimer or The Lion King. Resolved through Box Office Mojo search; no IMDb id needed. |
| `url` | string | No | Box Office Mojo /title/ page URL. Pattern: ^https?://(www\.)?boxofficemojo\.com/title/. |
| `year` | number | No | Release year to pick between films of the same title (The Lion King 1994 or 2019). Only with query. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "alternatives": [],
  "description": "A dramatization of the life story of J. Robert Oppenheimer, the physicist who had a large hand in the development of the atomic bombs that brought an end to ...",
  "details": {
    "budget": null,
    "distributor": "Universal Pictures",
    "genres": [
      "Biography"
    ],
    "mpaa_rating": "R",
    "opening": 82455420,
    "opening_theaters": null,
    "release_areas": "APAC, EMEA",
    "release_date": "2023-07-19",
    "release_date_end": null,
    "running_time_minutes": 180,
    "widest_release_theaters": null
  },
  "grosses": {
    "domestic": 330078895,
    "domestic_percent": 33.8,
    "international": 645732438,
    "international_percent": 66.2,
    "worldwide": 975811333
  },
  "imdb_id": "tt15398776",
  "markets": [
    {
      "area": "Domestic",
      "lifetime_gross": 330078895,
      "rank": null,
      "region": "Domestic",
      "releases": null
    }
  ],
  "matched": null,
  "observed_at_ms": 1798478126504,
  "poster_url": "https://m.media-amazon.com/images/M/MV5BN2JkMDc5MGQtZjg3YS00NmFiLWIyZmQtZTJmNTM5MjVmYTQ4XkEyXkFqcGc@._V1_SY278_CR2,0,184,278_.jpg",
  "release_groups": [
    {
      "areas": null,
      "domestic": 330078895,
      "international": 645732438,
      "name": "Original Release",
      "release_group_id": "gr531714565",
      "rollout": null,
      "url": "https://www.boxofficemojo.com/releasegroup/gr531714565/",
      "worldwide": 975811333
    }
  ],
  "title": "Oppenheimer",
  "url": "https://www.boxofficemojo.com/title/tt15398776/",
  "year": 2023
}
```

### Response fields

| Field | Meaning |
|---|---|
| `details.distributor` | The primary domestic theatrical distributor for the film. |
| `details.opening` | Gross domestic opening weekend box office revenue in US dollars. |
| `details.running_time_minutes` | Total film duration measured as an integer number of minutes. |
| `grosses.worldwide` | Total cumulative theatrical revenue generated globally in US dollars. |
| `grosses.domestic_percent` | The percentage share of total worldwide gross attributable to the domestic market. |
| `markets[].area` | The specific country or territory where the box office earnings were recorded. |
| `markets[].lifetime_gross` | Cumulative box office receipts within the specified market in US dollars. |
| `release_groups[].release_group_id` | Unique identifier for a specific theatrical run, such as an original release or re-release. |

### Notes

- Requests can identify a film via `imdb_id` (format `^tt[0-9]+$`), a text `query`, or a Box Office Mojo `url`.
- When using `query`, pass the optional `year` parameter to distinguish between films or remakes sharing the same name.
- If a title query returns an unintended film, inspect the `alternatives` array or query [boxofficemojo/search](search.md) for full search results.
- To retrieve theater counts and daily rollouts for a run, pass the `release_group_id` to [boxofficemojo/release-group](release-group.md).
- Data comes from Box Office Mojo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/boxofficemojo/title.json`](../../../catalog/models/boxofficemojo/title.json) · Store page: https://www.sandbase.ai/model/boxofficemojo/title
