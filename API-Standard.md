# Routes

## Authors
- `GET /authors` returns list of all authors
- `GET /authors/{id}` returns a specific author
- `POST /authors` append new author object
- `PUT /authors/{id}` replace current author object

## Articles
- `GET /articles`
  - Parameters
    - limit: int
    - section: string -- news, opinion, sports, entertainment, comics
    - sort-by: string -- date,
    - limit: int
- `GET /articles/{id}`
- `POST /articles`
- `PUT /articles/{id}`

## Media
