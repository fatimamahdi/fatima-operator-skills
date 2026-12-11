# CMS API — content changes

Fatima Mahdi System · © 2026 Fatima Mahdi · CC BY-NC 4.0.

If a content skill exists (`{{CONTENT_SKILL}}`), it owns this conversation (draft, show, ask before any write); use this file as the technical reference. CMS pages are `{{CMS_PAGES}}` and pages created with the CMS; code-built pages are release files (see release-and-deploy.md).

Endpoint: `{{CMS_API_ENDPOINT}}`. Token in `{{CMS_TOKEN_ENV}}` (created in the CMS admin). Never print or commit the token. A good API returns `{"ok":true,"result":…}` or `{"ok":false,"error":"…"}`, and lists every operation with its input schema when called without one; read that list first.

```bash
# read
curl -s -H "Authorization: Bearer $CMS_TOKEN" "<endpoint>?op=list_pages"
# write (long HTML: put the JSON in a file and use -d @body.json)
curl -s -X POST -H "Authorization: Bearer $CMS_TOKEN" -H "Content-Type: application/json" \
  -d '{"op":"replace_text","input":{"page_id":"<page>","find":"old","replace":"new"}}' "<endpoint>"
```

Space API calls a second or two apart; the same edge rate limit applies to the API as to pages (see live-site-care.md).

## Workflow
1. List pages → get the page outline (sections with index, id, heading, preview, hidden) → get the one section you will change.
2. Smallest change that works: replace text for wording; update or insert a section for structure; update SEO for title/description.
3. Verify with one read of the section (or one fetch of the live page).
4. Report the page URL; mention that CMS backups can undo it.
Ask before deleting a page or section, restoring a backup, or rewriting more than one section, unless the request was exactly that.

## Typical operation set (adapt the names to your CMS)
Read: list pages, get page, get section, get menus, get links, list library, get library item, list media, site audit, list backups.
Write: update section, insert section (after index; -1 = top), section action (delete | up | down | hide | show), replace text, create page (title, language, template), update page SEO, delete page (homepages protected), set menu (language, location, items), set links, save library item (type, language, title, summary, body), delete library item, upload image, publish (rebuild library pages, sitemap, `llms.txt`, tracking; notify search engines), restore backup.

Expect saved HTML to be sanitised (scripts, event handlers, external fonts and trackers removed). Manage menus only through the menu operations, never by editing header HTML.

## HTML vocabulary (keep the design)
Write down your site's reusable classes once and reuse them: section wrapper and tinted band, reading-width container, heading block (eyebrow, h2, intro), card grid, primary and secondary buttons, CTA band with `{{PRIMARY_CTA}}`, figure with width/height and lazy loading, two columns, FAQ (`<details>`/`<summary>`). One `<h1>` per page (first section); h2 for sections, h3 in cards. External links open in a new tab.

## Writing for search and AI assistants
Answer-first opening sentence per page and section; name the market (`{{MARKET}}`), the buyer and the outcome. Meta description 70–160 characters; title under 60 characters before the site-name suffix. Library items: 120–300 character summary, 3–5 takeaways, 2+ FAQ pairs (lines "Q:"/"A:", Arabic "س:"/"ج:"), update the "Last updated" date.

## Voice and guardrails
`{{COPY_RULES}}`. Second-language pages are separate (RTL for Arabic): write natural copy in that language, not a literal translation. Keep any client or employer anonymity rules the owner has set. Primary CTA is `{{PRIMARY_CTA}}`.
