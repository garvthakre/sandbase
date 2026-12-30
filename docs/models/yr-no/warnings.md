# Yr Warnings API: pricing, parameters and code examples

`yr-no/warnings` · data API · Yr · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/yr.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=yr-no%2Fwarnings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Current severe-weather warnings for Norway and its sea areas.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=yr-no%2Fwarnings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=yr-no%2Fwarnings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "yr-no/warnings"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('yr-no/warnings', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("yr-no/warnings", {});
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
	result, err := c.Run(ctx, "yr-no/warnings", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/yr-no/warnings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A yr.no page URL containing the location id, e.g. https://www.yr.no/en/forecast/daily-table/1-73738/Norway/Oslo/Oslo/Blindern.  |
| `language` | string |  | Text language for names and descriptions: en (English), nb (Bokmål), nn (Nynorsk), sme (Northern Sami).  |
| `location_id` | string |  | Yr location id `<source>-<number>` (e.g. 1-73738 Blindern, 1-92416 Bergen, 2-2950159 Berlin). Station ids `5-<MET station number>` (e.g. 5-18700) pin observations to that station. Pattern: ^[0-9]+-[0-9]+$.  |
| `include_content` | boolean |  | Include the warning text blocks.  |

## Details

This API retrieves active Common Alerting Protocol (CAP) severe-weather warnings issued by MET Norway for Norway and adjacent marine regions. It accepts an optional location identifier or Yr page URL to restrict alerts to a specific place, alongside parameters to specify language and include full descriptive text. If no location is supplied, it returns all currently active warnings nationwide.

### Use cases

- Monitor active gale and storm warnings across Norwegian maritime shipping routes.
- Check whether severe weather alerts are currently active for a specific municipality before dispatching field crews.
- Display color-coded warning banners on regional travel and transportation status dashboards.
- Trigger push notifications when extreme weather advisories change or expire in monitored districts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/yr-no/warnings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_content` | boolean | No | Include the warning text blocks. |
| `language` | string | No | Text language for names and descriptions: en (English), nb (Bokmål), nn (Nynorsk), sme (Northern Sami). |
| `location_id` | string | No | Yr location id `<source>-<number>` (e.g. 1-73738 Blindern, 1-92416 Bergen, 2-2950159 Berlin). Station ids `5-<MET station number>` (e.g. 5-18700) pin observations to that station. Pattern: ^[0-9]+-[0-9]+$. |
| `url` | string | No | A yr.no page URL containing the location id, e.g. https://www.yr.no/en/forecast/daily-table/1-73738/Norway/Oslo/Oslo/Blindern. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 59,
  "language": "en",
  "location_id": null,
  "observed_at_ms": 1798476162536,
  "source_url": "https://www.yr.no/api/v0/warnings?language=en",
  "warnings": [
    {
      "areas": [
        "Andenes - Hekkingen"
      ],
      "content": null,
      "counties": [],
      "effective": "2026-12-27T10:00:00+01:00",
      "event_status": "Ongoing",
      "event_type": "Gale",
      "expires": "2026-12-28T23:00:00+01:00",
      "id": "2.49.0.1.578.0.20261228080948.002_1",
      "is_land": false,
      "is_marine": true,
      "label": "Sea and coast",
      "long_title": "Ongoing: Gale (Andenes - Hekkingen)",
      "municipalities": [],
      "onset": "2026-12-27T10:00:00+01:00",
      "sender_name": "MET Norway",
      "severity": "Moderate",
      "short_title": "Ongoing: Gale",
      "url": "https://www.yr.no/api/v0/warnings/2.49.0.1.578.0.20261228080948.002_1/"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of active warnings returned in the response list. |
| `language` | The language code used for localized text fields, such as 'en', 'nb', 'nn', or 'sme'. |
| `warnings[].id` | The unique identifier string assigned to the specific CAP warning alert. |
| `warnings[].event_type` | The hazard category for the alert, such as 'Gale' or other severe weather phenomena. |
| `warnings[].event_status` | The current state of the alert, such as 'Ongoing'. |
| `warnings[].severity` | The risk classification level of the warning, such as 'Moderate'. |
| `warnings[].onset` | The ISO 8601 timestamp with timezone offset indicating when the weather event begins. |
| `warnings[].expires` | The ISO 8601 timestamp with timezone offset indicating when the warning is scheduled to end. |
| `warnings[].is_marine` | A boolean indicating whether the warning applies to open sea, coastlines, or marine zones. |
| `warnings[].areas[]` | The geographic areas, straits, or named coastal segments covered by the warning. |

### Notes

- To limit warnings to a specific area, provide a `location_id` matching the pattern `^[0-9]+-[0-9]+$` or look up identifiers using [yr-no/search-locations](search-locations.md).
- When querying a specific location that currently has no severe weather advisories, `warnings` returns an empty array.
- Set `include_content` to `true` to receive detailed warning description blocks instead of null in the `content` field.
- Data comes from Yr and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/yr-no/warnings.json`](../../../catalog/models/yr-no/warnings.json) · Store page: https://www.sandbase.ai/model/yr-no/warnings
