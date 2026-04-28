# Responsive Design Lab

Responsive Design Lab is a static HTML and CSS teaching site focused on core responsive design concepts. Each topic gets its own page and stylesheet so the layout patterns stay easy to study, compare, and extend.

The project is intentionally simple: no framework, no build step, and no JavaScript dependency for the lesson pages themselves. That makes it useful for teaching, quick experiments, and editing directly in the browser or in VS Code.

## What’s Included

- A landing page that introduces the lesson series and links to each topic.
- Individual pages for common responsive design techniques.
- A matching CSS file for each lesson so styles stay isolated and readable.
- A fluid layout demo under `pages/` that shows a sidebar + content layout with cards, links, and responsive behavior.

## Lessons

The root page links to the main lesson set:

- `fluid-layouts.html` - percentage-based and flexible page structure
- `media-queries.html` - breakpoint-driven layout changes
- `responsive-typography.html` - fluid, readable type scaling
- `responsive-images.html` - flexible media behavior
- `navigation-patterns.html` - common responsive nav patterns
- `clamp.html` - responsive sizing with `clamp()`
- `container-queries.html` - components that respond to their own space
- `flexbox-layouts.html` - one-dimensional flexible alignment
- `grid-layouts.html` - two-dimensional responsive layout systems
- `aspect-ratio.html` - maintaining stable component shapes
- `exercises.html` - practice tasks and a capstone challenge

## Project Structure

```text
.
├── index.html
├── aspect-ratio.html
├── clamp.html
├── container-queries.html
├── exercises.html
├── flexbox-layouts.html
├── fluid-layouts.html
├── grid-layouts.html
├── media-queries.html
├── navigation-patterns.html
├── responsive-images.html
├── responsive-typography.html
├── css/
│   ├── main.css
│   ├── aspect-ratio.css
│   ├── clamp.css
│   ├── container-queries.css
│   ├── exercises.css
│   ├── flexbox-layouts.css
│   ├── fluid-layouts.css
│   ├── grid-layouts.css
│   ├── media-queries.css
│   ├── navigation-patterns.css
│   ├── responsive-images.css
│   └── responsive-typography.css
└── pages/
    ├── index.html
    └── fuild-layout.html
```

## How To Use

### Open it locally

Because this is a static site, you can open `index.html` directly in a browser. For the best experience, use a local server such as VS Code Live Server so internal links and remote assets behave consistently.

### Recommended workflow

1. Open the folder in VS Code.
2. Launch `index.html` or serve the folder with a local static server.
3. Pick a lesson page and compare the HTML with its matching stylesheet in `css/`.
4. Resize the browser to see how the layout changes at different widths.

## Design Notes

- The index page acts as the overview and lesson map.
- Each topic page is isolated so students can focus on one responsive concept at a time.
- The styling emphasizes readability, spacing, and clear breakpoints over heavy decoration.
- The `pages/fuild-layout.html` demo includes a responsive aside, content area, links, and card-based media examples.

## Working On The Project

If you want to add a new lesson:

1. Create a new HTML page in the project root.
2. Add a matching CSS file in `css/`.
3. Link the new lesson from `index.html`.
4. Keep the content focused on one responsive technique per page.

If you want to improve an existing lesson, try to keep the changes local to that page and stylesheet so the teaching structure stays clear.

## Browser Compatibility

The site is written with modern HTML and CSS features that work well in current desktop and mobile browsers. Some lessons use newer layout features such as `clamp()` and container queries, so use an up-to-date browser when testing.

## Media And Fonts

- The main landing page loads the `Inter` font from Google Fonts.
- Some lesson examples use remote images for layout demonstrations.
- If you need the site to work fully offline, replace those assets with local files.

## Notes

- The repository contains a nested demo page at `pages/index.html` that currently mirrors the fluid-layout example.
- The file name `pages/fuild-layout.html` is kept as-is to match the existing workspace structure.
