---
name: threads-api-readiness
description: "Prepare or troubleshoot authorized Threads API analytics access and separate permissions from empty or unavailable data."
---

# Read-only API readiness

Confirm the Meta app’s Threads use case, the authorized profile and current Meta documentation for authentication and insights permissions, including threads_manage_insights. Don’t request publishing or moderation permissions for analytics. Differentiate expired authorization, missing access, empty data and unsupported metric combinations. Use sanitized sample responses; don’t ask for tokens in chat, scrape private insights or claim that installing this pack connects the account.

Return an authorization and data-read checklist, portal verification still needed, and a redacted evidence summary.

Use only authorized aggregates, exports, or a separately approved read-only connection. If no data is available, request the smallest missing aggregate or provide a clearly marked template. [Meta reference](https://www.postman.com/meta/threads/documentation/dht3nzz/threads-api).
