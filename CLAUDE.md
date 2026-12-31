# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository

- **GitHub:** `git@github.com:UltimateEnvelopes/Support.git`
- **Live site:** https://www.ultimateenvelopes.com
- **Local clone:** `/Users/richrscott/Documents/UE 2026/UE 2026 Support/`
- **SSH auth works** — always use SSH for git push/pull

## Local Development

```bash
bundle install          # install gems (first time / after Gemfile changes)
bundle exec jekyll serve  # preview at http://localhost:4000 with live rebuild
bundle exec jekyll build  # one-off build to _site/, matches CI
```

There's no lint or test suite — verify changes by building and/or previewing locally.

## Deploying Changes

Every push to `main` triggers the GitHub Actions workflow at `.github/workflows/deploy.yml`, which runs `bundle exec jekyll build` (Ruby 3.2, Jekyll 4.3) and deploys to GitHub Pages. A local build isn't required before pushing, but running one first catches errors before CI does.

```bash
git add <files>
git commit -m "description"
git push origin main
```

Build status: https://github.com/UltimateEnvelopes/Support/actions

**GitHub Pages source must be set to "GitHub Actions"** (not "Deploy from branch") in repo Settings → Pages. The managed `pages-build-deployment` workflow does not support `jekyll-include-cache`, which this theme requires.

## Theme

Minimal Mistakes (`minimal-mistakes-jekyll` gem, `mint` skin). The theme is installed as a gem — not a remote theme. Custom overrides live in `assets/css/main.scss`, which imports the theme then adds project-specific CSS. The site colour is deep teal `#26717C` (the logo teal darkened for readable white text; the homepage hero overlay is `#1F5E67`), and the header logo is `assets/images/ue-logo-header.png` (`logo:` in `_config.yml`). App screenshots keep the app's default blue accent.

Key theme behaviors:
- `layout: single` pages automatically get the `docs` sidebar and a right-hand TOC if `toc: true` is set
- `layout: splash` (homepage only) ignores the sidebar default
- The page `title:` frontmatter renders as an automatic `<h1>` — never add a manual `# Heading` at the top of a page or the title will appear twice
- `{% include figure image_path="..." alt="..." caption="..." %}` for images
- `{% include video id="YOUTUBE_ID" provider="youtube" %}` for YouTube embeds

## Documentation Style

This site is UE's primary source of end-user support documentation — write for a non-technical customer reading on a phone or laptop, not for a developer.

- Favor short paragraphs, bullet lists, and numbered steps over dense prose — most visitors are scanning, not reading start to finish.
- Lead every page/section with what the reader gets out of it before explaining how to do it.
- Use screenshots and short video walkthroughs liberally (see "Adding Screenshots" / "Adding YouTube Videos" below) — a picture usually beats a paragraph for setup/UI steps.
- Keep pages skimmable at mobile width: avoid wide tables or long inline code blocks on end-user-facing pages when a simpler list would do.
- Every page should stay simple to update: plain Markdown plus the existing includes (`figure`, `video`), no page-specific layouts or one-off components — a future edit should only ever touch that page's own Markdown file.
- Visual appeal comes from consistency, not decoration: reuse existing patterns (the "Coming Soon" badge, the screenshot-grid/carousel includes, the video-grid, the `doc-expand` expandable section) rather than inventing new ones per page.
- For a list of similar items that each need a few lines (like the Insights cards), use expandable sections: `<details class="doc-expand" markdown="1">` + `<summary>Title</summary>`, a blank line, the Markdown, then `</details>`.

## Site Structure

