# V1 Response Shapes

## Shared

### Pagination Fields (for list responses)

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
  "slug": "jane-doe",
  "display_name": "Jane Doe"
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
      "slug": "jane-doe",
      "display_name": "Jane Doe"
    }
  ],
  "published_date": "2026-03-11T18:25:43Z",
  "categories": ["engineering"],
  "excerpt": "Short summary text",
  "photo_url": "https://cdn.example.com/image.jpg",
  "slug": "new-cms-launch",
  "status": "published",
  "comment_status": "open",
  "is_featured": false
}
```

- `status`: publishing state (`draft` or `published`)
- `comment_status`: comment system state (for example `open` or `closed`)

### `GalleryItem`

```json
{
  "id": 201,
  "file_name": "hero-banner.jpg",
  "url": "https://cdn.example.com/media/hero-banner.jpg",
  "mime_type": "image/jpeg",
  "size_bytes": 482193,
  "alt_text": "Homepage hero banner",
  "width": 1920,
  "height": 1080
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

- `new`: `ArticleOverview[]` (13 max)
- `developing_stories`: `ArticleOverview[]` (5 max)
- `columns`: `ArticleOverview[]` (5 max)
- `major_sections[].items`: `ArticleOverview[]` (5 max each)

## Authors

- `slug` is the public author identifier for route lookups.

### `GET /v1/authors`

```json
{
  "items": [],
  "limit": 20,
  "offset": 0,
  "total": 143,
  "has_more": true
}
```

- `items`: `Author[]`

### `GET /v1/authors/{slug}`

```json
{
  "id": 123,
  "slug": "jane-doe",
  "display_name": "Jane Doe",
  "first_name": "Jane",
  "last_name": "Doe",
  "email": "jane@example.com",
  "created_at": "2026-03-11T18:25:43Z",
  "updated_at": "2026-03-11T18:25:43Z"
}
```

### `GET /v1/authors/{slug}/articles`

```json
[]
```

- Response: `ArticleOverview[]`

## Articles

### `GET /v1/articles`

```json
[]
```

- Response: `ArticleOverview[]`

### `GET /v1/search` (Legacy Search Card Shape)

```json
[
  {
    "id": 456,
    "title": "New CMS Launch",
    "authors": [
      {
        "id": 123,
        "name": "Jane Doe",
        "slug": "jane-doe"
      }
    ],
    "published_date": "2026-03-11T18:25:43Z",
    "categories": [
      {
        "name": "Opinion",
        "slug": "opinion"
      }
    ],
    "excerpt": "Short summary text",
    "slug": "new-cms-launch",
    "status": "published",
    "comment_status": "open",
    "featured_image": "https://www.thetriangle.org/wp-content/uploads/2026/03/example.jpg",
    "is_featured": false
  }
]
```

### `GET /v1/articles/{slug}` (Legacy Frontend Shape)

```json
{
  "id": 456,
  "title": "New CMS Launch",
  "slug": "new-cms-launch",
  "content": "<p>Article body</p>",
  "excerpt": "Short summary text",
  "comment_status": "open",
  "is_featured": false,
  "status": "published",
  "featured_image": "https://www.thetriangle.org/wp-content/uploads/2026/03/example.jpg",
  "categories": [
    {
      "name": "Opinion",
      "slug": "opinion"
    }
  ],
  "authors": [
    {
      "id": 123,
      "name": "Jane Doe",
      "slug": "jane-doe"
    }
  ],
  "seo": {
    "seo_title": "",
    "meta_description": "",
    "focus_keyword": "",
    "canonical_url": "",
    "tags": [
      {
        "name": "News",
        "slug": "news"
      }
    ]
  },
  "related": [],
  "published_date": "2026-03-11T18:25:43Z"
}
```

- This endpoint intentionally returns a legacy compatibility shape for the current frontend.
- `featured_image` is the normalized public URL form of the stored `photo_url`.
- `categories` is derived from the WETL article `categories` field.
- `seo.tags` is derived from the WETL article `tags` field.
- `published_date` is omitted for draft/unpublished articles.

### `GET /v1/sections/{section_slug}/articles`

```json
[]
```

- Response: `ArticleOverview[]`

### `GET /v1/subsections/{subsection_slug}/articles`

```json
[]
```

- Response: `ArticleOverview[]`

## Media

### `GET /v1/media`

```json
{
  "items": [],
  "limit": 20,
  "offset": 0,
  "total": 812,
  "has_more": true
}
```

- `items`: `MediaOverview[]`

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
