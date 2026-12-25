# Macro and Deals website: how to work on it

Live site: https://macroanddeals.github.io (GitHub Pages, branch `main`, root). YouTube: @MacroandDeals. Public contact email: macroanddeals@gmail.com. The YouTube channel is still owned by the older macrotodeal@gmail.com login until it is moved.

## Structure
- `_build/content/videos.json`: one entry per video. Edit this to add or change videos.
- `_build/build.py`: generates all `.html` pages at the repo root and `videos/<id>.html` from `videos.json`. Run `python3 _build/build.py` after any change to the content or templates.
- `assets/style.css`: all styling. Colour tokens are at the top (`--macro` teal, `--deals` brass, `--paper`, `--ink`).
- `downloads/`: one-page PDF notes (create it when the first PDF arrives); a video's `pdf` field holds the filename.
- Don't hand-edit generated `.html` files. Change `build.py` or `videos.json` and rebuild.

## Video entry fields
`id` (URL slug), `title`, `track` (`macro` | `deals`), `regions` (keys: global, north-america, latin-america, europe, middle-east-africa, asia, oceania), `countries`, `date` (YYYY-MM-DD), `status` (`upcoming` | `published`), `youtube_id`, `duration`, `summary`, `chain` (macro-to-deal steps shown as the diagram), `key_points`, `pdf`, `sources` ([{title, url}]).

## Rules
- Regions with no videos stay hidden automatically.
- No employer name, no deal figures, no personal contact details. The public contact email is macroanddeals@gmail.com.
- Every page keeps the disclaimer footer.
- Push directly to `main`; the site updates in 1–2 minutes.
- Keep the google-site-verification meta tag in build.py: it keeps Google Search Console ownership verified. build.py also writes sitemap.xml and robots.txt.
