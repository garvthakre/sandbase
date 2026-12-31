# Japan Meteorological Agency Weather Warnings API: pricing, parameters and code examples

`jma-go-jp/get-warnings` · data API · Japan Meteorological Agency · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/japan-meteorological-agency.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=jma-go-jp%2Fget-warnings#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Checking active meteorological warnings, special warnings, and advisories for a Japanese prefecture.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=jma-go-jp%2Fget-warnings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=jma-go-jp%2Fget-warnings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "jma-go-jp/get-warnings"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('jma-go-jp/get-warnings', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("jma-go-jp/get-warnings", {});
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
	result, err := c.Run(ctx, "jma-go-jp/get-warnings", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/jma-go-jp/get-warnings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `area_code` | string |  | 6-digit JMA office area code (default 130000 for Tokyo) or a JMA warning JSON URL.  |

## Details

Returns active weather warnings, special warnings, and advisories issued by the Japan Meteorological Agency (JMA) across regional forecast areas. It accepts an optional six-digit JMA area code or direct warning data URL, defaulting to Tokyo (130000).

### Use cases

- Displaying active regional weather warnings and advisories on Japanese travel or hazard dashboards.
- Triggering automated alerts for operations teams when severe weather codes are issued for a specific district.
- Checking storm, heavy rain, or high wave advisory status prior to dispatching regional transit or maritime transport.
- Logging meteorological warning histories alongside local incident and emergency service data.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/jma-go-jp/get-warnings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `area_code` | string | No | 6-digit JMA office area code (default 130000 for Tokyo) or a JMA warning JSON URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "area_code": "130000",
  "area_count": 4,
  "areas": [
    {
      "area_code": "130010",
      "warnings": [
        {
          "code": null,
          "status": "発表警報・注意報はなし"
        }
      ]
    }
  ],
  "headline_text": "伊豆諸島南部では、強風や高波に注意してください。伊豆諸島北部、伊豆諸島南部では、急な強い雨や落雷、濃霧による視程障害に注意してください。",
  "publishing_office": "気象庁",
  "report_datetime": "2026-05-28T10:16:00+09:00",
  "source_url": "https://www.jma.go.jp/bosai/warning/data/warning/130000.json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `area_code` | The 6-digit JMA forecast office area code returned for the query. |
| `area_count` | The total number of sub-areas included in the report. |
| `areas[].area_code` | The 6-digit identifier for a specific sub-area within the forecast region. |
| `areas[].warnings[].code` | The standard JMA warning or advisory code as a string, or null if no warnings are in effect. |
| `areas[].warnings[].status` | The advisory or warning status in Japanese (such as '継続' for continuing or '発表警報・注意報はなし' for none active). |
| `headline_text` | A Japanese text summary detailing the active weather risks and advised precautions for the region. |
| `publishing_office` | The name of the meteorological office that published the report in Japanese (for example, '気象庁'). |
| `report_datetime` | The publication date and time formatted as an ISO 8601 string with a timezone offset. |
| `source_url` | The public JMA URL where the warning data payload is hosted. |

### Notes

- If no `area_code` is provided in the request, the API defaults to Tokyo (`130000`). Area codes can be looked up using [jma-go-jp/list-areas](list-areas.md).
- All descriptive text, status strings, and advisory summaries are returned in Japanese as generated by the JMA.
- When a sub-area has no active warnings or advisories, `areas[].warnings[].code` is `null` and the status string indicates that none are active.
- Data comes from Japan Meteorological Agency and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/jma-go-jp/get-warnings.json`](../../../catalog/models/jma-go-jp/get-warnings.json) · Store page: https://www.sandbase.ai/model/jma-go-jp/get-warnings
