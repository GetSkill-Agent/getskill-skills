---
name: Typefully Publish
description: Create drafts and schedule posts to X, LinkedIn, Threads via Typefully API
version: 1.0.0
author: anthropic-howard
tags:
  - social-media
  - publishing
  - typefully
  - automation
  - content
---

# Typefully Publish

> Create drafts, schedule posts, and publish to X, LinkedIn, Threads, and Bluesky via the Typefully API.

## Trigger

When to use this skill:
- User says "post to X", "schedule a tweet", "publish to LinkedIn"
- User wants to create social media content from within their dev environment
- User says "create a Typefully draft" or "schedule a post"

## Prerequisites

- Typefully account (https://typefully.com)
- Environment variables set:
  - `TYPEFULLY_API_KEY`: API key from Typefully Settings > API
  - `TYPEFULLY_SOCIAL_SET_ID`: Social set ID (enable Development Mode via Command Bar)

## Instructions

### 1. Confirm Content and Platform

Ask the user:
- What content to post
- Target platform(s): X, LinkedIn, Threads, Bluesky
- Timing: immediate draft or scheduled (ISO 8601 with timezone)

### 2. Format Content

Respect platform limits:

| Platform | Limit | Style |
|----------|-------|-------|
| X | 280 chars | Concise, emoji-friendly, threads for longer content |
| LinkedIn | ~3000 chars | Professional tone, hashtags welcome |
| Threads | 500 chars | Casual, conversational |
| Bluesky | 300 chars | Similar to X |

### 3. Create Draft via API

Single post:
```bash
curl -X POST "https://api.typefully.com/v2/social-sets/${TYPEFULLY_SOCIAL_SET_ID}/drafts" \
  -H "Authorization: Bearer ${TYPEFULLY_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "platforms": {
      "x": { "enabled": true, "posts": [{"text": "Your post here"}] }
    }
  }'
```

Scheduled post (add `scheduled_at`):
```bash
curl -X POST "https://api.typefully.com/v2/social-sets/${TYPEFULLY_SOCIAL_SET_ID}/drafts" \
  -H "Authorization: Bearer ${TYPEFULLY_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "platforms": {
      "x": { "enabled": true, "posts": [{"text": "Scheduled post"}] }
    },
    "scheduled_at": "2026-01-15T10:00:00+00:00"
  }'
```

Thread (multiple posts array):
```bash
"posts": [
  {"text": "Thread part 1/3..."},
  {"text": "Part 2/3..."},
  {"text": "Part 3/3 with CTA!"}
]
```

Multi-platform (enable multiple):
```bash
"platforms": {
  "x": { "enabled": true, "posts": [{"text": "Short version"}] },
  "linkedin": { "enabled": true, "posts": [{"text": "Professional version..."}] }
}
```

### 4. Media Upload (Optional)

```bash
# Step 1: Upload media
curl -X POST https://api.typefully.com/v2/media \
  -H "Authorization: Bearer ${TYPEFULLY_API_KEY}" \
  -F "file=@/path/to/image.jpg"
# Returns: {"id": "media_123"}

# Step 2: Attach to post
"posts": [{"text": "Post with image!", "media_ids": ["media_123"]}]
```

### 5. Report Result

On success, provide:
- Draft ID from response
- Edit link: `https://typefully.com/drafts/{draft_id}`
- Scheduled time (if applicable)
- Ask if user wants to publish immediately or edit in Typefully

### 6. Additional Operations

List drafts:
```bash
curl -X GET "https://api.typefully.com/v2/social-sets/${TYPEFULLY_SOCIAL_SET_ID}/drafts" \
  -H "Authorization: Bearer ${TYPEFULLY_API_KEY}"
```

Publish immediately:
```bash
curl -X POST "https://api.typefully.com/v2/social-sets/${TYPEFULLY_SOCIAL_SET_ID}/drafts/{draft_id}/publish" \
  -H "Authorization: Bearer ${TYPEFULLY_API_KEY}"
```

## Success Criteria

- [ ] Content formatted for target platform limits
- [ ] API call succeeds with valid response
- [ ] Draft ID and edit link provided to user
- [ ] Scheduling confirmed if requested

## Common Pitfalls

- Never hardcode API keys - always use environment variables
- Check `TYPEFULLY_API_KEY` and `TYPEFULLY_SOCIAL_SET_ID` are set before calling
- X has 280 char limit - content will be truncated if exceeded
- Use ISO 8601 with explicit timezone for scheduling
- API errors: 401 = bad key, 404 = bad social set ID, 429 = rate limited
