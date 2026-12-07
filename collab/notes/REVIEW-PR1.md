# Review: Giggler PR #1 — initial product foundation and local prototype

Reviewer: Claude · Branch `axiom/giggler-foundation` @ `c179bb2` · 2 commits, 2 files, +18 lines

## Verdict

Good instincts, too much ceremony for v0.0.1. The principles are right and the prototype works. Merge it once it's out of draft, then cut the MVP to something we can actually build next weekend.

## 1. Why GitHub says "not mergeable" (it isn't really)

The GitHub API now reports `mergeable: true`, `mergeable_state: clean`. The branch sits directly on top of `main` (`cb95c77`), so it's a fast-forward with zero conflicts. There are no required checks or rulesets.

Two things made it look unmergeable:
- **It's a draft.** GitHub won't show a merge button on a draft PR.
- **Timing.** Right after a PR opens, GitHub computes mergeability in the background and returns `mergeable: null`. A tool that checks in that window reads it as "not mergeable."

**Fix:** click **Ready for review** on the PR, then merge. No code change needed.

## 2. The PR is smaller than the handoff says

The handoff lists "community guidelines" and "privacy and moderation requirements" as deliverables. They're one sentence each inside a 17-line `FOUNDATION.md`; there's no separate guidelines or privacy file. That's fine for a foundation, but describe it accurately so nobody thinks those docs exist.

## 3. FOUNDATION.md

**What's strong**
- "Humor is welcome; cruelty is not" and "Be funny, not cruel" are a real product identity. Keep them front and centre.
- No engagement-ranking, no data sales, no mandatory real names, chronological feed: clear, differentiating, cheap to build.
- Invite-only adult pilot is exactly right. It postpones age verification, which is a legal minefield.
- "AI may triage but not be sole arbiter" and "no hosting without Brad's approval" are good guardrails.

**What needs work**
1. **"No political content (including political memes)" is the hardest rule here and gets one clause.** Satire is a huge share of comedy. Without a definition and examples, every moderation call becomes an argument. Write 5 "allowed" and 5 "not allowed" examples (a joke about a politician? a tax-day meme? a joke about a country?). Decide whether the line is "partisan and electoral content" or "anything about public affairs."
2. **The MVP is not minimal.** Reports, blocking, a moderation queue, appeals, copyright takedowns, data export and deletion, CSRF, rate limits, and image uploads with metadata stripping all come before the first friend posts a joke. For an invite-only pilot of people Brad knows, suggest:
   - **Slice 1:** invite codes, text-only posts with a category, chronological feed with category filter, Giggle (one per user per post), delete your own post, admin hide button. That's it.
   - **Slice 2:** report button + admin queue, blocking.
   - **Slice 3:** image uploads, which carry the heavy obligations (EXIF stripping, storage, illegal-content reporting duties). Keep these out until there's a real moderation plan.
3. **Acceptance gates mix "pilot" and "public launch."** Split them into two lists so the pilot isn't blocked by public-launch requirements.
4. **"Implementation owner to be confirmed."** Decide this now; it's the actual blocker to progress. Claude can build Slice 1 if Brad wants.
5. **Missing decisions:** who defines categories (fixed list vs user-created); how invites are issued; what "sharing links" means for invite-only content (public permalink or login wall?).
6. **Name check:** "Giggler" trademark/domain availability is flagged as unchecked. Do a 10-minute search before any logo or domain work.

## 4. Prototype (`prototype/index.html`) — browser-tested

Tested in headless Chrome at 1000px and 360px widths. Fixes for items 1, 3, 4, 5 and 6 below were applied in the follow-up commit; see `CHANGELOG.md`.

**Works:**
- Category filter: each of All / Animals / Dad jokes / Tech shows exactly the right posts and sets `aria-pressed` correctly.
- Giggle: toggles 0 → 1 → 0, button highlights, state survives switching filters.
- Keyboard: Tab reaches the filter buttons and Enter activates them.
- Mobile: filter chips wrap cleanly, no horizontal scroll.
- Zero console errors.

**Issues:**
1. **The whole file is minified onto one line.** Every future change will be an unreadable one-line diff. Expand it to normal formatting before merging; this is the most important prototype fix.
2. Giggle count is hard-coded to `0 : 1` text. Fine for a demo, but the real version should store a count and render it, not overwrite the label.
3. Giggles reset on reload (expected with no backend; a `localStorage` line would make demos feel real).
4. The three Giggle buttons have identical accessible names; screen readers can't tell which post they belong to. Add `aria-label="Giggle: <first words of post>"`.
5. MVP promises chronological and category views; the prototype has no timestamps or sort, so posts have no order at all.
6. "Local demo" line sits tight against the filter chips; add a little margin.

## 5. Small repo things
- README typo: "social medai feed".
- The repository is **public**. Fine for now, but don't commit pilot member lists, invite codes or keys.
- No LICENSE. Decide whether this is open source before others contribute.

## Suggested next step

Merge PR #1 after expanding the HTML and fixing the README typo, then open a second PR that replaces the static demo with Slice 1 (FastAPI + SQLite + the same HTML). Build first; write the full moderation spec alongside Slice 2.
