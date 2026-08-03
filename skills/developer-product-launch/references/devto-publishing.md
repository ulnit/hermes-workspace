# Dev.to API Publishing

Publish articles to Dev.to via REST API for content marketing.

## API Key

Dev.to API key is per-user. Generate at: https://dev.to/settings/extensions
Format: alphanumeric string, used in `api-key` header.

## Publishing an Article

```bash
curl -X POST https://dev.to/api/articles \
  -H 'api-key: YOUR_API_KEY' \
  -H 'Content-Type: application/json' \
  -d '{
    "article": {
      "title": "Your Title",
      "body_markdown": "# Markdown body here...",
      "published": true,
      "tags": ["python", "automation", "tutorial"]
    }
  }'
```

## Rate Limiting

Dev.to rate-limits to 3 articles per 30 seconds. HTTP 429 with `"Rate limit reached, try again in 30 seconds"`. Wait 32+ seconds between batches. Exceeding the limit returns `"Rate limit reached, try again in 30 seconds"`.

## Article Best Practices

- **Store CTA**: Every article should include a link to the product store
- **Tags**: 4 max, use popular tags for visibility (`python`, `tutorial`, `webdev`, `automation`)
- **Length**: 800-1500 words for SEO
- **Code blocks**: Include practical code examples
- **Hook**: First paragraph should explain why the reader should care

## Store Link Placement

Include at least 2-3 references to the store:
1. Mid-article: "I built a [Tool Name](https://ulnit.github.io/agent-store) that..."
2. End of article: "👉 **[Get the complete toolkit →](STORE_URL)**"
3. Footer: pip install command or GitHub link

## Batch Publishing Pattern

When publishing multiple articles:
1. Write all article JSON payloads to files (`/tmp/devto_article_N.json`)
2. POST serially with 32-second sleep between calls
3. Verify each response has a `url` field

## Article Topics That Work

For developer tools:
- "How to Build X" tutorials (link to your tool)
- "X Tools That Save Me Y Hours" listicles
- "How I Built Z" behind-the-scenes
- "Why You Should Use X" opinion pieces
- Beginner guides to a domain (link to your tool in the solution)