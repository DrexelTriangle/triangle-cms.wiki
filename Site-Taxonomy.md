# V1 Site Taxonomy

## Utility Pages

- `about`
- `contact-us`
- `join-the-triangle`
- `staff`
- `find-a-triangle`
- `photo-gallery`
- `print-archive`
- `constitution`

## Sections

### `news`

- `academic-transformation`
- `politics`
- `transit`
- `crime-policy-violations`

### `sports`

- `mens-basketball`
- `womens-basketball`
- `big-5`
- `philly-sports`
- `field-hockey`
- `mens-soccer`
- `womens-soccer`

### `opinion`

- `science-tech`
- `from-the-editor`

### `columns`

- `the-love-triangle`
- `tri-this-sweet-treat`

### `entertainment`

- `movies`
- `music`
- `happening-in-philly`
- `cooking`
- `books`
- `gaming`
- `listicles`

### `comics-puzzles`

- `political-cartoons`
- `crossword`
- `sudoku`

## Supported Section Aliases

Accepted in `section_slug` query/path handling:

- `candp` -> `comics-puzzles`
- `comics` -> `comics-puzzles`
- `comics-and-puzzles` -> `comics-puzzles`

## Special Editions

- `welcome-week`
- `the-rectangle`
- `100-year-anniversary`

## API Usage

- `GET /v1/sections/{section_slug}/articles`
- `GET /v1/subsections/{subsection_slug}/articles`

Note: `GET /v1/navigation` is not currently implemented in `routes.go`.
