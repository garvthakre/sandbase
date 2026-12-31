# The Numbers Movie Financials API: pricing, parameters and code examples

`the-numbers/get-movie` · data API · The Numbers · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/the-numbers.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=the-numbers%2Fget-movie#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a movie slug (from search_movies, a chart or a top list) or a the-numbers.com movie URL and want its money: grosses, budget, disc sales or run history.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=the-numbers%2Fget-movie#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=the-numbers%2Fget-movie#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "the-numbers/get-movie", "movie": "Avatar-(2009)"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('the-numbers/get-movie', {'movie': 'Avatar-(2009)'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("the-numbers/get-movie", {
  "movie": "Avatar-(2009)"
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
	result, err := c.Run(ctx, "the-numbers/get-movie", sandbase.Params{
		"movie": "Avatar-(2009)",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/the-numbers/get-movie` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `movie` | string | yes | Movie slug such as Avatar-(2009), or its URL https://www.the-numbers.com/movie/Avatar-(2009).  |
| `history` | string |  | Domestic history to include in box_office_history. Default weekend; daily can be several hundred rows.  |

## Details

The Numbers Get Movie returns detailed financial and metadata records for a single film, including domestic, international, and worldwide box office grosses, production budget, home video sales, and release history. It requires a movie slug or a full the-numbers.com movie URL, with an optional setting to select weekend, daily, or weekly box office tracking rows.

### Use cases

- Analyze a film's domestic theatrical performance over time using historical gross, theater count, and rank progression.
- Evaluate movie profitability by comparing production budgets against worldwide grosses and domestic disc sales.
- Inspect territory-by-territory international box office performance and overseas release dates.
- Retrieve core production metadata including runtime, MPA ratings, genres, and associated studio distributors.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/the-numbers/get-movie" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"movie": "Avatar-(2009)"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `history` | string | No | Domestic history to include in box_office_history. Default weekend; daily can be several hundred rows. |
| `movie` | string | Yes | Movie slug such as Avatar-(2009), or its URL https://www.the-numbers.com/movie/Avatar-(2009). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "box_office_history": [
    {
      "change_pct": null,
      "date": "2009-12-18",
      "estimate": false,
      "gross": 77025481,
      "per_theater": 22313,
      "period_number": 1,
      "previews": false,
      "rank": 1,
      "theaters": 3452,
      "total_gross": 77025481
    }
  ],
  "creative_type": "Science Fiction",
  "details": {
    "Award nomination": "2010 Oscars Best Picture Nominee",
    "Award win": "Golden Globe Winner Best Picture—Drama",
    "Cast, crew, or production detail": "Invented Language , Motion Capture Performance , Slow Motion Scene , Visual Effects , Voiceover/Narration",
    "Character Appearance": "Jake Sully , Neytiri",
    "Film format": "3-D , 3-D - Shot in 3-D , IMAX: DMR",
    "Filming location (city or town)": "Playa Vista, CA , Wellington, New Zealand",
    "Filming location (country)": "New Zealand , United States",
    "Filming location (production facility)": "Hughes Aircraft studio, Playa Vista, CA , Stone Street Studios, Wellington, New Zealand",
    "Filming location (state or county)": "California, United States , Los Angeles County, CA",
    "Plot point": "Death of a Sibling , Death of a Twin , Environment , Genetic Engineering , Humans as Aliens , Interspecies Romance , Language Barrier , Romance , Twins , Whe...",
    "Social setting": "Alien Invasion"
  },
  "domestic_box_office": 785221649,
  "domestic_releases": [
    {
      "date": "2009-12-18",
      "distributor": "20th Century Fox",
      "release_type": "Wide",
      "text": "December 18th, 2009 (Wide) by 20th Century Fox"
    }
  ],
  "domestic_share_pct": 26.9,
  "franchise": "Avatar",
  "genre": "Action",
  "history": "weekend",
  "inflation_adjusted_domestic_box_office": 1208635334,
  "international_box_office": 2138484377,
  "languages": [
    "English"
  ],
  "legs": 10.19,
  "max_theaters": 3461,
  "mpa_rating": "PG-13 for intense epic battle sequences and warfare, sensuality, language and some smoking. (Rating bulletin 2133, 8/11/2010)",
  "observed_at_ms": 1798478148901,
  "opening_theaters": 3452,
  "opening_weekend": 77025481,
  "opusdata_id": "122040100",
  "poster_url": "https://media.the-numbers.com/images/movie-posters/Avatar.jpg",
  "production_budget": 237000000,
  "production_companies": [
    "20th Century Fox"
  ],
  "production_countries": [
    "United States"
  ],
  "production_method": "Animation/Live Action",
  "running_time_minutes": 162,
  "slug": "Avatar-(2009)",
  "source": "Original Screenplay",
  "source_url": "https://www.the-numbers.com/movie/Avatar-(2009)",
  "subgenre": "Action Adventure",
  "synopsis": "Jake Sully is a wounded ex-marine, thrust into an effort to settle and exploit Pandora, an exotic moon rich in bio-diversity and inhabited by the Na’vi, a te...",
  "territories": [
    {
      "engagements": null,
      "max_theaters": null,
      "opening_theaters": null,
      "opening_weekend": null,
      "release_date": "2010-01-01",
      "report_date": "2026-10-28",
      "territory": "Argentina",
      "total_box_office": 1851813
    }
  ],
  "title": "Avatar",
  "url": "https://www.the-numbers.com/movie/Avatar-(2009)",
  "video_release": "April 22nd, 2010 by Fox Home Entertainment",
  "video_sales": {
    "bluray": 224382385,
    "dvd": 210080744,
    "total": 434463129
  },
  "worldwide_box_office": 2923706026,
  "year": 2009
}
```

### Response fields

| Field | Meaning |
|---|---|
| `domestic_box_office` | Total lifetime domestic box office earnings in US dollars. |
| `worldwide_box_office` | Total lifetime global box office earnings across all markets in US dollars. |
| `production_budget` | Reported production cost of the film in US dollars. |
| `box_office_history[].gross` | Box office revenue earned during the specific tracking period in US dollars. |
| `box_office_history[].theaters` | Number of theaters screening the film during the tracking period. |
| `video_sales.total` | Combined estimated domestic DVD and Blu-ray sales revenue in US dollars. |
| `territories[].territory` | Name of the international country or territory reporting box office results. |
| `territories[].total_box_office` | Cumulative box office earnings recorded for the specified territory in US dollars. |
| `running_time_minutes` | Official runtime of the film measured in minutes. |

### Notes

- The `movie` parameter accepts either a raw slug like `Avatar-(2009)`—retrievable via [the-numbers/search-movies](search-movies.md)—or the full URL.
- The `history` parameter defaults to `weekend`, but setting it to `daily` returns substantially larger responses covering several hundred individual dates.
- Franchise-wide data referenced in the `franchise` field can be queried using [the-numbers/get-franchise](get-franchise.md).
- Data comes from The Numbers and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/the-numbers/get-movie.json`](../../../catalog/models/the-numbers/get-movie.json) · Store page: https://www.sandbase.ai/model/the-numbers/get-movie
