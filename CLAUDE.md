# OpenClienting.org

Open-source venture clienting knowledge base. See [Design.md](Design.md) for full spec (i18n below supersedes Design.md's English-only MVP note).

## Commands

- `npm run lint` · `npm test` · `npm run test:db`
- `npm run check:i18n` — flags hardcoded UI strings (`-- --strict` to fail)
- `node scripts/translate-messages.mjs` — gap-fill locales after editing `src/messages/en.json` (reminded by `.claude/settings.json` hook)

## Invariants

- **i18n:** `[locale]/` via `next-intl` (`src/messages/*.json`, 31 locales) — do not hardcode user-facing strings.
- **Security:** RLS on all tables; never bypass in app code. Anonymity hides author/org publicly, but real attribution is always stored server-side.
- **Rendering:** Server Components by default; `"use client"` only when needed.
- **Domain:** Tag-based moderator-managed taxonomy (no hardcoded enums); lifecycle `submitted → in_review → published | rejected` (+ optional `draft` for problems/solutions); unique-constrained `votes` with cached counts; JSON patch diffs for suggested edits; audited live author edits (`edit_history` / `content_revisions`); verified-org active membership required for moderated success reports.
