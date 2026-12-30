# Yandex Reverse Image Search API: pricing, parameters and code examples

`yandex/reverse-image` · data API · Yandex · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/yandex.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=yandex%2Freverse-image#inspect)

**Price:** variable (reference: $0.0014) · **Modes:** sync

Search Yandex with an image link to retrieve web pages containing the picture, alternative resolutions, and visually similar results.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.0014**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=yandex%2Freverse-image#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=yandex%2Freverse-image#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "yandex/reverse-image", "url": "https://upload.wikimedia.org/wikipedia/commons/a/a9/Example.jpg"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('yandex/reverse-image', {'url': 'https://upload.wikimedia.org/wikipedia/commons/a/a9/Example.jpg'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("yandex/reverse-image", {
  "url": "https://upload.wikimedia.org/wikipedia/commons/a/a9/Example.jpg"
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
	result, err := c.Run(ctx, "yandex/reverse-image", sandbase.Params{
		"url": "https://upload.wikimedia.org/wikipedia/commons/a/a9/Example.jpg",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/yandex/reverse-image` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Public direct link to the image file to search with (.jpg, .png, .webp). Some hosts refuse Yandex's image downloader; such an image is refused with no charge.  |

## Details

This endpoint accepts a public direct URL to an image file and queries Yandex image search. It returns pages embedding the image, other available dimensions of the file, visually related images, and direct search result links.

### Use cases

- Locate the original context and source domain of an uncredited photo.
- Find higher-resolution versions of a low-quality or cropped image.
- Monitor unauthorized web copies and re-hosted graphics for brand protection.
- Identify objects, products, or landmarks by browsing visually related images.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/yandex/reverse-image" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://upload.wikimedia.org/wikipedia/commons/a/a9/Example.jpg"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Public direct link to the image file to search with (.jpg, .png, .webp). Some hosts refuse Yandex's image downloader; such an image is refused with no charge. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "imageUrl": "https://upload.wikimedia.org/wikipedia/commons/a/a9/Example.jpg",
    "otherSizes": [
      {
        "height": 580,
        "image": "https://upload.wikimedia.org/wikipedia/commons/thumb/1/1f/Example_en.svg/560px-Example_en.svg.png",
        "width": 560
      }
    ],
    "searchUrl": "https://yandex.com.tr/gorsel/search?cbir_id=1598221%2F8_r5MB6LwbgthPpb6x_Ogg6135&rpt=imageview",
    "similarImages": [
      {
        "image": "https://c8.alamy.com/comp/KTJBJR/the-term-example-refers-to-a-representative-or-typical-instance-of-KTJBJR.jpg",
        "searchUrl": "https://yandex.com/gorsel/search?img_url=https%3A%2F%2Fc8.alamy.com%2Fcomp%2FKTJBJR%2Fthe-term-example-refers-to-a-representative-or-typical-instance-of-KTJB...",
        "thumbnail": "https://avatars.mds.yandex.net/i?id=5f0b58ade8e2cf0a31b5956094bea716ce99fdb9-5279990-images-thumbs&n=13",
        "title": "AB test A_external_wikipedia (удалю Нейросети в бизнесе Дзен"
      }
    ],
    "sites": [
      {
        "description": "35. AB test A_external_wikipedia (удалю. ",
        "domain": "dzen.ru",
        "image": "https://avatars.dzeninfra.ru/get-zen_doc/271828/pub_6a82e1db555ebb3cfc3a23bd_6a82e1db555ebb3cfc3a23be/scale_1200",
        "imageHeight": 800,
        "imageWidth": 773,
        "thumbnail": "https://avatars.mds.yandex.net/i?id=5f0b58ade8e2cf0a31b5956094bea716ce99fdb9-5279990-images-thumbs&n=13&w=296&h=180",
        "title": "AB test A_external_wikipedia (удалю Нейросети в бизнесе Дзен",
        "url": "https://dzen.ru/a/aoLh21Veuzz8OiO9"
      }
    ]
  },
  "found": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `found` | Indicates whether Yandex found search results for the provided image. |
| `data.imageUrl` | The input image address used for the reverse search query. |
| `data.searchUrl` | Direct link to view the reverse image search results on Yandex. |
| `data.otherSizes[].image` | Link to an alternative size of the query image. |
| `data.otherSizes[].width` | Width in pixels of the alternative image version. |
| `data.otherSizes[].height` | Height in pixels of the alternative image version. |
| `data.similarImages[].image` | Direct link to a visually similar image. |
| `data.similarImages[].title` | Page or media title associated with the similar image. |
| `data.sites[].domain` | Web domain where an instance of the image is hosted. |
| `data.sites[].url` | Webpage address that contains the detected image. |

### Notes

- Input URLs must point directly to public .jpg, .png, or .webp image files.
- Images hosted on servers that block Yandex scrapers will fail to return results.

### Pricing

Billed at the data source's reported cost for the call, at most $0.0014 per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/yandex/reverse-image.json`](../../../catalog/models/yandex/reverse-image.json) · Store page: https://www.sandbase.ai/model/yandex/reverse-image
