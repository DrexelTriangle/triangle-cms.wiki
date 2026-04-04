# V1 Endpoints

## Conventions

- Pagination applies to all list endpoints unless noted:
  - Query: `limit`, `offset`
  - Response: `items`, `limit`, `offset`, `total`, `has_more`
- Taxonomy slugs must match [Site Taxonomy](Site-Taxonomy).
- Invalid `section_slug` or `subsection_slug` returns `400 Bad Request`.
- Author API paths are slug-first (`/v1/authors/{slug}`); numeric author IDs are internal.

## Homepage

- `GET /v1/homepage` returns homepage buckets.
  - Sorting rule for all buckets:
    - primary: `published_date DESC`
    - secondary: `is_featured DESC`
  - Bucket sizing:
    - `new`: 13 stories
    - `developing_stories`: 5 stories
    - `columns`: 5 stories (parent section = `columns`)
    - `major_sections`: each section gets 5 stories

## Authors

- `GET /v1/authors` returns paginated authors
  - Query params
    - `limit: int`
    - `offset: int`
    - `sort_by: string` — one of `display_name`, `created_at`, `updated_at`
    - `sort_direction: string` — `asc`, `desc`
    - `article_id: int` — optional author filter by article

- `POST /v1/authors` create author
  - Body (`AuthorInput`)
    - `display_name: string`
    - `slug?: string`
    - `first_name?: string`
    - `last_name?: string`
    - `email?: string`

- `GET /v1/authors/{slug}` get author by slug
- `PUT /v1/authors/{slug}` replace author
- `PATCH /v1/authors/{slug}` partial update author
- `DELETE /v1/authors/{slug}` delete author

- `GET /v1/authors/{slug}/articles` articles by author (`ArticleOverview[]`)
  - Query params
    - `limit: int`
    - `offset: int`
    - `categories: string[]`
    - `sort_by: string` — one of `title`, `slug`, `creation_date`, `published_date`, `status`, `comment_status`
    - `sort_direction: string` — `asc`, `desc`
    - `status: string` — `draft`, `published`
    - `published_date?: string` — RFC3339 lower bound filter
    - `creation_date?: string` — RFC3339 lower bound filter

## Articles

- `GET /v1/articles` returns articles (`ArticleOverview[]`)
  - Query params
    - `limit: int`
    - `offset: int`
    - `categories: string[]`
    - `sort_by: string` — one of `title`, `slug`, `creation_date`, `published_date`, `status`, `comment_status`
    - `sort_direction: string` — `asc`, `desc`
    - `author_slug: string`
    - `status: string` — `draft`, `published`
    - `published_date?: string` — RFC3339 lower bound filter
    - `creation_date?: string` — RFC3339 lower bound filter

- `GET /v1/search` returns article search results (legacy frontend-compatible list)
  - Query params
    - `q: string` — search term matched against article `title`, `text` (body), and `tags` using SQL `LIKE`
    - `limit?: int` — defaults to `20`
    - `offset?: int` — defaults to `0`
  - Notes
    - returns only published articles (`pub_date IS NOT NULL`)
    - response items follow the legacy card shape (`featured_image`, `authors[].name`)

- `GET /v1/articles/{slug}` get article object by slug
  - Returns a legacy frontend-compatible shape (not the same as `ArticleOverview`):
    - `featured_image` instead of `photo_url`
    - `authors` as `{ id, name, slug }[]`
    - `categories` as `{ name, slug }[]` (from WETL article `categories`)
    - `seo.tags` as `{ name, slug }[]` (from WETL article `tags`)
    - includes `related` (currently an empty array)
    - `published_date` is omitted when the article is a draft
- `POST /v1/articles` create article
  - Body (`ArticleInput`)
    - `title: string`
    - `content: string`
    - `categories: string[]`
    - `photo_url: string`
    - `is_featured: bool`
    - `status: string` — `draft`, `published`
    - `comment_status?: string` — comment system state (for example `open`, `closed`)
