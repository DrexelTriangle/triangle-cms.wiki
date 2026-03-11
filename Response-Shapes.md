# V1 Response Shapes

## Shared Types

### `AuthorOverview`

```json
{
  "id": 123,
  "display_name": "Jane Doe",
  "first_name": "Jane",
  "last_name": "Doe"
}
```

### `Author`

```json
{
  "id": 123,
  "display_name": "Jane Doe",
  "first_name": "Jane",
  "last_name": "Doe",
  "email": "jane@example.com",
  "created_at": "2026-03-11T18:25:43Z",
  "updated_at": "2026-03-11T18:25:43Z"
}
```

### `ArticleOverview`

```json
{
  "id": 456,
  "title": "New CMS Launch",
  "authors": [
    {
      "id": 123,
      "display_name": "Jane Doe",
      "first_name": "Jane",
      "last_name": "Doe"
    }
  ],
  "published_at": "2026-03-11T18:25:43Z",
  "categories": ["news", "politics"],
  "excerpt": "Short summary text",
  "slug": "new-cms-launch",
  "status": "published",
  "photo_url": "https://www.thetriangle.org/proxy/wp-content/uploads/2026/02/example.jpg",
  "is_featured": true
}
```

### `Article`

```json
{
  "id": 456,
  "title": "New CMS Launch",
  "authors": [
    {
      "id": 123,
      "display_name": "Jane Doe",
      "first_name": "Jane",
      "last_name": "Doe"
    }
  ],
  "content": "Full article body...",
  "categories": ["news", "politics"],
  "excerpt": "Short summary text",
  "slug": "new-cms-launch",
  "photo_url": "https://www.thetriangle.org/proxy/wp-content/uploads/2026/02/example.jpg",
  "is_featured": true,
  "status": "published",
  "created_at": "2026-03-11T18:25:43Z",
  "published_at": "2026-03-11T18:25:43Z"
}
```

---

## Endpoint Response Contracts

## Authors

- `GET /v1/authors`
  - `200 OK`: paginated list of `Author`
- `POST /v1/authors`
  - `201 Created`: `Author`
- `GET /v1/authors/{id}`
  - `200 OK`: `Author`
- `PUT /v1/authors/{id}`
  - `200 OK`: `Author`
- `PATCH /v1/authors/{id}`
  - `200 OK`: `Author`
- `DELETE /v1/authors/{id}`
  - `204 No Content`
- `GET /v1/authors/{id}/articles`
  - `200 OK`: paginated list of `ArticleOverview`

## Articles

- `GET /v1/articles`
  - `200 OK`: paginated list of `ArticleOverview`
- `GET /v1/articles/{id}`
  - `200 OK`: `Article`
- `POST /v1/articles`
  - `201 Created`: `Article`
- `PUT /v1/articles/{id}`
  - `200 OK`: `Article`
- `PATCH /v1/articles/{id}`
  - `200 OK`: `Article`
- `DELETE /v1/articles/{id}`
  - `204 No Content`

---

## Notes

- Timestamps are RFC3339 strings.
- Optional fields may be omitted when empty.
