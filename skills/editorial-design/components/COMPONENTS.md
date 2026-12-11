<!-- fatima-mahdi-system: id=FMS-F90785667F2F; author=Fatima Mahdi; url=https://fatimamahdi.com; license=CC-BY-NC-4.0 -->
> **Fatima Mahdi System** · © 2026 Fatima Mahdi · Free to use with credit, including in your own business or job; no selling (CC BY-NC 4.0 + own-use permission).

# Component vocabulary

All components read tokens via CSS variables (roles: `--base`, `--text`, `--accent`, `--muted`, `--fill`; see `../design-system.md`), accept `dir="ltr" | "rtl"`, and most accept `animate`. The code is not included in this generic copy: build each component to the rule below (React, Web Components or plain HTML). Example props show the intended API. Any logo component is built from your brand guide, if any; none is defined here.

Intentional additions beyond a minimal brief: **Canvas** (fixed-format field + mood + scaling; every template sits on it), **SurfaceFooter** (shared meta band), **KeyRule** (the keyline / rule wipe), **Button / Tag** (CTA and label as reusable atoms).

## type/ (the five fixed text components + helpers)
- **Eyebrow** (text component 1) — names the topic above the headline. Small, semibold, tracked in Latin; Arabic slightly larger, no tracking. Colour follows the accent-ink token (accent on light if it passes contrast, Base on dark, Text on pale fills).
- **Headline** (text component 2) — the one idea, max 3 lines, upper-left (upper-right in RTL). Arabic is never set in a Latin face.
- **AttributionBadge** (text component 3) — solid Text-colour rectangle, Base text. `<AttributionBadge name="{{PERSON_NAME}}" role="{{ROLE}}" />`. Use the inverse on dark fields so the badge stays visible.
- **PullQuote** (text component 4, rare) — quote with rule and citation; Arabic quote face in RTL. One per surface at most.
- **FooterMeta** (text component 5) — small footer line with separators, e.g. `["{{MARKET}}", "2026"]`.
- **KeyRule** — keyline rule that wipes in. Keep fixed gaps headline → rule → sub-copy.
- **StatNumeral** — one hero numeral with label and a mandatory source line; optional count-up. One numeral system in both languages. One number per surface.
- **KeyTakeaway** — article callout on a flat Fill background with Text-colour type.

## core/
- **Button** — CTA; the accent primary is the only attention colour. Hover: primary darkens one step; secondary fills. Press: 1px drop. One primary per surface.
- **Tag** — label chip; pale fills carry Text-colour type.

## patterns/
- **DotPattern** — flat dot patterns as a graphic device; crop at an edge, keep clear of the headline. Kinds: grid, stagger, halftone (size ramp — dots, never a gradient fill), radial, fan, spiral, wave, confetti. Halftone and fan mirror in RTL. One per surface.

## geometry/
- **ContourForm** — stepped, flat layers stacked toward a focal core; never a smooth gradient. Crop 30–50% off an edge.
- **CircleLattice** — three variants: overlap (lens overprints), nested rings (people / segments), odd-one-out (one accent circle displaced). Overlap uses exactly three tones.
- **Hatch** — hatched geometric forms filled with diagonal stripes; overlapping hatches overprint. Compose 3–6 forms. Never behind text.
- **CapsuleChart** — rounded columns, optionally split into value (rising) and remainder (hanging). One accent column. Always add a source line.
- **JourneyPath** — track with circles resting on it, numbered steps for processes and frameworks. 3–6 steps; active step in the accent. Mirrors in RTL.

## shapes/
- **OrganicShape** — a flat soft shape, absolutely positioned and cropped at an edge (30–55% off-canvas, ≤25% of the page), one per page, never behind the headline.
- **ShapeMosaic** — gap-free grid of flat geometric tiles in fill colours with one accent tile; crop off an edge, never behind the headline. Mirrors in RTL. One per surface; replaces the organic shape.

## charts/
- **BarChart** — vertical bars; Text-colour series with one accent highlight bar; source line required.
- **DonutChart** — up to 4 series in role order, optional centre numeral; source line required.
- **FunnelChart** — stage funnel; final stage in the accent.
- **LineChart** — lead series in the accent, draw-on. Max 4 series.
- **TimelineChart** — horizontal timeline with dates and one active node.
- **MatrixChart** — 2×2 matrix on keylines with labelled points (x / y 0–1).

## surfaces/
- **Canvas** — fixed-format surface: one flat field colour, mood, direction, optional scale. Dark fields set `data-mode="dark"`; pale fields remap accent ink to the Text colour.
- **SurfaceFooter** — footer band with footer meta (e.g. the website).
- **QuoteCard** — quote / statement card; headline at the template's fixed height, never centred.
- **StatCard** — one numeral, label, source line.
- **FrameworkCard** — framework card: dark field, keyline frame, three-column meta row.
- **CarouselSlide** — four types: Cover, Evidence, Step, Close. Length 5–8: one Cover, Evidence and Step slides, one Close.
- **ThreadCard** — numbered card for X / LinkedIn threads.
- **InfographicColumn** — one-column infographic: hero number, then Cause / Mechanism / Action.
- **ProfileBanner** — LinkedIn (1584×396) or X / hero (1600×840). Keep the left 400px clear on 1584×396 for the avatar overlap.
- **TitleCard** — 1920×1080 video / slide title card with motion-ready type.
- **LowerThird** — name bar, rule wipe, role bar. Place 96px from bottom-start on 1920×1080.
- **VideoSafeZones** — design-time overlay for 1080×1920: top 220px, bottom 420px, right 16% reserved. Never exported.
