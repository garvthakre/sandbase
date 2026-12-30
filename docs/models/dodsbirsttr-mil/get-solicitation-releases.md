# DoD SBIR/STTR topics Get Solicitation Releases API: pricing, parameters and code examples

`dodsbirsttr-mil/get-solicitation-releases` · data API · DoD SBIR/STTR topics · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dod-sbir-sttr-topics.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dodsbirsttr-mil%2Fget-solicitation-releases#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get the deadline calendar and instruction documents of a BAA after list_solicitations.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dodsbirsttr-mil%2Fget-solicitation-releases#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dodsbirsttr-mil%2Fget-solicitation-releases#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dodsbirsttr-mil/get-solicitation-releases", "solicitation_cycle_id": 258}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dodsbirsttr-mil/get-solicitation-releases', {'solicitation_cycle_id': 258})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dodsbirsttr-mil/get-solicitation-releases", {
  "solicitation_cycle_id": 258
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
	result, err := c.Run(ctx, "dodsbirsttr-mil/get-solicitation-releases", sandbase.Params{
		"solicitation_cycle_id": 258,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dodsbirsttr-mil/get-solicitation-releases` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `solicitation_cycle_id` | number | yes | From list_solicitations (e.g. 258).  |

## Details

This endpoint returns the release schedule, status, topic counts, and official BAA documentation for a specific DoD SBIR/STTR solicitation cycle. It requires a numerical solicitation_cycle_id, which can be retrieved using the list-solicitations endpoint. Responses include detailed dates for pre-release, open, and close periods alongside references to relevant preface and instruction files.

### Use cases

- Track key submission deadlines including pre-release, open, and close dates for specific solicitation cycles.
- Retrieve file metadata and download references for BAA prefaces and instructions.
- Monitor the count of active versus closed research topics within each release cycle.
- Verify whether a specific release within a solicitation cycle is currently open or closed.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dodsbirsttr-mil/get-solicitation-releases" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"solicitation_cycle_id": 258}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `solicitation_cycle_id` | number | Yes | From list_solicitations (e.g. 258). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 6,
  "observed_at_ms": 1798476770244,
  "releases": [
    {
      "active_topic_count": 0,
      "close_date": "2026-06-03T16:00:00Z",
      "closed": true,
      "closed_topic_count": 64,
      "documents": [
        {
          "file_name": "DoW 2026 SBIR BAA Preface_04132026.pdf",
          "type": "RELEASE_BAA_PREFACE_UPLOAD",
          "updated_at": "2026-05-05T14:50:46Z",
          "upload_id": 1738185,
          "version": 5
        }
      ],
      "open_date": "2026-05-06T12:00:00Z",
      "pre_release_date": "2026-04-13T22:00:00Z",
      "release_id": "3e79cc51ac2743a19cca05abd85deb07_32",
      "release_number": 1,
      "topic_count": 64
    }
  ],
  "solicitation_cycle_id": 258,
  "source_url": "https://www.dodsbirsttr.mil/topics/api/public/baa/258/details"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of releases returned for the given solicitation cycle. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the solicitation release data was retrieved. |
| `solicitation_cycle_id` | The numerical identifier for the solicitation cycle queried. |
| `releases[].release_id` | The unique string identifier for the individual release. |
| `releases[].release_number` | The sequence number of the release within the solicitation cycle. |
| `releases[].closed` | Boolean flag indicating whether the solicitation release window is closed. |
| `releases[].close_date` | The submission deadline for the release as an ISO 8601 UTC timestamp. |
| `releases[].topic_count` | The total number of topics published under this release. |
| `releases[].documents[].file_name` | The file name of the attached BAA document or instruction guide. |
| `releases[].documents[].upload_id` | The unique integer identifier for the uploaded document file. |

### Notes

- Obtain the required `solicitation_cycle_id` integer using [dodsbirsttr-mil/list-solicitations](list-solicitations.md).
- All date and time fields (`pre_release_date`, `open_date`, `close_date`, `updated_at`) are provided as ISO 8601 UTC strings.
- Document types include release prefaces (`RELEASE_BAA_PREFACE_UPLOAD`) and full instructions (`FULL_RELEASE_INSTRUCTION_UPLOAD`), each tracking an incremental version number.
- To review specific research topics associated with these releases, use [dodsbirsttr-mil/search-topics](search-topics.md).
- Data comes from DoD SBIR/STTR topics and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dodsbirsttr-mil/get-solicitation-releases.json`](../../../catalog/models/dodsbirsttr-mil/get-solicitation-releases.json) · Store page: https://www.sandbase.ai/model/dodsbirsttr-mil/get-solicitation-releases
