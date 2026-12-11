<!-- fatima-mahdi-system: id=FMS-F90785667F2F; author=Fatima Mahdi; url=https://fatimamahdi.com; license=CC-BY-NC-4.0 -->
> **Fatima Mahdi System** · © 2026 Fatima Mahdi · Free to use with credit, including in your own business or job; no selling (CC BY-NC 4.0 + own-use permission).

# Editorial design system — method

An editorial layout method for **{{COMPANY}}** ({{INDUSTRY}}, {{MARKET}}). Bilingual-ready ({{LANGUAGES}}), light and dark moods, used across social, editorial, infographic and motion. It carries no visual identity of its own.

Optional: `{{BRAND_GUIDELINES}}` — your brand guide, if any. Colours, fonts, logo and imagery rules come from it. Without one, build in neutral greys with a single accent and system fonts, and say so.

## Colour by role (values from your guide)

Work in roles, not colour names. A typical editorial set:

| Role | Use | Rule |
|---|---|---|
| Base | Page / paper | Most of the surface |
| Text | Headlines, body, keylines | Must pass contrast on Base |
| Accent | CTA, active state, key number | The only attention colour; used sparingly |
| Muted | Secondary text, dark depth field | Must still pass contrast where it carries text |
| Fill | Soft background shapes and callouts | Fill only, never text |

Semantic mapping (light mood, the default): background = Base; text = Text; muted text = Muted; accent = Accent; on-accent = Base. Dark mood: background = Text colour, text = Base; small accent text often fails contrast on dark — switch it to Base. Chart series (max 4): Text, Accent, Muted, Fill.

## Index (what a full build contains)
- Entry stylesheet importing token files: fonts, colours, typography, spacing, motion, base.
- Guidelines: foundation cards for colours, type and spacing, a do / don't board and the 12-point checklist.
- Components (see `components/COMPONENTS.md`).
- UI kits: social-styles gallery, social studio, editorial (article + newsletter), motion (title card, lower third, vertical safe zones).
- Templates: quote card, stat card, carousel, motion title card.

---

## Content fundamentals
- **Voice:** decide first person ("I") or company voice ("we") and keep it; address the reader as "you".
- **Tone:** declarative, specific, unhurried. Short complete sentences. No hype words, no exclamation-heavy copy.
- **Shape:** one idea per surface. Headlines are statements, often two short sentences in tension (pattern: "[What people see]. [What actually drives it]."). Add lines from {{INDUSTRY}}: {{EXAMPLES}}.
- **Evidence:** one number per surface, always with a source line, e.g. *"[number] [unit] [what it measures]." — Source: [record], [date].* Names withheld where agreed.
- **Casing:** sentence case for headlines and body. UPPERCASE only for eyebrows, footer meta and button labels (tracked; never letter-space Arabic).
- **Bilingual:** Arabic is written, not translated; the English is support and never longer than the Arabic. One script per line. Pick one numeral system and keep it in both languages.
- **CTAs:** plain verbs — "Book a call", "Read the full case".

## Visual foundations
- **Colour proportion:** roughly half or more Base + Text; the accent small (a single CTA or number); fills for shapes and callouts only. Do not add, tint or blend colours beyond what your guide allows.
- **Contrast:** every text/fill pairing passes WCAG AA (4.5:1 body, 3:1 large text and UI). Pale fills carry Text-colour type. Never fill-colour text.
- **Moods:** Light = Base background, Text structure, Accent action. Dark = Text-colour background, Base type. Recompose, don't invert. Set with `data-mode="dark"`.
- **Type hierarchy:** a sans for UI, body and card headlines; optionally a serif for article H1, pull quotes and hero numerals; an Arabic face with real weights. Use a fixed scale, e.g. on 1080×1350: 96 · 64 · 44 · 32 · 24 · 18, eyebrow 16. Arabic leading about +15%, never letter-spaced. Font families from your guide, or system stacks.
- **Backgrounds:** one flat field per surface. Gradients, photography and texture only if your guide allows them.
- **Graphic devices (menu):** one lead device per surface, cropped off an edge, never crossing the headline — a soft organic shape, a tile mosaic, a dot pattern (radial, halftone, wave, grid), a contour form (stepped flat layers), a circle lattice (overlap, nested rings, odd-one-out), hatched forms, a capsule chart, or a journey path for steps. Choose by job (selector below).
- **Layout:** 12 columns with a fixed gutter (e.g. 20px), consistent side and top margins, a footer band and a protected zone. Headline starts upper-start, not centred, at a fixed height you keep across templates. Spacing in multiples of 4.
- **Corners, borders, cards:** pick one radius and one keyline weight and keep them. Cards are flat fields or keyline frames; avoid stacked effects (shadow + blur + transparency).
- **Motion:** type arrives first, one move at a time, short stagger (~120ms). Typical: eyebrow fade ~300ms, headline rise ~560ms, rule wipe ~420ms, count-up ~900ms, chart draw-on ~1200ms; ease-out curves; hard cuts. No bounce, elastic, rotation, parallax or particles. Respect `prefers-reduced-motion`.
- **Hover / press:** primary darkens one step; secondary fills; ghost links move the underline. Press = 1px drop.
- **Imagery:** real and permitted only; never imply a stock or generated image is real.

