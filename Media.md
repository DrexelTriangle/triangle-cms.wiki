# V1 Media

## Endpoints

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

- `GET /v1/media/gallery` frontend photo gallery
  - Query params
    - `limit: int`
    - `offset: int`
    - `query?: string`
    - `mime_type?: string`
    - `sort_by?: string` — one of `file_name`, `created_at`, `updated_at`, `size_bytes`
    - `sort_direction?: string` — `asc`, `desc`
  - Response shape: paginated `GalleryItem`

## Response Shapes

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
