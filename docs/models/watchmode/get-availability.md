# Watchmode streaming availability Get Availability API: pricing, parameters and code examples

`watchmode/get-availability` · data API · Watchmode streaming availability · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/watchmode-streaming-availability.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=watchmode%2Fget-availability#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When the question is only 'where can I watch X (in country Y)'; lighter than get_title.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=watchmode%2Fget-availability#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=watchmode%2Fget-availability#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "watchmode/get-availability", "combined_title_id": "03230017"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('watchmode/get-availability', {'combined_title_id': '03230017'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("watchmode/get-availability", {
  "combined_title_id": "03230017"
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
	result, err := c.Run(ctx, "watchmode/get-availability", sandbase.Params{
		"combined_title_id": "03230017",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/watchmode/get-availability` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `region` | string |  | Optional ISO 3166-1 alpha-2 filter (`GB`, `DE` ...) applied to `providers`. The site decides the current region from the exit IP (US here); this does not change `groups`. Pattern: ^[A-Z]{2}$.  |
| `combined_title_id` | string | yes | Watchmode combined title id: a two-digit type prefix (01 movie, 02 short film, 03 tv series/miniseries, 05 older tv) followed by the numeric title id, e.g. `03230017` (East of Eden, 2026) or `01114299` (East of Eden,…  |

## Details

This API returns streaming, rental, and purchase availability across global regions for a specific movie or television title. It requires a Watchmode combined title ID and accepts an optional two-letter country code to filter global offers. Responses include platform names, direct deep links, stream quality formats, and series episode coverage.

### Use cases

- Checking which streaming services offer a specific movie or TV series in a given country.
- Displaying direct outbound deep links to titles on platforms like Netflix, Prime Video, or Disney+.
- Obtaining provider IDs to query platform-specific catalogs in watchmode/list-titles.
- Verifying whether a streaming service offers full or partial season coverage for a television show.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/watchmode/get-availability" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"combined_title_id": "03230017"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `combined_title_id` | string | Yes | Watchmode combined title id: a two-digit type prefix (01 movie, 02 short film, 03 tv series/miniseries, 05 older tv) followed by the numeric title id, e.g. `03230017` (East of Eden, 2026) or `01114299` (East of Eden, 1955). Returned by search_titles and list_titles; also the poster filename prefix on cdn.watchmode.com. Pattern: ^[0-9]{3,12}$. |
| `region` | string | No | Optional ISO 3166-1 alpha-2 filter (`GB`, `DE` ...) applied to `providers`. The site decides the current region from the exit IP (US here); this does not change `groups`. Pattern: ^[A-Z]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "combined_title_id": "03230017",
  "current_region": "US",
  "groups": [
    {
      "providers": [
        {
          "available_episode_count": 7,
          "format": "4K",
          "name": "Netflix",
          "price": null,
          "provider_id": 203,
          "region": "US",
          "season_coverage": {
            "available_episode_count": 7,
            "available_seasons": [
              1
            ],
            "status": "full",
            "total_episode_count": 7
          },
          "type": "sub",
          "web_link": "https://www.netflix.com/title/81611854"
        }
      ],
      "title": "Subscription",
      "type": "subscription"
    }
  ],
  "no_providers_message": null,
  "observed_at_ms": 1798475576819,
  "provider_count": 53,
  "providers": [
    {
      "available_episode_count": 7,
      "format": "HD",
      "name": "Netflix",
      "price": null,
      "provider_id": 203,
      "region": "AU",
      "season_coverage": {
        "available_episode_count": 7,
        "available_seasons": [
          1
        ],
        "status": "full",
        "total_episode_count": 7
      },
      "type": "sub",
      "web_link": "https://www.netflix.com/title/81611854"
    }
  ],
  "region_filter": null,
  "regions": [
    "AE"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `combined_title_id` | The Watchmode combined title identifier, consisting of a two-digit media type prefix and a numeric title ID. |
| `current_region` | The default two-letter ISO 3166-1 alpha-2 country code used to group offers by access type. |
| `groups[].type` | The access model classification for the group, such as subscription, rent, or buy. |
| `groups[].providers[].format` | The stream resolution format available on the platform, such as HD or 4K. |
| `groups[].providers[].web_link` | Direct URL deep link to the title's listing on the provider's platform. |
| `groups[].providers[].season_coverage.status` | Coverage status indicator for episodic content, such as 'full' when all episodes are available. |
| `no_providers_message` | Informational text returned when the title exists but currently has no active offers in any region. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the availability data was recorded. |
| `provider_count` | Total count of individual regional provider offers returned in the providers array. |
| `providers[].region` | Two-letter ISO 3166-1 alpha-2 country code where the specific offer is valid. |

### Notes

- The required `combined_title_id` uses a prefix denoting media type ('01' movie, '02' short, '03' TV series, '05' older TV) followed by the numeric ID, which can be found using [watchmode/search-titles](search-titles.md).
- Passing the optional `region` parameter filters items in `providers[]` to that country, but does not alter the default region groupings in `groups[]`.
- If a title has no active offers anywhere, the request returns a 200 OK status with empty lists and a descriptive string in `no_providers_message`.
- For comprehensive title metadata like synopsis, cast, and ratings rather than just streaming links, use [watchmode/get-title](get-title.md).
- Data comes from Watchmode streaming availability and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/watchmode/get-availability.json`](../../../catalog/models/watchmode/get-availability.json) · Store page: https://www.sandbase.ai/model/watchmode/get-availability
