# Facebook Group Details API: pricing, parameters and code examples

`facebook/group-detail` · data API · Facebook · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/facebook.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=facebook%2Fgroup-detail#inspect)

**Price:** $0.028571 per call · **Modes:** sync

Get public profile details, membership counts, and settings for a Facebook group using its unique group identifier.

## Pricing

- **$0.028571 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=facebook%2Fgroup-detail#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=facebook%2Fgroup-detail#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "facebook/group-detail", "groupId": "668669093781334"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('facebook/group-detail', {'groupId': '668669093781334'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("facebook/group-detail", {
  "groupId": "668669093781334"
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
	result, err := c.Run(ctx, "facebook/group-detail", sandbase.Params{
		"groupId": "668669093781334",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/facebook/group-detail` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `groupId` | string | yes | The Facebook group ID returned by group search.  |

## Details

This endpoint returns profile information, visual assets, and configuration options for a specified Facebook group. It requires a numeric group identifier to fetch details such as member numbers, cover images, and submission permissions.

### Use cases

- Audit public Facebook groups to verify community size and member numbers.
- Retrieve cover image links and group titles for community directories.
- Check whether a group requires administrator approval for new submissions.
- Inspect viewer permission settings and supported reaction types for group interactions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/facebook/group-detail" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"groupId": "668669093781334"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `groupId` | string | Yes | The Facebook group ID returned by group search. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "group_address": {
      "above_feed_bloks_section": {
        "components": [
          {
            "bloks_component": null,
            "do_not_use_nt_component": {
              "bloks_root_component": {
                "gql_variables": "...",
                "root_component": "..."
              },
              "data_diff_content_id": null,
              "data_diff_item_id": null,
              "logging_id": "{\"callsite\":\"{\\\"product\\\":\\\"GROUPS\\\",\\\"feature\\\":\\\"nt_group_mall_featured_section\\\",\\\"oncall\\\":\\\"groups_fb_lite\\\"}\",\"push_phase\":\"C3\",\"version\":1,\"request_id...",
              "native_template_bundles": [],
              "unique_id": "b1slcu6z6g:1"
            }
          }
        ]
      },
      "action_intervention_bottomsheet_action": null,
      "admin_promotion_invite_body_text": null,
      "appeal_experience": null,
      "archived_time": null,
      "beta_streamer_groups_gk": {
        "passes_gk": false
      },
      "bk_join_after_follow_contextual_message_component": null,
      "community_category": "NONE",
      "community_folder_id": "",
      "community_participation_questions": [],
      "cover_photo": {
        "focus": {
          "x": 0.5,
          "y": "0.36585365853659"
        },
        "photo": {
          "id": "10158932665743586",
          "image": {
            "uri": "https://scontent.fhfa1-1.fna.fbcdn.net/v/t39.30808-6/939739226_10165510883503586_1888362414092377686_n.jpg?stp=cp0_dst-jpg_e48_q65_s565x565_tt6&_nc_cat=110&_..."
          }
        }
      },
      "default_actor_contextual_profile_info": {
        "profile_picture": null
      },
      "deny_page_as_member": true,
      "end_of_feed_renderer": null,
      "entity_action": null,
      "entity_action_message": null,
      "entity_actions": [
        {
          "__typename": "ProfileActionGroupForumMembership",
          "accessibility_label": "join Photography group",
          "client_handler": {
            "__typename": "EntityActionJoinGroupForumHandler"
          },
          "fb_icon_name": "group-plus",
          "id": "cHJvZmlsZV9hY3Rpb242Njg2NjkwOTM3ODEzMzQ6MTAwOjo=",
          "is_active": true,
          "strong_id__": "cHJvZmlsZV9hY3Rpb242Njg2NjkwOTM3ODEzMzQ6MTAwOjo=",
          "title": {
            "text": "Join group"
          }
        }
      ],
      "forumGroupsUserBadgesQE": {
        "shouldShowBadgeToNonMembers": false
      },
      "forum_cover_external_member_profiles": {
        "count": 44693
      },
      "forum_member_profiles": {
        "count": 44693
      },
      "funding_subscription_group_join_button_text": null,
      "funding_subscription_info": null,
      "funding_subscription_profile_info": null,
      "funding_target_payment_profile": null,
      "gk_check": {
        "passes_gk": false
      },
      "group_admin_promotion_groupmall_bottomsheet_action": null,
      "group_admin_promotion_inactivity_notice_banner_component": null,
      "group_anonymous_post_info": {
        "post_pending_review_message": "Your post has been submitted and is pending approval by an admin or moderator before it’s published.",
        "post_pending_review_title": "Anonymous post submitted"
      },
      "group_archiving_reduction": {
        "passes_gk": true
      },
      "group_content_views": {
        "edges": [
          {
            "node": {
              "bk_root_action": null,
              "content_view_badge_count": 0,
              "content_view_icon_name": "app-facebook-reels",
              "content_view_title": "Reels",
              "content_view_type": "REELS",
              "content_view_uri": "https://m.facebook.com/groups/668669093781334/reels/",
              "is_default_selected_content_view": false,
              "is_native_templates_tab": false,
              "is_tab_nux_elegible": false,
              "nt_intent": null
            }
          }
        ]
      },
      "group_cover_external_member_profiles": {
        "count": 0
      },
      "group_cover_member_profiles": {
        "count": 44693
      },
      "group_default_actor": {
        "__typename": "User",
        "id": "61597654787562",
        "name": "שמואל אהרוני",
        "profile_picture": {
          "height": 111,
          "uri": "https://scontent.ftlv1-1.fna.fbcdn.net/v/t1.30497-1/453178253_471506465671661_2781666950760530985_n.png?stp=dst-webp_s111x111&_nc_cat=1&ccb=1-7&_nc_sid=136b7...",
          "width": 111
        },
        "strong_id__": "61597654787562"
      },
      "group_membership_questions": {
        "group_native_templates_actions": {
          "nt_group_open_membership_questionnaire_action": {
            "bloks_root_action": null,
            "logging_id": "{\"callsite\":\"{\\\"product\\\":\\\"GROUPS\\\",\\\"feature\\\":\\\"group_membership_questionnaire_screen\\\",\\\"oncall\\\":\\\"groups_admins\\\"}\",\"push_phase\":\"C3\",\"version\":1,\"requ...",
            "native_template_bundles": [],
            "unique_id": "b1slcu6z6g:0"
          }
        },
        "has_membership_questions": false,
        "id": "668669093781334",
        "is_rules_agreement_enabled": false,
        "membership_criteria_questions": [],
        "viewer_invited_by": null,
        "viewer_join_state": "CAN_JOIN",
        "viewer_membership_questions_answer_state": "NO_QUESTION"
      },
      "group_moment": null,
      "group_native_templates_views": {
        "unjoined_group_about_bloks_view": null
      },
      "group_theme_color": {
        "accessibility_label": "steel blue",
        "hexcolor": "FF0081C1",
        "label": "ALUMINIUM"
      },
      "group_type_name_for_content": "GROUP",
      "groups_admin_onboarding": {
        "id": "668669093781334",
        "if_viewer_can_see_onboarding": null
      },
      "groups_mall_footer": {
        "id": "668669093781334",
        "if_viewer_can_see_onboarding": null
      }
    }
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data.group_address.community_category` | The category classification assigned to the community group. |
| `data.group_address.cover_photo.photo.image.uri` | The web address for the group's current cover photo. |
| `data.group_address.deny_page_as_member` | Indicates whether Facebook Pages are restricted from joining the group. |
| `data.group_address.forum_member_profiles.count` | The total number of member profiles registered in the group. |
| `data.group_address.entity_actions[].title.text` | The display label for an action available to the viewer, such as joining the group. |
| `data.group_address.entity_actions[].accessibility_label` | The accessibility description text for the group action. |
| `data.group_address.group_anonymous_post_info.post_pending_review_title` | The status title displayed when an anonymous entry is submitted for moderator review. |
| `data.group_address.group_content_views.edges[].node.content_view_title` | The title of a dedicated media view tab available within the group. |

### Notes

- Supply the target group identifier as a numeric string in the groupId parameter.
- This request targets a single group profile and does not include pagination options.
- Certain nested attributes and Bloks components return null if the requesting viewer lacks permission.

### Pricing

$0.028571 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/facebook/group-detail.json`](../../../catalog/models/facebook/group-detail.json) · Store page: https://www.sandbase.ai/model/facebook/group-detail
