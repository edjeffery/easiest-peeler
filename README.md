# The Easiest Peeler

A playful, single-page site that ranks UK easy-peeler oranges by how easy they are to peel.

## What’s Inside
- Hero + ranking cards for the 2026 list
- Detailed peel cards with modal previews
- Filters (store + variety) and a quick/detailed view toggle
- “Quick peel picker” quiz that highlights a best match
- Methodology panel with scoring rubric
- Changelog and community submission form

## Run Locally
This is a static site. Open `index.html` directly in your browser or use a simple local server:

```bash
python3 -m http.server
```

Then visit `http://localhost:8000`.

## Project Structure
- `index.html` – markup, content, and small interactions
- `styles.css` – theme, layout, and component styling

## Customize
- Update ranking content in the `#ranking` and `#details` sections.
- Adjust rubric weights in the “How we test” table.
- Add new stores or varieties by duplicating a rank card and updating `data-store` and `data-variety`.

## Notes
Submissions in the community form are currently front-end only (no backend). If you want to store submissions, wire the form to a server endpoint or a service like Formspree.
