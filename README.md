# Dev.to Trending AI & Automation Articles API — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://dev.to/api/articles?tag=ai&top=7&per_page=25` in seconds — with **zero headless browser overhead** (`http-json` engine) and **Pay-Per-Event** pricing (`$0.004` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/devto-ai-top-articles
- **Apify Actor ID:** `furkan_orbeyi/devto-ai-top-articles`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-devto-ai-top-articles": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/devto-ai-top-articles"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "type_of": "article",
  "id": 5211477,
  "title": "Be Honest: How Much of Your Code Did AI Write in 2026? (I Asked a Room Full of Developers First)",
  "description": "Last week I went to a tech meetup in London. You know the type. Free pizza, lanyards, a talk you half...",
  "readable_publish_date": "Dec 8",
  "slug": "be-honest-how-much-of-your-code-did-ai-write-in-2026-i-asked-a-room-full-of-developers-first-58n1",
  "path": "/maame-codes/be-honest-how-much-of-your-code-did-ai-write-in-2026-i-asked-a-room-full-of-developers-first-58n1",
  "url": "https://dev.to/maame-codes/be-honest-how-much-of-your-code-did-ai-write-in-2026-i-asked-a-room-full-of-developers-first-58n1",
  "comments_count": 255,
  "public_reactions_count": 179,
  "collection_id": null,
  "published_timestamp": "2026-12-08T06:24:53Z",
  "language": "en",
  "subforem_id": 1,
  "ai_disclosure_level": "not_disclosed",
  "ai_disclosure_label": "Not Disclosed",
  "positive_reactions_count": 179,
  "cover_image": "https://media2.dev.to/dynamic/image/width=1000,height=420,fit=cover,gravity=auto,format=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fsbandpc7nmlah5k2g8oc.jpg",
  "social_image": "https://media2.dev.to/dynamic/image/width=1200,height=627,fit=cover,gravity=auto,format=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fsbandpc7nmlah5k2g8oc.jpg",
  "canonical_url": "https://dev.to/maame-codes/be-honest-how-much-of-your-code-did-ai-write-in-2026-i-asked-a-room-full-of-developers-first-58n1",
  "created_at": "2026-12-08T06:24:53Z",
  "edited_at": null,
  "crossposted_at": null,
  "published_at": "2026-12-08T06:24:53Z",
  "last_comment_at": "2026-12-12T20:06:38Z",
  "reading_time_minutes": 3,
  "tag_list": [
    "discuss",
    "ai",
    "career",
    "watercooler"
  ],
  "tags": "discuss, ai, career, watercooler",
  "user": {
    "name": "Maame Afua A. P. Fordjour ",
    "username": "maame-codes",
    "twitter_username": "maame_codes",
    "github_username": "Maame-codes",
    "user_id": 870724,
    "website_url": "https://buymeacoffee.com/maame_codes",
    "profile_image": "https://media2.dev.to/dynamic/image/width=640,height=640,fit=cover,gravity=auto,format=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Fuser%2Fprofile_image%2F870724%2Fe7722a3a-8b1f-47b6-a26d-777bfaf22abc.jpg",
    "profile_image_90": "https://media2.dev.to/dynamic/image/width=90,height=90,fit=cover,gravity=auto,format=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Fuser%2Fprofile_image%2F870724%2Fe7722a3a-8b1f-47b6-a26d-777bfaf22abc.jpg"
  },
  "flare_tag": {
    "name": "discuss",
    "bg_color_hex": "#71EA8B",
    "text_color_hex": "#FFFFFF"
  },
  "_sourceUrl": "https://dev.to/api/articles?tag=ai&top=7&per_page=25",
  "_extractedAt": "2026-12-12T21:21:45.361Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~devto-ai-top-articles/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
