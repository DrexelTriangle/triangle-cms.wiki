# V1 Response Shapes

## Utility/Placeholder Shape

Used by `GET /users` and currently by placeholder `media` routes.

```json
{
  "status": "OK",
  "message": "Users endpoint hit",
  "code": 200
}
```

## Authors

### `AuthorOverview`

```json
{
  "id": 123,
  "slug": "jane-doe",
  "display_name": "Jane Doe"
}
```

### `GET /v1/authors`

```json
[
  {
    "id": 123,
    "slug": "jane-doe",
    "display_name": "Jane Doe"
  }
]
```

### `Author`

```json
{
  "id": 123,
  "slug": "jane-doe",
  "display_name": "Jane Doe",
  "first_name": "Jane",
  "last_name": "Doe",
  "email": "jane@example.com"
}
```

### `GET /v1/authors/{slug}/articles`

```json
{
  "author": {
    "id": 123,
    "slug": "jane-doe",
    "display_name": "Jane Doe"
  },
  "articles": [],
  "pagination": {
    "page": 1,
    "limit": 20,
    "offset": 0,
    "hasMore": false,
    "has_more": false
  }
}
```

## Articles

### Legacy List Card Item

Returned by list-like article responses (`/v1/articles`, `/v1/search`, section feeds, author article feed).

```json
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
  "is_featured": false,
  "published_date": "2026-03-11T18:25:43Z"
}
```

### `GET /v1/articles`

```json
{
  "articles": [],
  "pagination": {
    "page": 1,
    "limit": 20,
    "offset": 0,
    "hasMore": false,
    "has_more": false
  }
}
```

### `GET /v1/search`

```json
[]
```

### `GET /v1/articles/{slug}`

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

Notes:
- `published_date` is omitted for draft/unpublished articles.
- `related` can contain up to 3 list-card-like article items if vector search infra is available.

## Section/Subsection Feeds

### `GET /v1/sections/{section_slug}/articles`

```json
{
  "section": {
    "slug": "news",
    "name": "News",
    "canonical_title": "News"
  },
  "subsections": [
    {
      "slug": "academic-transformation",
      "name": "Academic Transformation",
      "canonical_title": "Academic Transformation"
    },
    {
      "slug": "politics",
      "name": "Politics",
      "canonical_title": "Politics"
    }
  ],
  "articles": [],
  "pagination": {
    "page": 1,
    "limit": 20,
    "offset": 0,
    "hasMore": false,
    "has_more": false
  }
}
```

Notes:
- `subsections` is populated from `site_taxonomy` where `kind='subsection'` and `parent_slug=<section_slug>`.
- Order is stable by taxonomy insertion id.

### `GET /v1/subsections/{subsection_slug}/articles`

```json
{
  "section": {
    "slug": "news",
    "name": "News",
    "canonical_title": "News"
  },
  "subsection": {
    "slug": "politics",
    "name": "Politics",
    "canonical_title": "Politics"
  },
  "articles": [],
  "pagination": {
    "page": 1,
    "limit": 20,
    "offset": 0,
    "hasMore": false,
    "has_more": false
  }
}
```

## Homepage

### `GET /v1/homepage`

```json
{
  "news": [],
  "opinion": [],
  "sports": [],
  "entertainment": [],
  "candp": [],
  "columns": [],
  "developingstories": [
    {
      "slug": "questions-arise-over-academy-of-natural-sciences",
      "link": "questions-arise-over-academy-of-natural-sciences",
      "title": "Questions arise over Academy of Natural Sciences",
      "excerpt": "Administration is tight-lipped as a petition is circulating...",
      "show_in_news": false,
      "label": [
        {
          "id": 23671,
          "name": "Academy of Natural Sciences",
          "slug": "academy-of-natural-sciences"
        }
      ]
    }
  ]
}
```

Notes:
- Values use the same list-card article item shape as other list endpoints.
- `developingstories` is currently hardcoded in the handler.
- Section limits are fixed in the handler: `news=13`, `opinion=5`, `sports=6`, `entertainment=8`, `candp=6`, `columns=5`.

## Media Current State

`/v1/media*` endpoints are currently placeholders returning the utility shape at the top of this page.
