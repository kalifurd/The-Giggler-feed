# Giggler — foundation proposal
Life is serious enough. Come have a giggle.

## Product
A web-first comedy-only social feed. No political content (including political memes), hate groups, targeted harassment, rage bait or dangerous pranks. Apply rules consistently regardless of viewpoint. Humor is welcome; cruelty is not. Allow reporting and appeals; human review owns final decisions. No engagement-maximizing ranking, sale of personal data or mandatory real names.

## MVP
Responsive feed with chronological and category views, text/image posts, Giggle reactions, sharing links, reporting, blocking and moderation queue. Video uploads, comments and direct messages deferred until moderation and storage are ready. Start with an invite-only adult pilot; age policy and public launch require review.

## Proposed implementation (not approved)
FastAPI, SQLite for local pilot, plain HTML/CSS/JS; migrate to PostgreSQL and object storage only when necessary. Use established authentication, secure sessions, CSRF protection, authorization checks, rate limits, upload validation and size limits, metadata stripping, backups and deletion/export flows. No public uploads before safety tests. AI may triage reports but must not be sole arbiter. Copyright reporting and appeals required.

## Acceptance gates
Feed ordering deterministic; reaction deduplication; blocked accounts excluded; report queue access restricted; rejected posts never public; upload and authorization abuse tests; accessible keyboard/mobile UI; privacy and moderation review before deployment.

## Collaboration
Axiom proposes design; implementation owner to be confirmed. Branch + PR, no direct main pushes. No hosting purchases, deployment or public signup without Brad's approval. Name and trademark availability not checked.
