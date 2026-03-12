# V1 Response Shapes

## Shared

### `PaginatedResponse<T>`

```json
{
  "items": [],
  "limit": 20,
  "offset": 0,
  "total": 143,
  "has_more": true
}
```

### `AuthorOverview`

```json
{
  "id": 123,
  "display_name": "Jane Doe",
  "first_name": "Jane",
  "last_name": "Doe"
}
```

### `ArticleCard`

```json
{
  "id": 456,
  "headline": "New CMS Launch",
  "byline": "Jane Doe",
  "date": "2026-03-11T18:25:43Z",
  "excerpt": "Short summary text",
  "photo": "https://cdn.example.com/image.jpg",
  "slug": "new-cms-launch",
  "category": "engineering"
}
```

### `GalleryItem`

```json
{
  "id": 201,
  "file_name": "hero-banner.jpg",
  "url": "https://cdn.example.com/media/hero-banner.jpg",
  "alt_text": "Homepage hero banner",
  "width": 1920,
  "height": 1080,
  "mime_type": "image/jpeg"
}
```

### `MediaOverview`

```json
{
  "id": 201,
  "file_name": "hero-banner.jpg",
  "url": "https://cdn.example.com/media/hero-banner.jpg",
  "mime_type": "image/jpeg",
  "size_bytes": 482193,
  "width": 1920,
  "height": 1080,
  "alt_text": "Homepage hero banner"
}
```

### `Media`

```json
{
  "id": 201,
  "file_name": "hero-banner.jpg",
  "url": "https://cdn.example.com/media/hero-banner.jpg",
  "mime_type": "image/jpeg",
  "size_bytes": 482193,
  "width": 1920,
  "height": 1080,
  "alt_text": "Homepage hero banner",
  "caption": "Spring launch campaign",
  "created_at": "2026-03-11T18:25:43Z",
  "updated_at": "2026-03-11T18:25:43Z"
}
```

## Homepage

### `GET /v1/homepage`

```json
{
  "new": [],
  "developing_stories": [],
  "columns": [],
  "major_sections": [
    {
      "section_slug": "news",
      "section_name": "News",
      "items": []
    }
  ]
}
```

- `new`: `ArticleCard[]` (13 max)
- `developing_stories`: `ArticleCard[]` (5 max)
- `columns`: `ArticleCard[]` (5 max)
- `major_sections[].items`: `ArticleCard[]` (5 max each)

## Authors

### `GET /v1/authors`

`PaginatedResponse<Author>`

### `GET /v1/authors/{id}`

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

### `GET /v1/authors/{id}/articles`

`PaginatedResponse<ArticleOverview>`

### `GET /v1/authors/{id}/profile-feed`

```json
{
  "author": {
    "id": 123,
    "name": "Jane Doe"
  },
  "articles": {
    "items": [
      {
        "id": 456,
        "headline": "New CMS Launch",
        "byline": "Jane Doe",
        "date": "2026-03-11T18:25:43Z",
        "excerpt": "Short summary text",
        "photo": "https://cdn.example.com/image.jpg",
        "slug": "new-cms-launch",
        "category": "engineering"
      }
    ],
    "limit": 20,
    "offset": 0,
    "total": 55,
    "has_more": true
  }
}
```

## Articles

### `GET /v1/articles`

`PaginatedResponse<ArticleOverview>`

### `GET /v1/sections/{section_slug}/articles`

```json
{
  "section": {
    "slug": "news",
    "name": "News"
  },
  "subsections": [
    {
      "slug": "local",
      "name": "Local"
    },
    {
      "slug": "world",
      "name": "World"
    }
  ],
  "articles": {
    "items": [],
    "limit": 20,
    "offset": 0,
    "total": 85,
    "has_more": true
  }
}
```

### `GET /v1/subsections/{subsection_slug}/articles`

```json
{
  "subsection": {
    "slug": "lovetriangle",
    "name": "Love Triangle",
    "section_slug": "columns"
  },
  "articles": {
    "items": [],
    "limit": 20,
    "offset": 0,
    "total": 23,
    "has_more": true
  }
}
```

## Media

### `GET /v1/media`

`PaginatedResponse<MediaOverview>`

### `GET /v1/media/{id}`

`Media`

### `GET /v1/media/gallery`

```json
{
  "items": [
    {
      "id": 201,
      "file_name": "hero-banner.jpg",
      "url": "https://cdn.example.com/media/hero-banner.jpg",
      "alt_text": "Homepage hero banner",
      "width": 1920,
      "height": 1080,
      "mime_type": "image/jpeg"
    }
  ],
  "limit": 60,
  "offset": 0,
  "total": 812,
  "has_more": true
}
```
