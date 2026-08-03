---
name: dev-to-publishing
description: Publish articles to dev.to (Forem) via the API — registration, authentication, API key generation, and article CRUD.
triggers:
  - dev.to publish article
  - dev.to write blog
  - Forem API
  - automate content publishing
---

# Dev.to (Forem) Publishing

Complete workflow for programmatic dev.to account setup and article publishing.

## Account Setup

dev.to supports two registration paths:

### Path A: GitHub OAuth (recommended — bypasses email verification)

1. Navigate to https://dev.to/enter
2. Click "Continue with GitHub"
3. Login with GitHub credentials (username + password)
4. Handle 2FA if enabled (GitHub supports TOTP codes)
5. After OAuth completes, you're on the dev.to homepage — logged in and ready.

### Path B: Email Registration (can be done via curl)

```bash
# Step 1: Get CSRF token
RESP=$(curl -s -c /tmp/devto.txt "https://dev.to/enter?state=new-user")
CSRF=$(echo "$RESP" | grep -oP 'name="authenticity_token"[^>]*value="\K[^"]*' | head -1)

# Step 2: Register (Rails form-encoded, NOT JSON)
curl -s -X POST "https://dev.to/users" \
  -b /tmp/devto.txt -c /tmp/devto.txt \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "authenticity_token=$(python3 -c "import urllib.parse; print(urllib.parse.quote('${CSRF}'))")&user%5Bemail%5D=EMAIL&user%5Bpassword%5D=PASSWORD&user%5Bpassword_confirmation%5D=PASSWORD&user%5Busername%5D=USERNAME&user%5Bname%5D=NAME&commit=Sign+up"
```

**Pitfall**: Email registration requires email confirmation before login. Use GitHub OAuth to skip this.

## API Key Generation

After login (either path), navigate to https://dev.to/settings/extensions and generate a key.

Or extract via browser console:
```javascript
// Find the API key in the DOM
document.getElementById('api').outerHTML.match(/ff-monospace">([A-Za-z0-9]{20,30})</)[1]
```

## Publishing Articles

**Endpoint**: `POST https://dev.to/api/articles`

**Required headers**:
- `api-key: <YOUR_KEY>` (NOT `Authorization: Bearer`)
- `Content-Type: application/json`
- `User-Agent: Mozilla/5.0 ...` (REQUIRED — dev.to returns 403 "Forbidden Bots" without a browser UA)

**Body**:
```json
{
  "article": {
    "title": "Article Title",
    "body_markdown": "Markdown content...",
    "published": true,
    "tags": ["python", "ai", "automation"],
    "canonical_url": "https://example.com/original"
  }
}
```

**Python example**:
```python
import urllib.request, json

KEY = "your_api_key"
UA = "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36"

article = {"article": {"title": "...", "body_markdown": "...", "published": True, "tags": ["python"]}}
req = urllib.request.Request(
    "https://dev.to/api/articles",
    data=json.dumps(article).encode(),
    headers={"api-key": KEY, "Content-Type": "application/json", "User-Agent": UA},
    method="POST"
)
resp = urllib.request.urlopen(req, timeout=15)
result = json.loads(resp.read())
print(result["url"])  # https://dev.to/username/slug-id
```

## API Reference

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/users/me` | GET | Verify auth, get user ID |
| `/api/articles` | POST | Publish article |
| `/api/articles/{id}` | PUT | Update article |
| `/api/articles/me` | GET | List my articles |
| `/api/articles/me/published` | GET | Published articles |
| `/api/articles/me/unpublished` | GET | Drafts |

## Pitfalls

- **403 Forbidden Bots**: Always set a browser-like `User-Agent` header. The default Python urllib UA is blocked.
- **Tags limit**: Maximum 4 tags per article. Exceeding 4 returns `Tag list exceed the maximum of 4 tags`. Use exactly 3-4 tags spread across different categories for widest reach.
- **Rate limit**: Dev.to allows 3 article publishes per 30 seconds. After 3 posts you get `Rate limit reached, try again in 30 seconds` (HTTP 429). Space batches of 3 with `sleep 32` between them. For single publishes, no delay needed.
- **CSRF for web actions**: Rails CSRF protection requires authenticity_token from the login page for any form POST (registration, login, key revocation).
- **Email verification**: Email-registered accounts can't login until email is confirmed. QQ邮箱 (qq.com) sometimes blocks dev.to confirmation emails.
- **2FA timing**: GitHub OAuth requires 2FA code to be entered within ~30 seconds. Ask user for fresh code immediately before entering.

## Automation Pattern

For daily automated publishing:
1. Rotate topics to avoid repetition
2. Write 800-1500 words with code examples
3. Include at least one natural link to your product/store (not forced — embed in relevant context)
4. Use 3-4 relevant tags for discoverability — spread across categories (e.g. one language tag + one tool tag + one audience tag)
5. Set `canonical_url` if cross-posting from your own blog
6. Reference your own tools/products naturally where they solve the reader's problem — the best CTAs feel helpful, not salesy

**Batch publishing**: When publishing 3+ articles in one session, publish in groups of 3 with `sleep 32` between groups. The rate-limit window resets after 30 seconds.