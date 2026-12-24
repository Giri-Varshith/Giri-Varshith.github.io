# Portfolio site

The source of Giri Varshith's portfolio: one self-contained `index.html` with no build step.

The six projects are shown as the six faces of a 3D cube. Scrolling the project list turns the cube to the matching face; dragging spins it, and clicking a face jumps to that project.

## Publish on GitHub Pages

Copy `index.html` and `.nojekyll` to the root of the `Giri-Varshith.github.io` repository's default branch. The site then appears at https://giri-varshith.github.io within a minute or two. The Rubik's Cube Solver keeps its own address at `/Rubiks-Cube-Solver/`.

## Edit

- Each project is an `<article class="proj">` in `index.html`. `--c` sets its face colour, and `data-short` is the word printed on the cube.
- Keep the projects at six: the cube has six faces.
- There's no contact email on the page on purpose. The LinkedIn links are the way to get in touch.
