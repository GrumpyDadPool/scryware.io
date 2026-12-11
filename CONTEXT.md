# scryware.io: context

Last verified against GitHub main: 2026-12-11 (head `f878eeb`,
2026-12-10). Recheck before citing. Rules live in `AGENTS.md`.

## Identity

- The Scryware company website at https://scryware.io, GitHub Pages
  (`CNAME`), static HTML and CSS, no build step, no CI workflows.
  Scryware Command has its own primary site at scryware.tech.
- Pages per README: index, product, apps, games, glances, company,
  testers, focusup-research, privacy, and per-app pages for Brain,
  CashGlance, Doomsday Tycoon, FocusUp, HomeGlance, LegalGlance, Umbra
  Field, and Wallpaper Watcher. `adhd-research.html` and the older
  per-app privacy URLs are redirect stubs. `sitemap.xml` and
  `app-ads.txt` are in the root.
- Maintainers: shared rules live in `SHARED-RULES.md` in the private
  scryware-games-hub (canonical home decided 2026-12-11).

## State on 2026-12-11

- Head commit installed the GA4 tag and added `sitemap.xml`
  (2026-12-10). An analytics consent and disclosure pass was running
  as a separate slice on 2026-12-11; this file does not claim the
  current loading behavior is consent-gated. Recheck the live pages
  and privacy text before citing either.
- `CHANGELOG.md` runs to 2026-12-07: Umbra Field for Desktop section,
  logo v3 lockup across the site, owner identity and location wording
  removed, Tornado and Wizard coming-soon cards. Changelog entries
  describe their date, not necessarily today; one 2026-11-30 line
  mentions a FocusUp feature whose direction later changed, so verify
  feature claims against the live app before reusing them.
- Open PRs when checked: none. Several older topic branches remain;
  check ancestry and lane ownership before reusing any.

## Not verified

- Live page-by-page accuracy, links, and store availability claims.
- Analytics consent behavior and privacy wording after the separate
  consent slice lands.
- Search Console and sitemap submission state (outside this repo).
