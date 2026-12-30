# NFL.com Teams API: pricing, parameters and code examples

`nfl/teams` · data API · NFL.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nfl-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nfl%2Fteams#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve a club name or abbreviation to its UUID before calling team_roster or injury_report, or list the league.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nfl%2Fteams#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nfl%2Fteams#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nfl/teams"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nfl/teams', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nfl/teams", {});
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
	result, err := c.Run(ctx, "nfl/teams", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nfl/teams` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `season` | number |  | Season year (e.g. 2026). Defaults to the current league calendar season.  |
| `conference` | string |  | Restrict to one conference: AFC or NFC. Pattern: ^([Aa][Ff][Cc]\|[Nn][Ff][Cc])$.  |

## Details

This API returns profile and directory data for NFL teams across a given season, including IDs, abbreviations, divisions, venues, brand colors, and official links. All request parameters are optional, defaulting to the current league calendar year.

### Use cases

- Look up team UUIDs by club name or abbreviation before querying team-specific endpoints like rosters or injury reports.
- Display conference and division groupings for league standings and team directories.
- Retrieve official logo URLs and team hex color codes for UI styling.
- Fetch stadium details such as venue names, venue IDs, and host cities for each franchise.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nfl/teams" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `conference` | string | No | Restrict to one conference: AFC or NFC. Pattern: ^([Aa][Ff][Cc]/[Nn][Ff][Cc])$. |
| `season` | number | No | Season year (e.g. 2026). Defaults to the current league calendar season. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "conference": null,
  "count": 32,
  "country": "US",
  "language": "en",
  "observed_at_ms": 1798475789661,
  "season": 2026,
  "source_url": "https://www.nfl.com/teams/",
  "teams": [
    {
      "abbreviation": "AZ",
      "conference": "NFC",
      "conference_name": "National Football Conference",
      "division": "NFC West",
      "full_name": "Arizona Cardinals",
      "id": "10403800-517c-7b8c-65a3-c61b95d86123",
      "location": "Arizona",
      "logo_url": "https://static.www.nfl.com/t_q-best/league/api/clubs/logos/AZ",
      "nfl_shop_url": "https://www.nflshop.com/arizona-cardinals/t-36045697+z-9791086-4017153551?_s=bm-nflcom-team-page-buy-gear-052220-Cardinals",
      "nickname": "Cardinals",
      "official_website_url": "https://www.azcardinals.com/",
      "owners": "Michael Bidwill",
      "primary_color": "#97233F",
      "secondary_color": "#000000",
      "socials": [
        {
          "link": "https://www.facebook.com/arizonacardinals",
          "platform": "Facebook"
        }
      ],
      "venues": [
        {
          "city": "Glendale",
          "country": "USA",
          "id": "00081907-ad83-307e-8d26-209df8e6df50",
          "name": "State Farm Stadium"
        }
      ],
      "web_url": "https://www.nfl.com/teams/arizona-cardinals/",
      "year_established": 1920
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of team objects returned in the response. |
| `season` | The four-digit season year associated with the returned team directory. |
| `teams[].id` | Unique UUID assigned to the team club. |
| `teams[].abbreviation` | Two- or three-letter standard team abbreviation code. |
| `teams[].conference` | Conference abbreviation code, either AFC or NFC. |
| `teams[].division` | Full name of the division the team belongs to (e.g., NFC West). |
| `teams[].primary_color` | Primary team brand color represented as a 6-character hex code string starting with #. |
| `teams[].venues[].id` | Unique UUID assigned to the home venue. |
| `teams[].venues[].name` | Full official name of the stadium or arena. |
| `teams[].year_established` | Four-digit calendar year when the franchise was founded. |

### Notes

- Use the returned `teams[].id` values to query team-specific endpoints like [nfl/team-roster](team-roster.md) and [nfl/injury-report](injury-report.md).
- The `conference` filter only accepts case-insensitive 'AFC' or 'NFC'; passing null or omitting it returns clubs from both conferences.
- The `season` parameter takes a numeric year and defaults to the current active season when omitted.
- Data comes from NFL.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nfl/teams.json`](../../../catalog/models/nfl/teams.json) · Store page: https://www.sandbase.ai/model/nfl/teams
