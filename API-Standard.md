# Routes

## Authors
- `GET /v1/authors` returns list of all authors
  - Parameters
    - `limit: int`
    - `sort_by: string` -- date
    - `sort_direction: string` -- asc, desc
    - `wrote: int` -- article ID
- `POST /v1/authors` append new author object

- `GET /v1/authors/{id}` returns a specific author
- `PUT /v1/authors/{id}` replace author object
- `PATCH /v1/authors/{id}` update author object
- `DELETE /v1/authors/{id}` delete author object

- `GET /v1/authors/{id}/articles` returns a list of articles written by an author with optional params
  - Parameters
    - `limit: int`
    - `section: string` -- news, opinion, sports, entertainment, comics
    - `sort_by: string` -- date
    - `sort_direction: string` -- asc, desc
    - `date_range: string`
    - `status: string` -- draft, published, archived

## Articles
- `GET /v1/articles` returns a list of articles with optional params
  - Parameters
    - `limit: int`
    - `section: string`
    - `sort_by: string` -- date
    - `sort_direction: string` -- asc, desc
    - `date_range: string`
    - `status: string` -- draft, published, archived
- `GET /v1/articles/{id}` get article object
- `POST /v1/articles` append article object
- `PUT /v1/articles/{id}` p
- `PATCH /v1/articles/{id}`
- `DELETE /v1/articles/{id}`

## Media
TBD