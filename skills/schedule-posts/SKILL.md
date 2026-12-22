---
name: schedule-posts
description: Write, check and publish or schedule social media posts on the user's connected SmartlyQ accounts, in the user's own time zone. Use when the user wants to post, schedule or plan social media posts, or to retry a failed post.
---

Use this when the user wants to post, schedule or plan social media posts.

1. Call `list_social_accounts` (and `list_account_groups` when the user names a group or a client) to find the accounts. Use only accounts from these lists.
2. Draft the post. Use `generate_caption` for a caption written for one network and `rewrite_content` to rewrite the user's text. Media is added from a link the user gives (a public image or video URL); this connector does not create images or videos.
3. Show the user exactly what will go out: the text, any media, the account names and, for a scheduled post, the date and time in their time zone. Wait for a clear yes.
4. Publish:
   - a time was given: `schedule_social_post` with `scheduled_time` WITHOUT an offset and `timezone` set to the user's IANA time zone (for example America/New_York);
   - "now": `create_social_post`. It cannot be undone.
   - TikTok needs `platform_options.tiktok.visibility` (public, followers, friends or private; a private TikTok account offers followers instead of public): ask the user, never choose for them.
5. Report the result per account. For a failed account, say what went wrong in plain words; `retry_social_post` can publish a failed post again once the user agrees.

To plan a week of posts, draft them all first, show the full plan with dates and times, and schedule only after the user confirms the plan. `list_social_posts` shows what is already scheduled, published or failed.