| File/Folder | Purpose |
|---|---|
| `index.md` | Homepage — `splash` layout with `feature_row` sections and video grid |
| `faq.md` | FAQ hub (`/faq/`): buttons to the two product FAQs, plus general Pricing and Support questions |
| `ue26/sheet-faq.md` | UE Sheet FAQ (Sheet subpage) |
| `ue26/companion-faq.md` | Companion App FAQ (Companion subpage) |
| `pricing.md` | Pricing page: $19.99 one time (lifetime) for UE 2027, Sheet add-on + Companion; free upgrade for UE 2026 buyers |
| `videos.md` | Full videos page |
| `privacy.md` / `terms.md` | Legal pages (linked in footer, not sidebar) |
| `ue26/index.md` | UE overview page (`/ue26/`), links to the Sheet and Companion App pages |
| `ue26/google-sheet.md` | UE Sheet documentation |
| `ue26/getting-started.md` | Installing the Sheet add-on (Marketplace link from `site.marketplace_url`), setting up a blank sheet, the menu, the 30-day trial and buying, what the add-on can access (Sheet subpage) |
| `ue26/move-to-addon.md` | Moving to the Add-on: an older (copied) UE sheet to the add-on: keep the sheet (Turn Off Old Sheet Code) or start a new one and Upgrade (Getting Started subpage) |
| `ue26/startup-wizard.md` | Startup Wizard options; imports use Choose spreadsheet… (Google Picker) (Getting Started subpage) |
| `ue26/starting-balance.md` | Setting the starting balance with the wizard's Set starting payday amount (Sheet subpage). Replaces the old docs' "Setting your correct initial funding balance" |
| `ue26/sheet-reference.md` | Connecting Tiller, transaction types, first-time envelope funding, Categories sheet columns, Funding Transactions (Sheet subpage) — rebuilt for 26.x from `old docs/` |
| `ue26/payday.md` | The add-on's Payday window: Fill from, Fill remaining, Sweep all, Save as template, funding date, Fund and Undo (Sheet subpage) |
| `ue26/budget-tools.md` | Budget Tools and the Budget History tab: migration, Payday → Budgets (with Envelope details), Payday → Funding Templates (add, rename, delete), Budget Settings and Refresh Categories Columns (Sheet subpage) |
| `ue26/ue-tools.md` | The add-on's UE Tools window, one section per tab: Status, Get/Update Templates, Archive or Delete, Theme, Maintenance, Setup (Sheet subpage) |
| `ue26/companion-app.md` | UE Companion App overview: requirements, a table linking each tab page, screenshot carousel, home-screen install |
| `ue26/companion-home.md` (the Insights tab; the URL kept its old name) / `companion-envelopes.md` / `companion-balances.md` / `companion-transactions.md` / `companion-payday.md` / `companion-settings.md` | One page per app tab (Companion subpages). Each covers what the tab shows, then that tab's own settings. Per-tab settings (Envelope/Balance Settings) live on that tab's page; app-wide settings and Merchant Logos live on the Settings page |
| `ue26/companion-setup.md` | Companion App Getting Started: open ultimateenvelopes.com/app, allow access, pick UE/Tiller and the sheet (Companion subpage). The old self-deploy steps were removed in v26.12.0 |
| `ue26/tiller/` (`index.md`, `insights.md`, `budget.md`, `balances.md`, `transactions.md`) | Companion for Tiller: the Companion on a Tiller Foundation sheet. Each page covers only what's different (Budget tab instead of Envelopes, no Payday, Tiller's Balances columns, Category Health/Top Categories) and links to the main Companion pages for the rest |
| `ue26/categorize-transactions.md` | Categorizing transactions in the Companion, incl. Suggested envelopes (Companion subpage) |
| `ue26/split-transaction.md` | Split Transaction walkthrough (Companion subpage) |
| `ue26/changelog.md` | Companion App changelog — renders via `{% include changelog-content.md %}` |
| `_includes/changelog-content.md` | **Single source of truth for Companion App changelog entries** — update this when releasing a new version |
| `ue26/sheet-changelog.md` | Google Sheet changelog — renders via `{% include sheet-changelog-content.md %}` |
| `_includes/sheet-changelog-content.md` | **Single source of truth for Sheet changelog entries** — updated automatically by `scripts/promote.py` in the UE-26-Sheet repo; entries are inserted after the `<!-- ENTRIES -->` marker |
| `archive/ue2026/` | **UE 2026 Archive** (`/archive/ue2026/`, `sitemap: false`): frozen copies of the UE 2026 Sheet and Companion pages as they were on main before the add-on docs (Dec 2026), plus the old self-deploy Companion setup (`companion-setup-own-copy.md`). Own sidebar (`archive` in `_data/navigation.yml`). Don't update them; link out to current docs instead |
| `_data/navigation.yml` | Sidebar nav and masthead nav — update this when adding pages |
| `assets/images/` | Screenshots and images — reference as `/assets/images/filename.png` |
| `assets/css/main.scss` | Custom CSS overrides (footer color, video grid layout) |
| `CHANGELOG.md` | Root-level changelog for GitHub display — keep in sync with `_includes/changelog-content.md` |

## Navigation

Navigation is **manually defined** in `_data/navigation.yml` — there is no auto-generation. Adding a new page requires adding it to this file or it won't appear in the sidebar.

