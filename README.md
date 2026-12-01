# LoopForge, English edition

An unofficial introduction to **LoopForge**, in English. It is the site of the
[nobru-dev/LoopForge](https://github.com/nobru-dev/LoopForge) split of
[Tencent/LoopForge](https://github.com/Tencent/LoopForge), which is open source under the MIT
License. This is not the official site of that project and is not run by Tencent.

It is a derivative of the community introduction page
[Yanami-2K/loopforge-site](https://github.com/Yanami-2K/loopforge-site) (MIT), translated and
adapted: English is the default language, the install commands are those of this split
(`mise run up`), and the page about LoopForge Local, an edition this split removed, is gone.

**Live:** https://nobru-dev.github.io/loopforge-site/

## What is in it

- `index.html` and `site/`: the home page, a long vertical scroll. A headline and a SOP designer
  animation, five team pain points, and six steps of evolution, each an animation redrawn from the
  real interface (24/7 cloud workspaces, shared sessions and the Main Bot, SOPs with gates a person
  can take over, self-healing gates, schedules and issue automation, engineering-level RSI review),
  then the product video, deployment and a footer.
- `demo/`: a standalone player for the 80-second product video, with custom controls, chapter
  markers on the timeline and a chapter list that follows playback. It autoplays muted and respects
  `prefers-reduced-motion`. The video files are served by `media.loopforge.cn`, a host that is not
  ours; see "Not ours" below.
- `docs/`: the documentation, rendered from `docs/content.js` (English and Chinese). The Markdown
  files beside it are the Chinese sources.
- `blog/`: posts as static pages (`blog/<slug>/index.html`), the list in `blog/posts.json`, an RSS
  feed in `blog/feed.xml` built by `blog/build_feed.py`. To add a post, copy an existing post's
  directory and add an entry to `posts.json`.
- `roadmap/`, `playground/` and `dash/`: the roadmap; a front-end-only simulation of a SOP run (no
  model, no code execution, no requests except static files); and a copy of the upstream dashboard
  page fed with synthetic data.

The top navigation is `site/nav.js`, shared by the home page, the roadmap and the blog. Language:
`?lang=en` or `?lang=zh`; English is the default.

## Run it locally

```bash
node scripts/preview.mjs
# open http://localhost:8317/
# or choose another port: node scripts/preview.mjs 8000
```

Static files only, no build step.

## Demo data

The conversations, diffs, review comments, test output and dashboard numbers on the pages are made
up for illustration. They are not output of a real LoopForge run. `dash/` is a copy of the upstream
dashboard page with a synthetic `dashboard-data.json`. The simulation in `playground/` uses SOP
nodes, types, artifact paths, reject targets, roles and instructions taken from upstream's
`migrations/seed/001_public_catalog.sql`.

## Not ours

- The product video and its poster are loaded from `media.loopforge.cn`, which belongs to the
  community site this one derives from. If that host changes or disappears, the video stops.
- The agent logos on the install block are trademarks of their owners: Claude (Anthropic), Codex
  (OpenAI), Cursor (Anysphere), CodeBuddy (Tencent), Pi (Earendil / pi.dev). They label which agent a
  command targets. The first four are single-colour marks from
  [LobeHub Icons](https://github.com/lobehub/lobe-icons) (MIT); the Pi mark is from pi.dev.

## License

MIT, see [LICENSE](LICENSE). `dash/index.html` is © Tencent, MIT. `site/fonts/`: Inter Tight, Geist
Mono and Montserrat (600, used for the LoopForge wordmark), SIL Open Font License 1.1
(`site/fonts/OFL-*.txt`). The logo and the lunar and Earth images carry the notices in
`site/home/ASSETS.md`.
