# scryware.io: agent instructions

Read this file and `CONTEXT.md` first. This is a public repo and the
live company website: static HTML and CSS on GitHub Pages, no build
step, and `main` is what publishes. Verify live branch and open PRs
before editing; other lanes may be working here, and dirty work is
preserved.

## Shared rules

Maintainers: the canonical shared rules home is `SHARED-RULES.md` in
the private scryware-games-hub repo (decided 2026-12-11). This file stands
on its own for anyone without that access. Precedence: the owner's
active ruling, then this repo's AGENTS/CONTEXT, then verified live
state for facts, then shared rules. Flag conflicts; do not silently
pick a side.

## Site rules

- Public copy needs the owner's exact approval before it goes live,
  apart from standing exceptions recorded in the shared rules (for
  example syncing already-approved listing graphics). New or changed
  graphics need approval first. A docs-only change is not a license to
  touch page copy.
- Claims must be true today. Released titles are named as released;
  unreleased work is not presented as available. Street Soccer is
  closed and gets no card. The recorded exception is Tornado Evolution
  and Wizard Idle Defense shown as coming soon (2026-12-07). No version
  numbers or dates on marketing pages. Check the live store or repo
  state before changing any availability claim.
- No other company's game, app, icon, notification, or personal detail
  in any screenshot or capture. Sweep every public image before use.
- No personal name or location in public copy. Use the current logo
  lockup; do not redraw or recolor it.
- Privacy pages are claims, not decoration. Privacy text, consent
  experience, and actual loading behavior must match. Analytics may
  stay only with consent and disclosure before it loads; no collection
  before consent. Do not edit privacy or analytics behavior outside a
  task that names it.
- Keep it static: no build step, no framework, no trackers or embeds
  added without a ruling. Preserve existing URLs; redirect stubs stay
  stubs unless a task says otherwise. Update `sitemap.xml` when pages
  are added or removed, and `CHANGELOG.md` for site changes.

## Git and publishing

- The README route stands: publishing is pushing to `main`. Work on a
  branch and use a small single-theme PR when another lane may be
  active or the change wants review, then merge ready, reviewed work;
  the merge to main is the publish. There is no CI in this repo, so
  check pages yourself (links, images, valid structure) and read the
  live site back after publishing.
- Never commit secrets, credentials, private links, or personal data.
  This repo is public.
- Money, credentials/accounts, deletions, third-party commitments,
  archive/retirement, and anything that would greatly change the
  outcome go to the owner.