Current structure:
```
main:       → masthead "Get UE — $19.99" link (Gumroad)
docs:
  Documentation  → /help/  (index of every doc page)
    UE Sheet       → /ue26/google-sheet/
      Getting Started → /ue26/getting-started/
        Startup Wizard   → /ue26/startup-wizard/
        Starting Balance → /ue26/starting-balance/
        Moving to the Add-on → /ue26/move-to-addon/
      Payday          → /ue26/payday/
      Budget Tools    → /ue26/budget-tools/
      UE Tools        → /ue26/ue-tools/
      Sheet Reference → /ue26/sheet-reference/
      FAQ             → /ue26/sheet-faq/
      Changelog       → /ue26/sheet-changelog/
    UE Companion App → /ue26/companion-app/
      Getting Started           → /ue26/companion-setup/
      Insights                  → /ue26/companion-home/
      Envelopes                 → /ue26/companion-envelopes/
      Balances                  → /ue26/companion-balances/
      Transactions              → /ue26/companion-transactions/
        Categorizing Transactions → /ue26/categorize-transactions/
        Split Transaction → /ue26/split-transaction/
      Payday                    → /ue26/companion-payday/
      Settings                  → /ue26/companion-settings/
      FAQ                       → /ue26/companion-faq/
      Changelog                 → /ue26/changelog/
    Companion for Tiller → /ue26/tiller/
      Insights / Budget / Balances / Transactions → /ue26/tiller/insights/ … /ue26/tiller/transactions/
  Videos            → /videos/
  Pricing           → /pricing/
  FAQ               → /faq/  (hub: pricing, support, links to both product FAQs)
  Get UE            → Gumroad (external)
```
Privacy Policy and Terms of Service are in the footer only (not sidebar).

