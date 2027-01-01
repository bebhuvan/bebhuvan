# bebhuvan.com

My personal website: long essays, short notes and links, the small websites I build, the books I read and a /now page.

**Live site:** [bebhuvan.com](https://bebhuvan.com)

The design is *Contributor on the grid* (October 2026): a 12-column grid with numbered sections on ink rules, Host Grotesk for headlines and labels, Source Serif 4 for everything read at length, margin notes in their own columns beside the text, and one flame accent. A white ground by default, with a dark mode that follows the reader's system setting and a switch in the header to override it. No cookies, no trackers, and the only JavaScript is the few lines behind that switch.

The notes are a commonplace book that used to live at rabbitholes.garden. All of it moved here in October 2026 with the same slugs.

## What's on the site

| Address | What it is |
| --- | --- |
| `/` | Home: latest essays and notes, featured projects, /now and the bookshelf |
| `/writing/` | Every essay. Each one lives at `/blog/<slug>/` |
| `/notes/` | Notes, newest first, 30 to a page (`/notes/2/`, ...), plus a stream per kind (`/notes/links/`, `/notes/verse/`, ...). Each note lives at `/notes/<slug>/` |
| `/topics/` | Every tag used at least twice, each with its own page at `/topics/<tag>/` |
| `/books/` | What I'm reading and have read, one page per book |
| `/projects/` | The small websites I build |
| `/now/` | The newest /now entry, with older ones below it |
| `/trails/` | "Elsewhere": my latest posts on Substack and Paper Lanterns, fetched at build time |

Feeds: `/rss.xml` (everything), `/writing/rss.xml` (essays), `/notes/rss.xml` (notes). `/updates-rss.xml` is the old notes feed, kept for its subscribers. There's also `/sitemap-index.xml`.

For language models: `/llms.txt`, `/llms-full.txt`, and any essay or note as Markdown at `<its address>index.md`.

Notes without an image of their own get a generated social card at `/og/notes/<slug>.jpg`. Everything else shares `public/og.jpg`.

## Writing

### From a phone (Pages CMS)

Everything is edited in [Pages CMS](https://app.pagescms.org), configured in `.pages.yml`. Saving commits to this repo, and the site deploys itself a minute or two later.

- **Notes**: title, kind (note, link, quote, verse), the source link if there is one, and the text. The date fills itself in.
- **Essays**: plain Markdown, so margin notes (`[^1]`) and embeds survive. New essays start as drafts: readable at their address, but not listed anywhere and not indexed. Untick *Draft* to publish.
- **Books**: title, author, reading/read, and a one-line verdict. Notes optional.
- **Now**: add a new entry. The newest is the /now page and older ones stay below it.
- **Projects**: name, tagline, description, address, and which group it belongs to. *Featured* (with a screenshot) puts it on the home page.

### By hand

Each collection is a folder of Markdown files under `src/content/`. The file name becomes the slug.

| Folder | File name | Required frontmatter |
| --- | --- | --- |
| `src/content/blog/` | `YYYY-MM-DD-title.md` | `title`, `description`, `publishDate` |
| `src/content/notes/` | `YYYY-MM-DD-title.md` | `title`, `date` |
| `src/content/books/` | `title.md` | `title`, `author` |
| `src/content/now/` | `YYYY-MM-DD-now.md` | `date` |
| `src/content/projects/` | `title.md` | `title`, `description` |

A new note looks like this:

```markdown
---
title: "The underground war between Russia and Ukraine"
kind: link                  # note | link | quote | verse
url: https://example.com/the-article
date: 2026-11-02T11:59
tags: [war, ukraine]
draft: false
---
What I thought of it, in Markdown.
```

Every optional field is in `src/content.config.ts`, the site's schema. Keep it in step with `.pages.yml` when adding a field.

A few things that are handy to know:

- **Dates** are written as wall-clock times with no time zone (`2026-10-19T23:30`), the way Pages CMS writes them. The build reads them as UTC so the date prints exactly as written.
- **Tags** are lower-cased, split on commas, and a few synonyms are folded together (`artificial intelligence` → `ai`).
- **Drafts** (`draft: true`): a draft essay is still built, so it can be read at its address, but it's left out of lists, feeds and the sitemap, and marked noindex. A draft note gets no page at all until it's published.
- **Images** go in `public/blog-images/`, `public/note-images/`, `public/book-images/` or `public/project-images/`.
- **Margin notes**: Markdown footnotes (`[^1]`) are set in the margin beside the text.
- **Link previews**: a note's `url`, and any paragraph that is only a pasted URL, becomes a preview card. These are fetched once and kept in `src/data/link-previews.json` and `public/link-images/`.

## Running it locally

Needs Node 22.23.4 or newer (`.nvmrc` says `22`).

```bash
npm install
npm run dev      # dev server at localhost:4321
npm run build    # production build to dist/
npm run preview  # preview the build
```

`npm run build` runs two scripts before `astro build`:

- `scripts/link-previews.mjs` fetches previews for any new links. Set `NO_PREVIEWS=1` to skip it when offline.
- `scripts/images.mjs` writes widths and heights for every image to `src/data/images.generated.json`, and makes WebP copies of heavy uploads (`-768w.webp`, `-1400w.webp`). Both are build output and aren't committed.

To see the site with the redirects too, build it and run the Worker locally with `npx wrangler dev`.

## How it deploys

- The site is static. It's served by a Cloudflare Worker, `bhuvan-blog` (`wrangler.toml`), from the `dist/` folder.
- `src/worker.js` runs only for paths that aren't a file. It redirects old addresses (`/marginalia`, `/updates/...`, `/feed`, `/atom.xml`, old Rabbit Holes `/posts/...` and `/tags/...`) with a 301, and otherwise serves the 404 page.
- `public/_headers` sets cache and security headers for the static files.
- GitHub Actions (`.github/workflows/deploy.yml`) builds every pull request as a check, and builds and deploys every push to `master`.
- A second workflow (`scheduled-build.yml`) rebuilds and deploys every other day, so `/trails/` picks up new posts from elsewhere. It can also be run by hand from the Actions tab.
- Both deploys need the `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` repository secrets.

## What's where

```
src/
  content/            essays, notes, books, now, projects (Markdown)
  content.config.ts   the schema for all of them
  pages/              one file per page, feed and llms.txt
  layouts/Base.astro  the page shell: head, header, footer
  components/         note rows and the like
  plugins/            rehype plugins: margin notes, image sizes, bare links
  utils/              shared helpers, feeds, the /trails/ feed reader
  styles/site.css     all the CSS
  worker.js           the redirect Worker
public/               images, icons, _headers, robots.txt
scripts/              link previews, image sizes, the og.jpg card, the Rabbit Holes import
migration/            the Worker that redirects rabbitholes.garden here
.pages.yml            Pages CMS setup
```

The support page is `src/pages/support.astro`; its payment address is `support` in `src/utils/site.ts`.

## Built with

[Astro](https://astro.build) 7 (static output, Markdown content collections on the unified remark/rehype pipeline), `@astrojs/sitemap`, `@astrojs/rss`, Sharp for images, Satori for the note cards, and Wrangler for deploys.
