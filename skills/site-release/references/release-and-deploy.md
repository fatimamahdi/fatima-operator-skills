# Release folders and deployment

Fatima Mahdi System · © 2026 Fatima Mahdi · CC BY-NC 4.0.

## Layout of a release folder (`{{RELEASE_NAME_PATTERN}}`)
Write your own map once and keep it here. A typical bilingual static site with a flat-file CMS has: the two homepages (primary language and `/{{SECOND_LANG_PATH}}/`), code-built pages in both languages, `css/` (main stylesheet with tokens, component stylesheet), `js/` (behaviour scripts), `assets/`, the CMS admin folder (bootstrap with a version constant, page, library, testimonial and integration renderers, a `data/` folder), an `api/` folder (CMS API, form endpoints, tracking), generated library pages in both languages, a media folder, `sitemap.xml`, `robots.txt`, `llms.txt`, `llms-full.txt`, the release summary and the version history.

CMS-managed blocks in CMS-owned pages sit between start/end markers (`{{CMS_MARKERS}}`). Never remove them. Know which blocks the CMS re-renders on "Rebuild all pages" and which only on their own save.

Where styles live: tokens and the homepage layout in the main stylesheet; cards, carousels, library items, FAQ and page components in the component stylesheet. Grep for the class before editing.

Design tokens: read `:root` in the main stylesheet (colours and fonts as the site already defines them, with a right-to-left font for Arabic; never invent new ones — check `{{BRAND_GUIDELINES}}` if you have one). Guard motion with `prefers-reduced-motion`.

## Page drift
CMS writes re-serialise CMS-owned pages, so the live files differ from the last release copy after any CMS edit. Before a release that touches such a page, fetch the live file once (one GET each, or through the file manager's raw view) into the folder and diff; apply only the asked changes on top of live.

## Cutting a release
0. Decide the folder per SKILL.md section 1 (new copy only if the newest folder was uploaded).
1. Copy the newest folder to the next version name (quote paths that contain spaces).
2. Blank the repository-sync settings in the copy's CMS config before any server code runs against it.
3. Edit. When markup produced by a CMS renderer changes (cards, testimonials, library cards, footers in library templates), change the renderer too.
4. Bump `?v=` cache-busters everywhere the file is referenced (grep across HTML and templates, excluding generated library pages). Leave generated pages alone; the CMS rebuild refreshes them. Bump the CMS version constant when any admin file changes.
5. Preview: add a local server entry to your preview config (built-in server on `127.0.0.1:<port>` with the folder as document root). Read the config first and pick a port not already used; browser panes cache assets hard, so a fresh port per release helps. Check mobile (375) and desktop, both languages, console errors, overflow.
6. Release summary: header line with date and upload status, WHAT CHANGED, FILES TO UPLOAD (count), cache-busters, NOT DONE / NOTES. Append to the version history.
7. Optionally zip the upload set next to the releases folder.

## Deploying (shared hosting, no FTP/SSH)
Route that works: hosting panel → the site → file manager → open the site's files (`{{FILE_MANAGER}}`, often a new tab with a session id). With a browser automation tool:
1. Create a backup folder `/backup-<live>-before-<new>/` outside the web root and copy the files you will replace into it.
2. Navigate to the target folder in the web root, upload into the file manager's file input, confirm "replace". Upload dependencies first and the CMS bootstrap / server config file last.
3. Verify each file's hash through the file manager's raw-file view with caching disabled, comparing against the local file. Do not verify by loading public pages repeatedly.
4. Sessions can expire within minutes. A permissions error mid-upload usually means the session died: reopen from the panel (new session) and re-check hashes before assuming a replace landed.
5. Never upload the CMS data folder, user uploads, the media library, or generated library pages. Never upload local tooling, deployment scratch, token, brand or content folders.
6. After uploads that include admin files: the owner signs in to the CMS once (the rebuild regenerates library pages, tracking blocks, sitemap, `llms.txt`). After tracking changes: mark the owner's own browsers as internal traffic and activate the analytics internal-traffic filter.
7. Update the release summary header to "UPLOADED <date> (backup: /backup-…/)".

If the host offers an official integration or API for its file manager, it may need fresh authorisation in each session. Never extract session tokens from the browser to script around the official route.

## Local-only tooling
Seed scripts and deployment scratch folders from older builds are not part of releases.