The sidebar nests to any depth (currently four: Documentation → UE Sheet → Getting Started → Startup Wizard). `_includes/nav_list` loops over the top-level items and hands each to `_includes/nav_item.html`, which calls itself for `children`. An item with `children` renders as an expandable `details.nav__section` (arrow, collapsed by default; `nav__subsection` below the top level) and auto-expands when the current page is anywhere inside it. Inside `nav_item.html`, only read `include.*` after a nested include: Liquid `assign` is global, so a child would overwrite it. Top-level links never get `class="active"` (the theme's active style breaks their spacing). Product names (UE Sheet, UE Companion App) are bold via `ul.nav__level-2`; levels below the first nested one aren't shrunk further (see `main.scss`).

## Adding a New Version to the Changelog

**Companion App:** Edit `_includes/changelog-content.md` — add the new version at the top. Also update `CHANGELOG.md` in the root to keep GitHub display in sync. The `ue26/changelog.md` page pulls its content automatically via `{% include changelog-content.md %}`.

**Google Sheet:** Handled by `scripts/promote.py` in the UE-26-Sheet repo (`/Users/richrscott/Documents/UE 2026/UE 2026 Sheets/`) — it bumps the Sheet's version, updates its own `CHANGELOG.md`, and inserts a matching entry into `_includes/sheet-changelog-content.md` here (after the `<!-- ENTRIES -->` marker), then commits and pushes both repos. Only edit `_includes/sheet-changelog-content.md` by hand for corrections after the fact.

## Adding Screenshots

Save images to `assets/images/` and reference them with:
```
{% include figure image_path="/assets/images/filename.png" alt="..." caption="..." %}
```

Current sheet page image names: `sheet-27-overview.jpg`, `sheet-27-envelopes.jpg`, `sheet-27-envelopes-funding.jpg`, `sheet-27-tracker.jpg`, `sheet-27-balances.jpg`, `sheet-27-payday.jpg`. **The archive has its own frozen pictures** in `assets/images/archive-ue2026/`, so replacing a picture in `assets/images/` never changes the archive.

`og-image.png` (1200×630, cropped from the UE26 cover image) is the default link-preview image set by `og_image` in `_config.yml`.

**Phone and larger-screen versions.** To give a screenshot a larger-screen (desktop) version, save it next to the phone one with `-desktop` added before the extension (`companion-balances-tab.jpg` → `companion-balances-tab-desktop.jpg`; the image type can differ). No Markdown change: `assets/js/device-shots.js` finds these files, adds a **Phone / Larger screen** switch at the top of any page that has one and a small phone / screen icon pair under each such picture (either one switches the whole page), and swaps the pictures (default: the reader's screen size, then whatever they last picked). In Larger screen mode, a `screenshot-grid` that has any desktop pictures shows them one per row and hides its phone-only pictures, since one wide view usually covers several phone views. Capture desktop shots from the app at a 1280px-wide browser window (1280×683 page), Google's banner closed, the mouse pointer parked in the bottom-right corner, and crop off the footer if it shows the version number. Carousels (`screenshot-carousel.html`) give a larger-screen slide more width. Capture phone shots from the app in Chrome resized to its narrowest window (500 CSS px wide, 500×896), Google's banner closed, the pointer off to the right; crop off the footer when it shows the version number (the Settings tab). Current set: every Companion tab page and the App overview; Getting Started (Google's deployment screens) and the Categorize/Split close-ups are phone-only.

Every figure image opens full size in a lightbox when clicked (`assets/js/image-zoom.js`, loaded via `after_footer_scripts` in `_config.yml`) — no per-image setting needed.

Only commit images that UE owns. Third-party or reference images stay out of `assets/images/`.

## Adding YouTube Videos

Use the video ID from the YouTube URL (the part after `?v=` or after `youtu.be/`):
```
{% include video id="0kbGHSoEsjY" provider="youtube" %}
```

The old copied-sheet setup video (`0kbGHSoEsjY`) was taken off the current pages for v27; a new add-on setup video would go in `videos.md` and `ue26/google-sheet.md`. The other Sheet-page videos are in (Payday Funding Workflow, Account Balances Overview, Exploring Envelope Insights, Using Tracker, Envelope Balances). The Companion App Tour video was removed for now — add a `## Videos` section back to `ue26/companion-app.md` (and the homepage grid) once that footage exists. The playlist link in `videos.md` is filled in.

## FAQs

Each product has its own FAQ in its own sidebar section. Put a question in the FAQ for the product it's about:

- `ue26/sheet-faq.md`: the Google Sheet (tabs, Startup Wizard, funding, credit cards, Tiller feeds)
- `ue26/companion-faq.md`: the Companion App (setup, phone use, app features)
- `faq.md`: only questions that apply to both, such as pricing and support

Before adding an answer, check which product the feature is actually in. Both have Envelopes, Balances, and Payday tabs, but they work differently. The UE vs. Tiller Foundation choice exists only in the Companion.

## Pending "Coming Soon" Badges

Features documented ahead of their Companion release carry `<span class="badge-coming-soon">(Coming Soon)</span>`. When that Companion version is promoted to Prod, switch each to `<span class="badge-now-available">(Now Available)</span>` (or remove it), and list any pending ones here.

None pending. (Help Inside the App and the Tiller shortcut shipped in Companion v26.10.1.)

The Insights, tools-panel, Transactions search and ⓘ menu doc updates describe Companion v26.11 (feature branch `feature/envelope-details`); they go live with that release.

**"New" badges** (`<span class="badge-new"><i class="fas fa-star" aria-hidden="true"></i> New</span>`, a green pill) read **"New in 27"** and mark pages and features added in Companion v27.0.0: the Recurring Transactions page (and its Match or Skip a Charge section) and the Companion for Tiller section (titles and sidebar), Envelopes (Rearrange Groups), Payday (The Payday Bar, Edit Budgets), Transactions (Views, Sort Order, Filter by Type) and the Insights Upcoming Recurring card. Headings with a badge carry an explicit `{: #id}` so their links don't change. Remove these badges in the release after.

**"Updated" badges** (`<span class="badge-updated"><i class="fas fa-pen" aria-hidden="true"></i> Updated</span>`, a blue pill): whenever a doc edit significantly changes an existing section, put this badge next to that section's heading **and** next to the page's entry in the sidebar (`_data/navigation.yml`); brand-new sections and pages get "New" instead. Give a badged heading an explicit `{: #id}` (its old anchor) so links keep working. The text reads **"Updated in 27"**. Currently on (v27.0.0): Insights (The Cards, Arrange the Dashboard; sidebar), Envelopes (Envelope Insights, Envelope Settings, The Tools Row; sidebar), Balances (Balance Settings; sidebar), Transactions (Your Transactions, The Toolbar, Search and Filter, Categorize Transactions; sidebar), Payday (The Payday Screen, Each Envelope, Funding Templates, Edit a Template, Add a Template, Retire or Delete a Template; sidebar), Settings (Merchant Logos; sidebar). Remove them in the release after, along with the "New" badges. (The v26.11 Budget Tools badges and the Split Transaction "Now Available" badge were removed in v27.0.0.) `_includes/toc.html` is the theme's contents list with one change: it drops the badge text from "On This Page". It matches the strings "New in 27" and "Updated in 27", so update it when the badge wording changes.

**Hero banners** sit on the three overview pages only: UE Sheet, UE Companion App and Documentation (`/help/`), set in front matter with `header: overlay_image` + `overlay_filter: 0.55` and a short `excerpt` as the tagline.

## Help Page (/help/)

`help.md` is a plain index of every doc page, grouped by product, with no
marketing copy. It's the sidebar's Documentation link. (The Companion App's Help opens
`/ue26/companion-app/`, or `/ue26/tiller/` on a Tiller sheet, in a new tab.) It builds itself from the Documentation group of the `docs` sidebar in `_data/navigation.yml`, and
each line's summary is that page's `description` front matter. When adding a
doc page: add it to the sidebar and give it a one-sentence `description`.
Its "More Help" (Videos, FAQ, Pricing) and "Policies" (Privacy, Terms,
License) lists are hard-coded in `help.md`, so it covers every page on the site.
