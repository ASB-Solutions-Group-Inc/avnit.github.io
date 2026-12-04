# avnit.asbblog.com

Source for [avnit.asbblog.com](https://avnit.asbblog.com), the personal blog of Avnit Bambah.
It covers cloud security, AI agents, and homelab projects.

It's a static [Jekyll](https://jekyllrb.com/) site built on the
[Beautiful Jekyll](https://beautifuljekyll.com/) theme, styled after the
[HeroUI](https://heroui.com/) design system, and published by GitHub Pages from `master`.

## What's on the site

| Section | Source | Notes |
|---|---|---|
| Home feed | `_posts/` | One post per public repo under [github.com/avnit](https://github.com/avnit), plus articles (many from Medium) |
| About Me | `aboutme.md` | |
| Projects | `tags.html` (`tags#projects`) | Tag index; project posts are tagged `projects` |
| Stanford Course Work | `stanford-course-work.html`, `_stanford_course_work/` | SCPD `XCS*` coursework, kept out of the home feed and RSS |
| RSS | `feed.xml` | |

Old URLs are kept working by stub pages in `_redirects/`, which use `_layouts/redirect.html`.

## Content sync

`scripts/sync_content.py` keeps the site in step with GitHub and Medium:

- It creates a post for each new public repo. `XCS*` repos go to `_stanford_course_work/`.
- It links a Medium article to the repo post it covers instead of creating a duplicate.
- It regenerates only posts marked `auto-generated: true`. Hand-edited posts are left alone.

Settings live in `_data/content_sync.yml`: excluded repos and manual Medium-to-repo pairings.
The `sync-content.yml` workflow runs the script daily at 08:00 UTC and can also be started by hand.

```bash
pip install pyyaml
python scripts/sync_content.py --dry-run   # preview changes
python scripts/sync_content.py             # apply
```

## Styling

The theme's own CSS is unchanged. All custom styling is in one file,
[`assets/css/heroui-theme.css`](assets/css/heroui-theme.css), loaded through `site-css` in `_config.yml`.

- **Tokens:** colours, radius scale and shadows are copied from HeroUI v3's default theme (`@heroui/styles`).
- **Components:** hand-written CSS copies the look of HeroUI's Navbar and Tabs (pill links with an active tab), Card (the post feed), Chip (tags), Button, Link, Code, Table and Listbox (tag and course lists).
- **Dark mode:** follows the reader's `prefers-color-scheme` setting.
- **No build step:** HeroUI's own CSS needs Tailwind, so this file is plain CSS that GitHub Pages serves as is.

To change the look, edit the custom properties at the top of that file.

## Build locally

You need Ruby 3.x and Bundler. On Windows, use WSL. CI builds every push and PR with both Jekyll 3.9 and 4.3, because GitHub Pages uses Jekyll 3.9:

```bash
bundle install
bundle exec appraisal install
bundle exec appraisal jekyll build --future   # Jekyll 3 and 4
bundle exec jekyll serve                       # preview at http://localhost:4000
```

## Publishing

Merging to `master` publishes the site through GitHub Pages. The custom domain is set in `CNAME`.
Changes go through a pull request, and the CI build has to pass before merging.

## Repo guide

| Path | Purpose |
|---|---|
| `_config.yml` | Site settings, navbar links, colours, `site-css` |
| `_layouts/`, `_includes/` | Theme templates (`nav.html` marks the active tab) |
| `assets/css/heroui-theme.css` | Site styling |
| `_data/` | Sync settings, repo metadata, UI text |
| `scripts/sync_content.py` | GitHub and Medium sync |
| `.github/workflows/` | `ci.yml` (build check), `sync-content.yml` (daily sync) |
| `CLAUDE.md` | Content rules and conventions for AI-assisted edits |

## Credits

Theme: [Beautiful Jekyll](https://github.com/daattali/beautiful-jekyll) by Dean Attali (MIT, see `LICENSE`).
Design tokens: [HeroUI](https://github.com/heroui-inc/heroui) (MIT).
