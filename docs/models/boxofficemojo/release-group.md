# Box Office Mojo Release Group API: pricing, parameters and code examples

`boxofficemojo/release-group` · data API · Box Office Mojo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/box-office-mojo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=boxofficemojo%2Frelease-group#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pass the film's title as query (plus year when titles repeat) to open its original release, or release_group_id (gr1400852997, from title's release_groups) for a re-release, or a /releasegroup/ URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=boxofficemojo%2Frelease-group#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=boxofficemojo%2Frelease-group#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "boxofficemojo/release-group", "release_group_id": "gr531714565"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('boxofficemojo/release-group', {'release_group_id': 'gr531714565'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("boxofficemojo/release-group", {
  "release_group_id": "gr531714565"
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
	result, err := c.Run(ctx, "boxofficemojo/release-group", sandbase.Params{
		"release_group_id": "gr531714565",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/boxofficemojo/release-group` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Box Office Mojo /releasegroup/ page URL. Pattern: ^https?://(www\.)?boxofficemojo\.com/releasegroup/.  |
| `year` | number |  | Release year to pick between films of the same title (The Lion King 1994 or 2019). Only with query.  |
| `query` | string |  | Film title, such as Oppenheimer or The Lion King. Resolved through Box Office Mojo search; no IMDb id needed.  |
| `release_group_id` | string |  | Release group id. Pattern: ^gr[0-9]+$.  |

## Details

This API retrieves box office data for a specific film release group, such as an original theatrical run or a later re-release. It returns overall domestic, international, and worldwide grosses, alongside a list of regional market releases with opening figures and individual release identifiers. Queries can be made using a film title, a Box Office Mojo release group ID, or a release group page URL.

### Use cases

- Look up opening weekend and total box office earnings for specific international territories.
- Retrieve individual market release IDs to feed into granular chart and tracking endpoints.
- Compare domestic versus international gross percentages for a film's initial theatrical run.
- Inspect market-by-market release dates across global regions for distribution timeline tracking.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/boxofficemojo/release-group" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"release_group_id": "gr531714565"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | No | Film title, such as Oppenheimer or The Lion King. Resolved through Box Office Mojo search; no IMDb id needed. |
| `release_group_id` | string | No | Release group id. Pattern: ^gr[0-9]+$. |
| `url` | string | No | Box Office Mojo /releasegroup/ page URL. Pattern: ^https?://(www\.)?boxofficemojo\.com/releasegroup/. |
| `year` | number | No | Release year to pick between films of the same title (The Lion King 1994 or 2019). Only with query. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "alternatives": [],
  "description": "A dramatization of the life story of J. Robert Oppenheimer, the physicist who had a large hand in the development of the atomic bombs that brought an end to ...",
  "grosses": {
    "domestic": 330078895,
    "domestic_percent": 33.8,
    "international": 645732438,
    "international_percent": 66.2,
    "worldwide": 975811333
  },
  "imdb_id": "tt15398776",
  "matched": null,
  "name": "Original Release",
  "observed_at_ms": 1798478127741,
  "release_group_id": "gr531714565",
  "releases": [
    {
      "area": "Domestic",
      "gross": 330078895,
      "opening": 82455420,
      "region": "Domestic",
      "release_date": "2023-07-21",
      "release_id": "rl3725886209",
      "url": "https://www.boxofficemojo.com/release/rl3725886209/"
    }
  ],
  "title": "Oppenheimer",
  "url": "https://www.boxofficemojo.com/releasegroup/gr531714565/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `release_group_id` | The unique identifier for the release group, formatted as 'gr' followed by digits. |
| `title` | The title of the film. |
| `grosses.domestic` | Total domestic box office earnings in US dollars. |
| `grosses.international` | Total international box office earnings in US dollars. |
| `grosses.worldwide` | Total worldwide box office gross in US dollars. |
| `releases[].area` | The country or commercial territory name for the specific market release. |
| `releases[].release_date` | The release date in the given market, formatted as YYYY-MM-DD. |
| `releases[].opening` | The opening weekend box office gross for the market in US dollars. |
| `releases[].gross` | The lifetime box office gross in that specific territory in US dollars. |
| `releases[].release_id` | The market-specific release identifier formatted as 'rl' followed by digits. |

### Notes

- You can query by 'release_group_id', a Box Office Mojo 'url', or a 'query' film title with an optional 'year' parameter to resolve disambiguations.
- To obtain 'release_group_id' values for films with multiple re-releases, use the [boxofficemojo/title](title.md) endpoint.
- The returned 'releases[].release_id' values can be used to query daily, weekend, and weekly figures via [boxofficemojo/release](release.md).
- Data comes from Box Office Mojo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/boxofficemojo/release-group.json`](../../../catalog/models/boxofficemojo/release-group.json) · Store page: https://www.sandbase.ai/model/boxofficemojo/release-group
