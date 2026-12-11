# CMS hazards: repository sync, backups, local runs

Fatima Mahdi System · © 2026 Fatima Mahdi · CC BY-NC 4.0.

## Repository sync churned the live library (a real incident)
A local preview copy of a release, including the CMS config file, still held the live repository-sync settings (token, owner, repo, automatic sync on). One test save ran the CMS backup routine, which queued a sync, pushed commits to the private repository, the live site's webhook applied them, and the live content library was re-created under new ids (originals removed). The owner restored a clean backup and turned automatic sync off.

Rules:
- Before running server code against any CMS copy, blank the sync settings (token, owner, repo empty, automatic sync off).
- Prefer test harnesses that never call the CMS backup or sync routines.
- Treat two-way repository sync as unsafe until its apply step stops rewriting content ids. Do not turn automatic commits back on without the owner's decision.
- Direct writes to the live CMS data folder must not be attempted; restores and settings changes are the owner's clicks in the CMS.

## Why CMS saves "hang"
If every save queues a sync (many seconds of external API calls) in the request's shutdown handler, shared hosting may not detach it, so the page hangs until the server gives up. With automatic sync off, saves return instantly. If the owner reports a crash on save, check this setting first.

## Restores
- A CMS restore rewrites CMS-owned page HTML from the snapshot. Any such page uploaded after the snapshot date must be re-uploaded afterwards.
- "Rebuild all pages" may re-render only some blocks (for example library and case blocks); others (for example testimonials) may re-render only on their own save. Know which.
- Native `confirm()` dialogs freeze a browser tab under automation; if driving a restore, submit the form from script with `window.confirm` overridden, and only when the owner asked for that restore.

## Running the CMS locally
- Use a local built-in server against the release folder. Local-only setup shortcuts must never run on real hosting.
- Browser cookies are shared across localhost ports; an old admin session can carry over.
- The sanitiser strips scripts, inline handlers, external fonts and trackers from saved HTML.

## Data files (never public, never uploaded after launch)
Content library, config (password hash, settings, sync), subscribers, analytics stats, audit results, backups.
