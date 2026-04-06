# V1 Endpoints

## Status/Utility

- `GET /users`
  - Returns a static JSON health-style response used by placeholder routes.

## Conventions

- Slug params (`{slug}`, `author_slug`, `section_slug`, `subsection_slug`) must be canonical lowercase slug format.
- Invalid `section_slug` or `subsection_slug` returns `400 Bad Request`.
- Section aliases are not supported by the API.
- Use canonical slugs only (for example, `comics-puzzles`).
- List endpoints in articles support:
  - `limit`, `offset`, `page`
  - `excerpt_words` (applies excerpt truncation in list responses)
- Date filters use lower-bound comparisons and accept `RFC3339`, `YYYY-MM-DD HH:MM:SS`, or `YYYY-MM-DD`.

## Authors

- `GET /v1/authors`
  - Query params:
    - `limit`, `offset`
    - `sort_by` (currently supported: `display_name`)
    - `sort_direction` (`asc`, `desc`)
    - `article_id`
  - Response: `AuthorOverview[]` (array, not paginated envelope)

- `POST /v1/authors`
  - Body: `AuthorInput`
  - Notes:
    - `slug` is required by the handler and must be canonical.
  - Response: `201 Created` (no body)

- `GET /v1/authors/{slug}` -> `Author`
- `PUT /v1/authors/{slug}` -> `204 No Content`
- `PATCH /v1/authors/{slug}` -> `204 No Content`
- `DELETE /v1/authors/{slug}` -> `204 No Content`

- `GET /v1/authors/{slug}/articles`
  - Query params:
    - `section_slug`, `subsection_slug`
    - `status` (`draft`, `published`)
    - `title`, `slug`
    - `published_date`, `creation_date`
    - `sort_by` (`title`, `slug`, `creation_date`, `published_date`, `status`, `comment_status`)
    - `sort_direction` (`asc`, `desc`)
    - `limit`, `offset`, `page`, `excerpt_words`
  - Response: object with `author`, `articles`, and `pagination`.

## Articles

- `GET /v1/articles`
  - Query params:
    - `author_slug`
    - `section_slug`, `subsection_slug`
    - `status` (`draft`, `published`)
    - `title`, `slug`
    - `published_date`, `creation_date`
    - `sort_by` (`title`, `slug`, `creation_date`, `published_date`, `status`, `comment_status`)
    - `sort_direction` (`asc`, `desc`)
    - `limit`, `offset`, `page`, `excerpt_words`
  - Response: object with `articles` and `pagination`.

- `GET /v1/search`
  - Query params:
    - `q` (required; empty returns `[]`)
    - `limit` (default `20`)
    - `offset` (default `0`)
  - Response: legacy card list shape used by frontend compatibility path.

- `GET /v1/articles/{slug}`
  - Response: legacy frontend-compatible article shape.
  - Includes `related` (up to 3 nearest-neighbor items when vector search infra is available; otherwise `[]`).
  - `published_date` is omitted when article is draft/unpublished.

- `POST /v1/articles`
  - Body: `ArticleInput` (`authors` is `int[]` author IDs).
  - `slug` is optional; if provided it must be canonical.
  - Response: `201 Created` (no body)

- `PUT /v1/articles/{slug}`
  - Body: `Article`
  - Response: `204 No Content`

- `PATCH /v1/articles/{slug}`
  - Supported fields:
    - `title`, `slug`, `excerpt`, `content`, `categories`, `published_date`, `is_featured`, `status`, `comment_status`, `photo_url`
    - `authors` (`int[]` author IDs)
  - `status=published` sets publish timestamp to server `now`; `status=draft` clears `pub_date`.
  - Response: `204 No Content`

- `DELETE /v1/articles/{slug}` -> `204 No Content`

## Sections / Subsections

- `GET /v1/sections/{section_slug}/articles`
  - Query params:
    - `author_slug`, `subsection_slug`
    - `status`, `title`, `slug`
    - `published_date`, `creation_date`
    - `sort_by`, `sort_direction`
    - `limit`, `offset`, `page`, `excerpt_words`
  - Response: object with `section`, `subsections`, `articles`, `pagination`.
  - `subsections` entries include `slug`, `name`, and `canonical_title` sourced from `site_taxonomy`.

- `GET /v1/subsections/{subsection_slug}/articles`
  - Query params:
    - `author_slug`, optional `section_slug`
    - `status`, `title`, `slug`
    - `published_date`, `creation_date`
    - `sort_by`, `sort_direction`
    - `limit`, `offset`, `page`, `excerpt_words`
  - Notes:
    - If `section_slug` is omitted, section is inferred from subsection.
    - If provided and mismatched, returns `400`.
  - Response: object with `section`, `subsection`, `articles`, `pagination`.

## Media (Current State)

Routes exist but are currently placeholders wired to `GET /users` style response body:

- `GET /v1/media`
- `POST /v1/media`
- `GET /v1/media/{id}`
- `PUT /v1/media/{id}`
- `PATCH /v1/media/{id}`
- `DELETE /v1/media/{id}`
- `GET /v1/media/gallery`

## Homepage

- `GET /v1/homepage`
  - Query params:
    - `offset`, `excerpt_words`
    - `page`, `limit` (accepted for offset calculation compatibility; section item counts remain fixed)
  - Response: object keyed by homepage section:
    - `news`
    - `opinion`
    - `sports`
    - `entertainment`
    - `candp` (maps from section slug `comics-puzzles`)
    - `columns`
    - `developingstories` (currently hardcoded)
  - Per-section item limits are fixed in the handler:
    - `news=13`, `opinion=5`, `sports=6`, `entertainment=8`, `candp=6`, `columns=5`
