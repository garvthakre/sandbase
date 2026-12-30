# Twitter Space Details API: pricing, parameters and code examples

`twitter/space` · data API · Twitter · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/twitter.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=twitter%2Fspace#inspect)

**Price:** variable (reference: $0.0012) · **Modes:** sync

Get metadata and audience metrics for an X (Twitter) Space using its URL or ID, including host profiles, speaker rosters, timestamps, and listener counts.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.0012**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=twitter%2Fspace#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=twitter%2Fspace#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "twitter/space", "url": "https://x.com/i/spaces/1OyKAVveDNnGb"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('twitter/space', {'url': 'https://x.com/i/spaces/1OyKAVveDNnGb'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("twitter/space", {
  "url": "https://x.com/i/spaces/1OyKAVveDNnGb"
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
	result, err := c.Run(ctx, "twitter/space", sandbase.Params{
		"url": "https://x.com/i/spaces/1OyKAVveDNnGb",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/twitter/space` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Space URL (e.g. https://x.com/i/spaces/1OyKAVveDNnGb) or the bare Space id.  |

## Details

This endpoint returns details for a specific audio Space on X (Twitter). It provides host information, stage admins, speakers, timestamps, listener attendance, and replay availability. The query requires a full Space URL or a standalone Space ID string.

### Use cases

- Track live attendance and replay view counts for audio events.
- Catalog speakers and hosts participating in specific industry discussions.
- Check whether a finished audio session has an active replay available.
- Log broadcast start and end timestamps to calculate event duration.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/twitter/space" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://x.com/i/spaces/1OyKAVveDNnGb"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Space URL (e.g. https://x.com/i/spaces/1OyKAVveDNnGb) or the bare Space id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "admins": [
      {
        "avatarUrl": "https://pbs.twimg.com/profile_images/1321163587679784960/0ZxKlEKB_normal.jpg",
        "id": "11348282",
        "name": "NASA",
        "username": "NASA"
      }
    ],
    "createdUtc": 1674518222,
    "endedUtc": 1674594114,
    "hostHandle": "NASA",
    "hostId": "11348282",
    "hostName": "NASA",
    "id": "1OyKAVveDNnGb",
    "liveListenerCount": 28566,
    "replayAvailable": true,
    "replayViewCount": 84318,
    "scheduledStartUtc": 1674590400,
    "speakers": [
      {
        "avatarUrl": "https://pbs.twimg.com/profile_images/1767989888916299776/hFYvpxZM_normal.jpg",
        "id": "29472803",
        "name": "NASA Webb Telescope",
        "username": "NASAWebb"
      }
    ],
    "startedUtc": 1674590365,
    "state": "Ended",
    "streamUrl": null,
    "title": "Webb’s First Year in Orbit",
    "url": "https://x.com/i/spaces/1OyKAVveDNnGb"
  },
  "found": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `found` | Indicates whether the requested Space was located. |
| `data.id` | Unique identifier of the Space. |
| `data.title` | Title or topic set for the Space. |
| `data.state` | Broadcast status of the Space, such as Ended. |
| `data.hostHandle` | Username of the account hosting the Space. |
| `data.liveListenerCount` | Total number of users who tuned in while the broadcast was live. |
| `data.replayViewCount` | Number of times the recording has been played after the live session ended. |
| `data.startedUtc` | Unix timestamp in seconds when the Space started. |
| `data.admins[].username` | Username of an administrator managing the Space. |
| `data.speakers[].username` | Username of a participant granted speaking access on stage. |

### Notes

- Accepts either a complete URL (such as https://x.com/i/spaces/1OyKAVveDNnGb) or a raw alphanumeric Space ID.
- The found field returns false if the Space cannot be located or has been fully discarded.
- Timestamps are provided as standard Unix seconds in UTC.

### Pricing

Billed at the data source's reported cost for the call, at most $0.0012 per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/twitter/space.json`](../../../catalog/models/twitter/space.json) · Store page: https://www.sandbase.ai/model/twitter/space
