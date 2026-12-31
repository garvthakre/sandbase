# TMDB Person Details API: pricing, parameters and code examples

`tmdb/get-person` · data API · TMDB · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tmdb.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tmdb%2Fget-person#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Who someone is and what they have been in or worked on.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tmdb%2Fget-person#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tmdb%2Fget-person#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tmdb/get-person", "person_id": 1373737}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tmdb/get-person', {'person_id': 1373737})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tmdb/get-person", {
  "person_id": 1373737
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
	result, err := c.Run(ctx, "tmdb/get-person", sandbase.Params{
		"person_id": 1373737,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tmdb/get-person` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A themoviedb.org person URL; alternative to person_id.  |
| `person_id` | number |  | TMDB person id.  |

## Details

This API retrieves biographical information and filmography details for an individual listed on TMDB. It returns personal attributes like birth details, biography, aliases, and profile image, alongside a list of credits across film and television. Requests require either a numerical TMDB person ID or a full TMDB person page URL.

### Use cases

- Displaying an actor or crew member profile page with their biography, headshot, and birth details.
- Listing a person's complete career filmography including roles and TV episode counts.
- Highlighting an individual's top known-for titles alongside their total verified credit count.
- Resolving alternative name spellings and stage aliases for talent identity verification.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tmdb/get-person" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"person_id": 1373737}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `person_id` | number | No | TMDB person id. |
| `url` | string | No | A themoviedb.org person URL; alternative to person_id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "also_known_as": [
    "Florence Rose C. M. Pugh"
  ],
  "biography": "Florence Pugh (born 3 January 1996) is an English actress. Her accolades include a British Independent Film Award, in addition to nominations for an Academy ...",
  "birthday": "1996-01-03",
  "credits": [
    {
      "department": "Acting",
      "episode_count": 1,
      "media_type": "tv",
      "role": "Self",
      "title": "I'm a LA… Get Me Out of Here!",
      "tmdb_id": 334936,
      "url": "https://www.themoviedb.org/tv/334936-i-m-a-la-get-me-out-of-here",
      "year": null
    }
  ],
  "deathday": null,
  "gender": "Female",
  "homepage": null,
  "known_credits": 67,
  "known_for": [
    {
      "media_type": "movie",
      "title": "Midsommar",
      "tmdb_id": 530385,
      "url": "https://www.themoviedb.org/movie/530385-midsommar"
    }
  ],
  "known_for_department": "Acting",
  "name": "Florence Pugh",
  "observed_at_ms": 1797263131058,
  "person_id": 1373737,
  "place_of_birth": "Oxford, Oxfordshire, England, UK",
  "profile_url": "https://image.tmdb.org/t/p/w500/qqDsryavx9rwSMhDAxW6OC7oNQg.jpg",
  "url": "https://www.themoviedb.org/person/1373737-florence-pugh"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | The primary full name of the person. |
| `birthday` | The person's date of birth in ISO 8601 (YYYY-MM-DD) format, or null if unknown. |
| `known_for_department` | The primary industry department associated with the person, such as Acting or Directing. |
| `known_credits` | The total number of credits associated with the person on TMDB. |
| `profile_url` | Direct URL to the person's portrait image hosted on TMDB. |
| `credits[].title` | The title of the movie or TV show associated with the credit entry. |
| `credits[].role` | The character portrayed or crew job performed, or null if unlisted. |
| `credits[].episode_count` | The number of TV episodes the person participated in, or null for movies. |
| `known_for[].tmdb_id` | The TMDB numeric identifier for a title highlighted as one of the person's most prominent works. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds recording when the record was captured. |

### Notes

- Pass either person_id as an integer or url as a string; only one parameter is required per request.
- Fields such as deathday, homepage, or credits[].year return null when the data is absent or unavailable.
- To look up a person's ID by name, use [tmdb/search](search.md).
- To retrieve full metadata for any credit listed in the response, query [tmdb/get-title](get-title.md) using the credit's tmdb_id.
- Data comes from TMDB and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tmdb/get-person.json`](../../../catalog/models/tmdb/get-person.json) · Store page: https://www.sandbase.ai/model/tmdb/get-person
