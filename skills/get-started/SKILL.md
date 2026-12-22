---
name: get-started
description: Start working with the user's SmartlyQ account. Use when the user first connects SmartlyQ, asks what SmartlyQ can do, or asks which social accounts are connected.
---

Use this when the user starts with SmartlyQ or asks what it can do.

1. Call `list_social_accounts` and tell the user, in a short list, which accounts are connected (platform and name). If none are connected, tell them to connect their social accounts in SmartlyQ first; this connector cannot connect accounts.
2. If the user has saved account groups (`list_account_groups`), mention them: a group posts to all of its accounts at once.
3. Offer the main things they can do here:
   - write a post and publish it now or schedule it,
   - check scheduled, published and failed posts,
   - see how posts performed,
   - read and reply to comments on their posts,
   - write captions for a social network and rewrite their own text.
4. If an account looks broken, `get_account_health` says whether it still works and `get_account_reconnect_url` gives the SmartlyQ page where the user reconnects it.
5. Keep it short. Do not list internal ids unless the user asks for them.

Rules:
- Only work with accounts the user has connected in SmartlyQ. Never post anywhere else.
- Before anything that publishes or replies, show the exact text, any media, the account names and the time in the chat, and wait for the user's yes. Choosing an account is not a yes.
- Some calls are charged to the user's SmartlyQ account. If the balance is too low or the plan does not include something, say so in plain words. Never offer to buy anything or change plans here.
