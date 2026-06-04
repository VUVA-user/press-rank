# WordPress Publishing Reference

Field map and steps used by `/press:publish`. PressRank publishes through the
standard [WordPress REST API](https://developer.wordpress.org/rest-api/).

## Authentication
Use an **Application Password** (Users → Profile → Application Passwords), never
the account login password. Send it via HTTP Basic auth:

```
Authorization: Basic base64(WP_USERNAME:WP_APP_PASSWORD)
```

Credentials come from a local, git-ignored `.env`:
```
WP_BASE_URL=https://your-site.com
WP_USERNAME=your-wp-user
WP_APP_PASSWORD=xxxx xxxx xxxx xxxx
```

## Front matter → REST payload

| Front matter | REST field | Notes |
|--------------|-----------|-------|
| `title` | `title` | Post title / H1 |
| body Markdown | `content` | Render to HTML before sending |
| `slug` | `slug` | URL slug |
| `status` | `status` | `draft` (default) or `publish` |
| `categories` | `categories` | Array of term IDs — resolve names first |
| `tags` | `tags` | Array of term IDs — resolve names first |
| `meta_description` | meta | Yoast: `_yoast_wpseo_metadesc`; Rank Math: `rank_math_description` |
| `meta_title` | meta | Yoast: `_yoast_wpseo_title`; Rank Math: `rank_math_title` |

## Endpoints
- Create post: `POST /wp-json/wp/v2/posts`
- List categories: `GET /wp-json/wp/v2/categories?search=<name>`
- Create category: `POST /wp-json/wp/v2/categories`
- Same pattern for `/tags`

## Yoast / Rank Math meta
Writing protected SEO-plugin meta over REST may require the plugin's REST
support or a small mu-plugin exposing those keys via `register_post_meta`. If a
meta write is rejected, publish the post first, then set meta in a second
request, and report which fields could not be set.

## Publishing checklist
1. Draft passed `/press:audit` (SEO ≥ 80, GEO ≥ 70).
2. Categories/tags resolved to IDs (create missing with confirmation).
3. Schema JSON-LD injected into the body or header.
4. `status: draft` unless the user explicitly confirms going live.
5. Report post ID, edit URL, and preview URL. Never echo credentials.
