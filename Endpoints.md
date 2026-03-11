# V1 Endpoints

## Authors

- `GET /v1/authors` returns a paginated list of authors
  - Query params
    - `limit: int`
    - `offset: int`
    - `sort_by: string` — one of `display_name`, `created_at`, `updated_at`
    - `sort_direction: string` — `asc`, `desc`
    - `article_id: int` — filter authors linked to an article
  - Response item shape (`Author`)
    - `id: int`
    - `display_name: string`
    - `first_name?: string`
    - `last_name?: string`
    - `email?: string`
    - `created_at?: datetime`
    - `updated_at?: datetime`

- `POST /v1/authors` create author
  - Body (`AuthorInput`)
    - `display_name: string` (required)
    - `first_name?: string`
    - `last_name?: string`
    - `email?: string`

- `GET /v1/authors/{id}` get author by id
- `PUT /v1/authors/{id}` replace author
  - Body: same as `AuthorInput`
- `PATCH /v1/authors/{id}` partial update author
  - Body (`AuthorPatch`)
    - `display_name?: string`
    - `first_name?: string`
    - `last_name?: string`
    - `email?: string`
- `DELETE /v1/authors/{id}` delete author

- `GET /v1/authors/{id}/articles` returns paginated articles by author
  - Query params
    - `limit: int`
    - `offset: int`
    - `categories: string[]` (filter by categories)
    - `sort_by: string` — one of `title`, `slug`, `created_at`, `published_at`, `status`
    - `sort_direction: string` — `asc`, `desc`
    - `status: string` — `draft`, `published`
  - Response item shape: `ArticleOverview`

---

## Articles

- `GET /v1/articles` returns a paginated list of articles
  - Query params
    - `limit: int`
    - `offset: int`
    - `categories: string[]`
    - `sort_by: string` — one of `title`, `slug`, `created_at`, `published_at`, `status`
    - `sort_direction: string` — `asc`, `desc`
    - `author_id: int`
    - `status: string` — `draft`, `published`
  - Response item shape (`ArticleOverview`)
    - `id: int`
    - `title: string`
    - `authors: AuthorOverview[]`
    - `published_at?: datetime`
    - `categories: string[]`
    - `excerpt: string`
    - `slug: string`
    - `status: "draft" | "published"`
    - `photo_url: string`
    - `is_featured: bool`

- `GET /v1/articles/{id}` get full article
  - Response shape (`Article`)
    - `id: int`
    - `title: string`
    - `authors: AuthorOverview[]` (public-safe)
    - `content: string`
    - `categories: string[]`
    - `excerpt: string`
    - `slug: string`
    - `photo_url: string`
    - `is_featured: bool`
    - `status: "draft" | "published"`
    - `created_at?: datetime`
    - `published_at?: datetime`

- `POST /v1/articles` create article
  - Body (`ArticleInput`)
    - `title: string`
    - `authors: int[]` (author IDs)
    - `content: string`
    - `categories: string[]`
    - `photo_url: string`
    - `is_featured: bool`
    - `status: "draft" | "published"`

- `PUT /v1/articles/{id}` replace article
  - Body: same as `ArticleInput`

- `PATCH /v1/articles/{id}` partial update article
  - Body (`ArticlePatch`)
    - `title?: string`
    - `authors?: int[]` (author IDs)
    - `content?: string`
    - `categories?: string[]`
    - `excerpt?: string`
    - `photo_url?: string`
    - `is_featured?: bool`
    - `status?: "draft" | "published"`

- `DELETE /v1/articles/{id}` delete article

---

## Media

Ignore for now.

## Homepage

Unchanged / TBD.
