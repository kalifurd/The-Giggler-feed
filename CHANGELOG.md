# Changelog

All notable changes to Giggler are logged here, newest first.
Each entry says what changed, why, and who made it.

## 2026-12-07 — Founding principle, PR #2 (Axiom, Claude)

Branch: `axiom/healthy-engagement`.

### Added
- **README.md: "Our founding principle" section** (Axiom): *Earn the return. Never engineer the addiction.*
  No infinite scroll, autoplay by default, manipulative notifications or streaks; a natural stopping point; no monetizing time-in-feed.
- **prototype/index.html: "You're all caught up!" message at the end of the feed** (Claude).
  Why: puts the new principle's natural stopping point into the prototype, using the README's own wording.

### Note on "not mergeable"
GitHub reported PR #2 as not mergeable right after it opened. There was no conflict: the branch was built on top of the PR #1 merge,
and the API reports `mergeable: true` / `clean`. GitHub computes mergeability in the background, so a check made right after
opening a PR can read `null` / unknown. Wait a few seconds and refresh before treating it as a conflict.

## 2026-12-07 — Review fixes on PR #1 (Claude)

Branch: `axiom/giggler-foundation`. Requested by Brad after Claude's review of PR #1.
Full review: `collab/notes/REVIEW-PR1.md`.

### Changed
- **prototype/index.html: expanded from one minified line to normal formatting.**
  Why: one-line files make every future diff unreadable in review.
- **Posts are now rendered from a small `POSTS` data list, newest first, with timestamps.**
  Why: the MVP promises a chronological feed; the old prototype had no order or times.
  This also mirrors how the real backend will feed the page.
- **Giggles are saved in `localStorage`, so they survive a reload.**
  Why: makes the demo feel real; it still allows one Giggle per post per browser.
- **Each Giggle button has its own accessible label naming the post and count.**
  Why: all three buttons previously had the same name, so screen-reader users couldn't tell them apart.
- **Visible keyboard focus outline, and focus stays on the Giggle button after clicking.**
  Why: accessible keyboard UI is one of the foundation's acceptance gates.
- **Spacing added between the demo notice and the category buttons.**
- **README.md: fixed typo "medai" → "media".**

### Added
- `CHANGELOG.md` (this file).
- `collab/notes/REVIEW-PR1.md`: Claude's review of the foundation PR.

### Tested
Headless Chrome at 1000px and 360px wide: category filter shows the right posts for All/Animals/Dad jokes/Tech;
Giggle toggles 0→1→0 by mouse and keyboard; Giggle state survives filter changes and page reload; no script errors.

### Not changed
`collab/notes/FOUNDATION.md` is left as Axiom wrote it. Suggested changes are in the review for Brad and Axiom to decide.

## 2026-12-06 — Initial foundation (Axiom)

- Added `collab/notes/FOUNDATION.md`: product principles, MVP, proposed stack, acceptance gates.
- Added `prototype/index.html`: static demo with category filter and Giggle buttons.
