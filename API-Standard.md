# Routes

## Authors
- `GET /authors` returns list of all authors
  - Parameters
    - limit: int
    - sort-by: string -- date
    - sort-direction: string -- ascending, descending
    - wrote: int -- article ID
- `GET /authors/{id}` returns a specific author
- `POST /authors` append new author object
- `PUT /authors/{id}` replace current author object

## Articles
- `GET /articles`
  - Parameters
    - limit: int
    - section: string -- news, opinion, sports, entertainment, comics
    - sort-by: string -- date
    - sort-direction: string -- ascending, descending
    - written-by: int -- author ID
- `GET /articles/{id}`
- `POST /articles`
- `PUT /articles/{id}`

## Media
TBD