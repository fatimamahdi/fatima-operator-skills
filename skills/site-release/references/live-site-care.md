# Live-site care: rate limit, cache, verification

Fatima Mahdi System · © 2026 Fatima Mahdi · CC BY-NC 4.0.

## The 429 incident (a real incident)
About 40 verification requests in a few seconds (command-line loops plus browser checks) made the site return HTTP 429 with an empty body to every visitor for about 25 minutes. Response headers showed the host's edge cache had cached the throttle response, and because a CDN proxied all traffic to the host, all visitors looked like one client.

## Rules
- Check the live site with at most a few requests, spaced several seconds apart. Prefer auditing the local release copy, which equals live after upload.
- Never loop requests over pages. Never run a crawler, Lighthouse batch or link checker against the live domain. Run audits against the local preview.
- CMS API calls count too; space them.
- Judge by the network list, not the console: a browser pane can keep old 429 errors from a previous load.

## Recovery
1. Stop all requests.
2. In the hosting panel (`{{HOSTING}}`) or CDN (`{{CDN}}`), flush the cache (usually clears within seconds).
3. One light check (a single status request or one page load). Tell the owner what happened.

## Allowed single checks
One GET of the homepage, grepping the CSS/JS `?v=` values, tells you which release is live (HEAD cannot). One status-only request. One page load in the browser. Space any further request by several seconds and keep the total under five.

## Verifying a deploy
Hash-compare through the file manager's raw-file view with caching disabled; one public page load afterwards is enough. The `?v=` value in the live homepage tells you which release is live.
