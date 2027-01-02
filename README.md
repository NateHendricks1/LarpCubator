# LarpCubator

Satirical one-page generator for fake LARP startup ideas. Each pitch is four slots: a modifier, a tech, a suffix, and a vertical.

Open `index.html` in a browser. No build step, no dependencies, no backend.

## Use

- Click **Generate**, or press space.
- The reels spin and stop left to right, with the vertical landing last.

## Cloudflare Pages

Deploy as a static site:

- Project name: `larpcubator`
- Production URL: `larpcubator.pages.dev`
- Build command: leave empty
- Build output directory: `/` (repository root)

The site is a single `index.html` with inline CSS and JS, so Pages can serve the repo as-is.
