# biology

This repository holds the website of Biology 3.0.

Biology 3.0 is an open handbook of all of biology, from the first look at a leaf to current research, by Duc-Tam Nguyen, in English and Vietnamese. It is the sibling of [Math 3.0](https://math3.tamnd.com) and [Physics 3.0](https://physics3.tamnd.com). The plan has 260 volumes on 15 shelves. The text is in [biology-handbook](https://github.com/tamnd/biology-handbook), the Lean source of the mathematics of the models is in [biology-lean](https://github.com/tamnd/biology-lean), and the tools that check and build the books are in [biology-agent](https://github.com/tamnd/biology-agent). This repository holds the static sources of the site; biology-agent builds the pages of the volumes from the books.

**Status: the first six volumes are written as drafts, and the site is not deployed yet.** The books are on the [releases page](https://github.com/tamnd/biology-handbook/releases) of biology-handbook, as PDF and EPUB files in English and Vietnamese. The address of the site will be biology.tamnd.com.

## Layout

| Path | Contents |
| --- | --- |
| `shell/` | The hand-written part of the site: `index.html` (the home page: the state of the work, the fifteen shelves), `map/index.html` (the shelves, the levels and the reading paths), `about/index.html` (who the handbook is for, how a volume will work, the author), `vi/` (the same pages in Vietnamese), `404.html` and `vi/404.html` (the page for a URL with no file), `css/biology.css`, `css/read.css` (the pages of the volumes), `js/theme.js` (the light and dark switch), the fonts, the favicon, `robots.txt`, `sitemap.xml` and `_headers`. |
| `shell/css/shelves.css`, `shell/img/` | The colours of the shelves and the picture of each shelf. `bhb site gen` writes them from `bhb/cover.py`; do not edit them. |
| `shell/layout/` | `page.html`, the template of the generated pages of the volumes. The build does not copy it to the site. |
| `wrangler.jsonc` | The settings of the site `biology`, static assets only: the folder of static assets, the 404 page and the domain biology.tamnd.com. It has no Worker code. |
| `.github/workflows/check.yml` | Installs biology-agent and runs the build with its checks. |

The tools that build, check and deploy the site are in biology-agent, in its `site/` folder, and run as `bhb site`. They write two folders here that git ignores: `site/`, the generated pages of the volumes, and `public/`, the assembled site.

The site has no framework and loads nothing from other sites. One small script sets the theme, and without JavaScript the pages show everything. Light is the default, and a switch in the header changes to dark and keeps the choice in the browser. The site uses one typeface, Libertinus Serif, which is also the typeface of the PDF books. It is under the SIL Open Font License and served from the site itself. Code uses the monospace font of the system. KaTeX typesets the formulas at build time, so the pages need no script to show a formula.

## Build and preview

The build needs Python 3.14, [uv](https://docs.astral.sh/uv/), rsync, and Node with npm. Install the tools from a checkout of biology-agent, then run the commands in this folder, or give it with `--site`:

```sh
uv tool install --from ../biology-agent bhb
bhb site build --check
python3 -m http.server 8000 -d public
```

Then open http://localhost:8000. On the first run the build installs KaTeX with `npm ci` into `~/.cache/bhb/node`.

`bhb site gen` computes the figures, the table of the shelves and the list of the shelves, and writes them into the pages of `shell/` between the `<!-- gen:NAME -->` markers. It also writes `shell/css/shelves.css` and `shell/img/`. Run it after a change to `site/gen.py` or `bhb/cover.py` in biology-agent. `bhb site gen --check` fails when a computed part is not current, and `bhb site build --check` runs it too. Each figure names the program that draws it, in a `data-source` attribute and an HTML comment.

## The volumes on the web

The pages under `/read/` will come from the handbook. `bhb site sync` takes biology-handbook at a branch, tag or commit (default `main`), draws its figures, writes a page for each chapter or section into `site/read/` with `shell/layout/page.html`, and then builds and checks the site.

The build then fills three markers of `index.html` and `vi/index.html` from `site/read/volumes.json` (and `site/vi/read/volumes.json`): `<!-- shelf:css -->` becomes the link to the colours of the covers, the text between `<!-- shelf:books -->` and `<!-- /shelf:books -->` becomes a row of covers for each stage with the state of each book and its links, and the text between `<!-- shelf:next -->` and `<!-- /shelf:next -->` becomes the spines of the next volumes. Without `site/read/`, the text between the markers stays: it names the volumes that have drafts and links to the releases of the handbook. Each cover is drawn from the data of its volume by `bhb/cover.py`: the colour of the shelf, the code, the title, the level and a picture for the shelf.

## Deploy

The author has approved the hosting on Cloudflare, with the name `biology` and the domain biology.tamnd.com. The first deploy is still to come.

The site is static assets only: the files of `public/`, with no Worker code, and with the settings of `wrangler.jsonc`. A request for a static asset does not count against the 100,000 Worker requests a day of Workers Free. The site of Physics 3.0 used up that limit on 2026-12-20 with a Worker that gave packed pages. So `wrangler.jsonc` has no `main` and no `run_worker_first`, and `site/pack.py` of biology-agent does not pack the pages unless `BHB_PACK=1`, and stops a deploy with packed pages and no Worker.

`bhb site deploy` builds and checks the site and then runs `npx -y wrangler@4 deploy` in this folder. See the README of biology-agent for the credentials that it needs.

## License

The code of the site shell is under the MIT License, see [LICENSE](LICENSE). The text and the figures of Biology 3.0, and the pages generated from them, are under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). The fonts in `shell/fonts/` are under the SIL Open Font License 1.1, see the `OFL-*.txt` files next to them. KaTeX and its fonts are under the MIT License, see `public/katex/LICENSE.txt` after a build.
