---
description: Publish a draft to WordPress via the REST API with full metadata
argument-hint: <file>
---

# /press:publish

Push a finished draft to WordPress with title, content, taxonomy, and SEO meta.

## Prerequisites
A local `.env` (copy `templates/.env.example`) with:
```
WP_BASE_URL=https://your-site.com
WP_USERNAME=your-wp-user
WP_APP_PASSWORD=xxxx xxxx xxxx xxxx   # WordPress Application Password, NOT your login password
```
> The app password is read locally and never printed or committed.

## Input
- `$ARGUMENTS` — path to the draft to publish.

## Steps
1. **Pre-flight.** Confirm the draft passed `/press:audit` (SEO ≥ 80, GEO ≥ 70).
   If not, warn and ask before continuing.
2. **Map fields** from front matter to the REST payload:
   - `title` → `title`
   - body Markdown → rendered `content` (HTML)
   - `slug` → `slug`
   - `meta_description` → Yoast (`_yoast_wpseo_metadesc`) or Rank Math meta
   - `categories` / `tags` → resolve to term IDs (create if missing, with confirm)
   - `schema` → inject JSON-LD into the post body or header
3. **Default to `status: draft`** in WordPress unless the user explicitly asks to
   publish live. Always confirm before setting `status: publish`.
4. **POST** to `"$WP_BASE_URL/wp-json/wp/v2/posts"` using HTTP Basic auth with
   the application password.

## Output
Report the created post ID, edit URL, and live/preview URL. On failure, surface
the REST error (status + message) without echoing credentials.

## Safety
- Never overwrite an existing post without confirming the target ID.
- Publishing live is an outward-facing action — confirm first every time.