- `PUT /v1/articles/{slug}` replace article by slug
  - Body (`Article`)
    - includes both `status` and `comment_status` as separate fields
- `PATCH /v1/articles/{slug}` update article by slug
  - Body (`ArticlePatch`)
    - `status?: string` — `draft` or `published` (publishing state)
    - `comment_status?: string` — comment system state (for example `open`, `closed`)
- `DELETE /v1/articles/{slug}` delete article by slug

## Sections / Subsections

- Allowed `section_slug` values:
  - `news`, `sports`, `opinion`, `columns`, `entertainment`, `comics-puzzles`
- Allowed `subsection_slug` values:
  - `academic-transformation`, `politics`, `transit`, `crime-policy-violations`
  - `mens-basketball`, `womens-basketball`, `big-5`, `philly-sports`, `field-hockey`, `mens-soccer`, `womens-soccer`
  - `science-tech`, `from-the-editor`
  - `the-love-triangle`, `tri-this-sweet-treat`
  - `movies`, `music`, `happening-in-philly`, `cooking`, `books`, `gaming`, `listicles`
  - `political-cartoons`, `crossword`, `sudoku`

- `GET /v1/sections/{section_slug}/articles` section feed (`ArticleOverview[]`)
  - Includes articles from all subsections under the section.
  - Query params
    - `limit: int`
    - `offset: int`
    - `author_slug?: string`
    - `status?: string` — `draft`, `published`
    - `published_date?: string` — RFC3339 lower bound filter
    - `creation_date?: string` — RFC3339 lower bound filter
    - `sort_by?: string` — one of `title`, `slug`, `creation_date`, `published_date`, `status`, `comment_status`
    - `sort_direction?: string` — `asc`, `desc`

- `GET /v1/subsections/{subsection_slug}/articles` subsection feed (`ArticleOverview[]`)
  - Query params
    - `limit: int`
    - `offset: int`
    - `author_slug?: string`
    - `status?: string` — `draft`, `published`
    - `published_date?: string` — RFC3339 lower bound filter
    - `creation_date?: string` — RFC3339 lower bound filter
    - `sort_by?: string` — one of `title`, `slug`, `creation_date`, `published_date`, `status`, `comment_status`
    - `sort_direction?: string` — `asc`, `desc`

## Media

- `GET /v1/media` returns a paginated list of media assets
  - Query params
    - `limit: int`
    - `offset: int`
    - `query: string` (search by filename)
    - `mime_type: string` (example: `image/jpeg`)
    - `sort_by: string` — one of `file_name`, `created_at`, `updated_at`, `size_bytes`
    - `sort_direction: string` — `asc`, `desc`
  - Response item shape: `MediaOverview`

- `POST /v1/media` create media metadata record
  - Body (`MediaInput`)
    - `file_name: string`
    - `url: string`
    - `mime_type: string`
    - `alt_text?: string`
    - `caption?: string`
  - Response shape: `Media`

- `GET /v1/media/{id}` get media asset
  - Response shape: `Media`

- `PUT /v1/media/{id}` replace media metadata
  - Body: same as `MediaInput`
  - Response shape: `Media`

- `PATCH /v1/media/{id}` partial update media metadata
  - Body (`MediaPatch`)
    - `file_name?: string`
    - `alt_text?: string`
    - `caption?: string`
  - Response shape: `Media`

- `DELETE /v1/media/{id}` delete media asset
  - Response: `204 No Content`

- `GET /v1/media/gallery` frontend gallery endpoint
  - Query params
    - `limit: int`
    - `offset: int`
    - `query?: string`
    - `mime_type?: string`
    - `sort_by?: string` — one of `file_name`, `created_at`, `updated_at`, `size_bytes`
    - `sort_direction?: string` — `asc`, `desc`
  - Returns lightweight gallery cards (shape aligned to `MediaOverview`) optimized for UI grids.
