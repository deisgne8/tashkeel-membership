# Tashkeel Membership

Responsive membership website with package comparison and application flows.

## Preview

https://deisgne8.github.io/tashkeel-membership/

## Run locally

```sh
python3 -m http.server 4190 --bind 127.0.0.1
```

Open http://localhost:4190/ from this project directory.

## Project

- `index.html`: page markup, membership data and interactions
- `styles.css`: base layout and components
- `figma-refinement.css`: current visual refinements
- `comparison-calendar.css`: comparison styling based on the [Tashkeel calendar](https://tashkeel.org/calendar), using white surfaces, Fresco headings, Frutiger text and fine grey dividers
- `assets/`: local images, fonts and icons

## Deployment

GitHub Pages publishes the root of the `main` branch. No build step is required.

The application flows are a browser prototype. They do not send applications to a server or process payments. Draft state is stored in the browser session.
