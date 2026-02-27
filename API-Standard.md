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
    - `limit: int` -- limit the results to the top `n` articles
    - `section: string` -- news, opinion, sports, entertainment, comics
    - `sort_by: string` -- date
    - `sort_direction: string` -- asc, desc
    - `start_date: string`
    - `end_date: string`
    - `status: string` -- draft, published

## Articles
- `GET /v1/articles` returns a list of articles with optional params
  - Parameters
    - `limit: int` -- limit the results to the top `n` articles
    - `section: string` -- news, opinion, sports, entertainment, comics
    - `sort_by: string` -- date
    - `sort_direction: string` -- asc, desc
    - `start_date: string`
    - `end_date: string`
    - `status: string` -- draft, published
- `GET /v1/articles/{id}` get article object
- `POST /v1/articles` append article object
- `PUT /v1/articles/{id}` replace article object
- `PATCH /v1/articles/{id}` update article object
- `DELETE /v1/articles/{id}` delete article object

## Media
Coming soon