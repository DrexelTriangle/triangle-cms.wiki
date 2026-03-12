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

## Special Editions

- `welcome-week`
- `the-rectangle`
- `100-year-anniversary`

## Suggested API Usage

- `GET /v1/sections/{section_slug}/articles`
- `GET /v1/subsections/{subsection_slug}/articles`
- `GET /v1/navigation` returns full taxonomy for frontend menus.

### Example `GET /v1/navigation` response

```json
{
  "utility_pages": [
    { "slug": "about", "label": "About" },
    { "slug": "contact-us", "label": "Contact Us" }
  ],
  "sections": [
    {
      "slug": "news",
      "label": "News",
      "subsections": [
        { "slug": "academic-transformation", "label": "Academic Transformation" },
        { "slug": "politics", "label": "Politics" }
      ]
    }
  ],
  "special_editions": [
    { "slug": "welcome-week", "label": "Welcome Week" }
  ]
}
```