## Iconography
- Icons are optional. If used: one set, one stroke weight, one size grid; meaning still carried by words.
- Logo placement, colourways, minimum sizes and clear space come from your brand guide, if any. A mark with a facing direction mirrors in Arabic layouts.

## Fonts
Load font families from a font service or self-host licensed files, or use system stacks. Arabic and Latin are never mixed on one line.

## Job → style selector

| Job | What the post must do | Lead device |
|---|---|---|
| Attention | Stop the scroll with one point of view | Contour · Odd one out · Mosaic |
| Explain | Show how a system or mechanism works | Overlap lattice |
| Proof | One sourced number or one chart | Capsule chart · Contour stat · Radial dots |
| Process | Steps people save and return to | Journey path |
| Story | People, teams, lived experience | Nested circles · Dot disperse |
| Announce | Issues, keynotes, events | Hatch cover · Tracked frame |

Use one lead device per surface.

## Do / don't
- Do: one idea, one flat field, headline upper-start. Don't: a centred headline over a busy background.
- Do: the accent on the one number that matters. Don't: the accent on every heading.
- Do: text-colour type on pale fills. Don't: fill colours used as text.
- Do: a number with its source line. Don't: three unsourced numbers on one card.

## 12-point checklist
01. One idea on the surface.
02. One background field.
03. Accent colour only on the CTA, active state or key number.
04. Every text/fill pairing passes WCAG AA.
05. Headline ≤ 3 lines, upper-start, at the template's fixed height.
06. Right font per script; one script per line; one numeral system.
07. One number, and it carries a source line.
08. Logo (if any) per your brand guide: colourway, facing, minimum size, clear space.
09. One lead device, clear of the headline.
10. Text inside the platform's safe area.
11. Legible at 15% scale on a phone.
12. No hype, no unsupported claims; file named to convention.

## File naming
`{{FILE_PREFIX}}_<topic>_<format>_<slug>_<YYMMDD>_v<n>.png` — e.g. `{{FILE_PREFIX}}_proof_1080x1350_<slug>_<date>_v2.png`. Topic ids lowercase; slug lowercase, hyphenated; date YYMMDD; the version increments, never "final".

## UI kits (what to build)
- **Social-styles gallery:** sample posts built only from system components, each with its job (Attention, Explain, Proof, Process, Story, Announce), format, three usage rules and one thing to avoid. An EN / AR toggle recomposes every sample RTL (forms, journey and lattice mirror). Sample data is marked as placeholder and replaced with sourced figures before publishing.
- **Social studio:** composes the surfaces (quote, stat, framework, carousel, thread, infographic, profile banner). Pick template × field × dominant language; the preview recomposes (alignment flips). Carousel: 6 slides (Cover → Evidence ×2 → Step ×2 → Close). Export names follow the file-naming rule.
- **Editorial:** article page — single reading column capped at 65ch (Latin) / 55ch (Arabic), the 6 central columns of the 12-col grid on desktop, full width on mobile; lede, one pull quote, an H2, a data figure (bar chart with source), a key-takeaway callout, footer. Newsletter — 600px, header band, one idea, one sourced number, exactly one accent CTA. The EN / AR toggle recomposes RTL.
- **Motion:** title card 16:9 (eyebrow → headline → rule → sub-copy, once); lower third over a placeholder footage field; vertical 9:16 at 1080×1920 with safe zones (top 220, bottom 420, right 16%). Export 30fps, H.264.
