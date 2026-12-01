# Homelab Dashboard — notes for resuming work

Leptos (CSR/WASM) frontend + Axum backend, single crate with two `[[bin]]`
targets (`homelab-dashboard` = wasm frontend, `server` = Axum). `trunk build`
builds the frontend into `dist/`; the server binary serves `dist/` as a
static fallback alongside its API routes. See `README.md` for the two dev
commands (`trunk build`, `doppler run -- cargo run --bin server`). The
backend must be restarted after backend code changes; the frontend just
needs a `trunk build` (server serves `dist/` live, no restart needed).

Doppler is already configured for this directory (`project homelab`,
`config prd`) — `doppler run -- ...` just works, no extra setup.

## Public SLO status page

Anonymous visitors to `/` now get a public status page instead of the
login screen. Goal: show 28-day SLO + live health for a curated set of
Gatus checks, without authentication, while everything else stays behind
the existing `require_login` middleware untouched.

**Frontend**: `src/frontend/app.rs` renders `PublicStatusPage`
(`src/frontend/pages/public_status.rs`) for `AuthState::Anonymous` instead
of `LoginPage`. This is the only place the login button lived, so hiding
it was just this one swap — `LoginPage` and `/auth/login` still exist and
work, there's just no UI path to them anymore. **That's an open item**:
the user explicitly deferred deciding how to get back to login once the
button is hidden — don't assume a solution, ask.

**Backend routes** (all ungated, added alongside `/auth/*` in
`src/server/mod.rs`, *not* inside the `require_login`-wrapped
`api_routes` sub-router):
- `GET /api/me` — pre-existing handler, just moved out of the gated
  group. Already returned `Json(None)` gracefully for no session.
- `GET /api/public/slo-status` — 28-day headline % + 28-entry daily RAG
  grid per check. Cache refreshes every 5 min (`start_gatus_slo_polling`
  in `src/server/cache.rs`, bespoke loop, not the generic 30s one, since
  a 28-day range query every 30s would be wasteful).
- `GET /api/public/live-status` — Healthy/Unstable/Down per check.
  Cache refreshes every 30s via the generic `start_polling`.

**Which checks get surfaced**: driven entirely by Gatus config now, not
a const list in this repo. `fetch_slo_public_checks` in
`src/server/metrics.rs` queries
`gatus_results_endpoint_success{slo_public="true"}` to get the live set
of keys, plus whatever `slo_name`/`slo_desc`/`slo_url` labels each check
carries. `homelab_slo_28d`/`homelab_slo_1h` don't carry `slo_*` labels
themselves, so this lookup against a raw metric always has to happen
before the recording-rule queries can be regex-filtered down to the
public set — don't try to query `slo_public` directly off the recording
rules, it isn't there.

- `slo_name` overrides the panel title (falls back to the Gatus `name`
  label if absent).
- `slo_desc` renders as a subheading under the title.
- `slo_url` renders as a third line, a plain clickable link, rendered
  and linked to exactly as given — no `https://` is prepended in code
  anymore (it was, briefly; dropped once the user started putting the
  scheme directly in the Gatus label). If a check's `slo_url` is set
  without a scheme, the link will be relative and broken — that's a
  source-data problem to fix in Gatus config, not something to
  work around here.
- Panels sort alphabetically by display `name` (`SloCheckStatus.name`,
  post-`slo_name`-override), not by the raw Gatus `key`.

To find candidate checks to tag, check Prometheus
(`https://prometheus.nixos.allanshomelab.com`) label values on `group`/
`key`/`name`/`slo_*` for `gatus_results_total`.

**SLO target is three nines (99.9%)**, strict red/green (no amber) on
the headline pill — `SLO_TARGET` in `src/frontend/slo.rs`. Gray boxes
mean no data for that day, not a failure.

**The daily boxes use a different, finer-grained threshold than
`SLO_TARGET`**: green only at a full 100% for that day, amber (`rgb(245,
158, 11)`, `.slo-day-box.warning` in `index.html`) for ≥99% and <100%,
red below 99% (`slo_day_box_class` in `slo.rs`). This is intentionally
not tied to the 99.9% headline target — the day grid is meant to show
partial-outage days distinctly from full-outage days, which the
headline's binary pass/fail doesn't need to do.

**Live state logic** (`fetch_gatus_live_status` in `metrics.rs`): `Down`
if `gatus_results_endpoint_success` is 0 right now; `Unstable` if
currently passing but `homelab_slo_1h < 1.0` (a miss within the last
hour); else `Healthy`. Down always overrides Unstable.

**Headline 28-day number reuses the existing `homelab_slo_28d` recording
rule directly** (instant query) rather than re-deriving the same
`increase()` math ourselves — do the same for any future headline-style
number if an equivalent recording rule already exists (there's also
`homelab_slo_1h` and `homelab_slo_7d` sitting next to it, unused so far
beyond the live-state check).

### PromQL gotcha — read before adding any new regex-filtered query

Gatus check `key`s contain parens (`sites-(allan's-home-lab)_checkmk`).
A regex-escaped key (`sites-\(allan's-home-lab\)_checkmk`) gets rejected
by Prometheus with `unknown escape sequence` — **PromQL string literals
do their own backslash-unescaping before the regex engine ever sees the
pattern**, so a single `\(` is invalid at the query-parsing stage. You
have to double the backslash (`\\(`) so PromQL unescapes it down to the
`\(` the regex engine actually needs. This is handled by
`escape_regex_literal` + `escape_promql_string_literal` (apply both, in
that order) via the `gatus_slo_key_regex(keys)` helper in `metrics.rs` —
reuse that helper, don't hand-roll a new regex-filtered query without it.

### Data depth caveat

Raw `gatus_results_total` counters only go back to ~2026-10-24 (an
apparent Gatus restart reset them); Prometheus retention was separately
bumped from 14 to 35 days around 2026-11-08. The oldest handful of days in
any 28-day window will show `pct: null` (rendered gray) until enough wall
-clock time passes — not a bug, it self-heals.

### Styling (`index.html`)

- `.public-status-content` / `.slo-check-list` / `.slo-check-row` are all
  `width: fit-content` — the whole card shrink-wraps to the width of the
  28-day box grid (the widest thing in each panel) rather than stretching
  full width. If you add something wider than the day-grid to a row,
  check this still looks right.
- `.slo-check-pills .status-pill` overrides the shared `.status-pill`
  padding/font-size/line-height *just inside this page* (fixed width
  `5rem`, `line-height: 1.4rem` matching `.slo-check-name`) so the
  headline and live pills stay aligned and don't resize with their text.
  Don't edit the base `.status-pill` rule for this — other pages
  (hosts/alerts/certs/tasks) use it too.
- Panel background is a single `color-mix(in srgb, var(--button-bg) 92%,
  var(--text) 8%)` shade (the user tried alternating stripes first and
  didn't like it — don't reintroduce striping without asking).

## Authenticated SLOs page

`Page::Slo` (`/slo`, `src/frontend/pages/slo.rs`) surfaces the same
`slo_public`-tagged checks inside the authenticated shell, as a
`status-table` (Name / Description / URL / Spot Health pill / SLO pill) —
no 28-day day-grid, that's the public page's job. It reuses
`fetch_slo_status`/`fetch_live_status` and the pill helpers straight out
of `src/frontend/slo.rs` and hits the same *ungated* `/api/public/*`
routes directly from the authenticated UI — no new backend route, no
auth check needed, since that data was already meant to be public.

The URL column needed `.status-table .slo-check-link { font-size: inherit;
line-height: inherit; color: inherit; }` in `index.html` — the shared
`.slo-check-link` class (used by the public page's subheading-sized link)
is deliberately smaller/muted there, but inside a `status-table` it
should just look like every other cell. Scope overrides like this to
`.status-table .slo-check-link` rather than editing the base class, same
reasoning as the `.slo-check-pills .status-pill` override above.

Menu item is "SLOs" (plural, for consistency with the other items),
positioned immediately after Overview — both in `SideMenu` and in the
`panels`/`status_lines`/`info_lines` ordering on the Overview page (see
below). The page heading is also "SLOs"; only the summary-panel/table
*column* header stays singular ("SLO") since that's labeling one pill's
value, not the page.

## Shared header/footer across authenticated + public views

The "open item" above is resolved: `AppHeader` (`src/frontend/components/
app_header.rs`) and the new `SiteFooter` (`src/frontend/components/
site_footer.rs`) are now shared by both `AppShell` (authenticated) and
`PublicStatusPage` (anonymous), so the two views stay structurally
aligned instead of diverging.

**`AppHeader`** takes `current_user: Option<User>` — always renders the
header icon + "Allan's Home Lab Dashboard" on the left; right side is
name/email + Logout when `Some`, a Login button (→ `/auth/login`, a
plain `<a>`, no JS) when `None`. This is the way back to `/auth/login`
now that there's no other UI path to it.

**`SiteFooter`** takes `theme_mode`/`set_theme_mode` (always) and an
optional `last_updated: ReadSignal<Option<String>>` (only
`PublicStatusPage` and the authenticated `AppShell` pass one — see
below). Layout is just `justify-content: space-between` between two
children: theme picker on the left, last-updated on the right. There
used to be a third, absolutely-centered "© {year} · Allan's Home Lab"
block in the middle — removed on request; don't reintroduce it without
asking, and don't re-add `position: relative`/`.site-footer-center` to
`.site-footer` for it either, both were deleted along with it.

**The side menu now collapses to an icon-only rail**, resolving the
earlier deferral. `menu_state.rs` (`menu_open_from_storage`/
`save_menu_open`, localStorage key `menu-open`) was recreated — same
shape as the version deleted earlier, default-open if unset. `AppShell`
owns the `(menu_open, set_menu_open)` signal and passes it to `SideMenu`,
which toggles an `open`/`closed` class on `.side-menu` (CSS `width`
transition, `16rem` ↔ `3.75rem`); collapsed state hides `.menu-item-label`
and centers the icon via `.side-menu.closed .menu-item`. A button at the
bottom of the nav (not in the footer — that's just the theme picker)
flips it; its icon is a little "panel" glyph (`.menu-toggle-rail`, a
`<rect>` that's `fill: currentColor` when open, hollow when closed) —
not a rotating chevron, which read as too plain for the user's taste.

Each `MenuItem` now takes an `icon: MenuIcon` prop
(`src/frontend/components/menu_icons.rs` — one inline-SVG variant per
page, same `stroke="currentColor"` convention as the theme icons and the
toggle glyph above) and renders it **to the right** of the label, not the
left — deliberate choice, asked for explicitly. `MenuIcon::view(self)`
returns `AnyView` (each match arm calls `.into_any()`) since the SVGs
differ structurally per page; add new pages by adding a variant there and
passing it at the `SideMenu` call site, there's no fallback/default icon.
`MenuIcon::Slo` went through one revision: a gauge/crosshair (thin arc +
tick marks, only filling the top half of the 24×24 box) read as visually
smaller/lighter than the other icons next to it — replaced with a
stopwatch (full `r="8"` circle + crown + hand), which matches the other
icons' weight since it's a filled-looking silhouette like the bell/shield
rather than a sparse line drawing.

**The active-item indicator is a flush-left vertical bar, not a
background fill.** First attempt kept the old `border-left` directly on
`.menu-item`, but once `.menu-item` became an inset pill (see below) that
border inherited the pill's `border-radius` and curved into a
bracket/brace shape at the corners — looked wrong. Fixed by dropping
`border-left` entirely and using `.menu-item.active::before`: an
absolutely-positioned `3px` bar at `left: calc(-0.5rem + 2px)` (relative
to the pill, positioned `relative`), which lands flush against the
sidebar's real edge with a small 2px gap, independent of the pill's own
rounded corners. The active item also lost its resting background fill
entirely (only the bar + bold text now) — `:hover` still shows the
normal `--hover-bg` whether or not the item is active; there's no
separate `--active-hover-bg` treatment anymore, that read as too heavy.

`.menu-item` itself shrank from a full-bleed block to a smaller inset
pill — `margin: 0 0.5rem`, `width: calc(100% - 1rem)`, tighter padding
(`0.4rem 0.55rem`), `font-size: 0.9rem`, `border-radius: 0.375rem` down
from `0.5rem`. The original full-size hover/active block was judged "too
big/obtrusive" — if asked to touch menu-item sizing again, this is
already the "more subtle" pass, don't assume it needs shrinking further
without asking.

**Theme picker moved from the sidebar into `SiteFooter`** (it used to
live at the bottom of `SideMenu`, authenticated-only). It's icon-based
now (`ThemeSelector`, inline SVG sun/moon/monitor, `stroke="currentColor"`)
rather than the original "AUTO/LIGHT/DARK" text buttons — deliberately
subtle: no border, `--muted-text` by default, `--hover-bg`/`--active-bg`
only on hover/active. Theme application itself didn't change — `main.rs`
already calls `apply_theme_mode(theme_mode_from_storage())` before mount
regardless of auth state, so system-default + localStorage persistence
was already correct; this only changed where the *control* lives.

**`last_updated` for the authenticated shell lives only in `AppShell` +
`SiteFooter` now** — `AppShell` owns `(last_updated, set_last_updated)`;
only the *setter* gets threaded down through `CurrentPage` →
`OverviewPage` → `OverviewDashboard` (every fetch loop there calls
`set_last_updated.set(...)` to keep the footer's timestamp current), the
getter never leaves `AppShell` since nothing downstream reads it anymore.
`OverviewInfoCard` used to print its own "Last updated ..." line from
that same getter — removed on request since it was redundant with the
footer right next to it; `OverviewInfoCard` no longer takes a
`last_updated` prop at all. Other pages don't have an equivalent concept
yet, so the footer's last-updated slot is simply empty there.

## SLO integration on the authenticated Overview page

`src/frontend/slo.rs` grew three more helpers alongside the pill/day-box
ones, all consumed by `OverviewDashboard` (which fetches
`fetch_slo_status` on the same 60s cadence as the public/SLOs pages, plus
a `slo_loaded` flag folded into the page's overall loading checks):

- `slo_status_lines` — conditional, only non-empty when at least one
  check is below `SLO_TARGET`: `"{n} SLO(s) are below 99.9%."` Feeds the
  **Status** card, inserted *first*, ahead of alerts/hosts/etc.
- `slo_info_lines` — unconditional, always `"{n} SLOs are being
  tracked."` (a plain count, not a met/unmet judgment — that's the Status
  card's job). Feeds the **Information** card, also inserted first.
- `slo_summary_panel` — returns a `SummaryPanelData` for the 2×3(+1)
  summary grid, same shape as `host_summary_panel`/`alert_summary_panel`
  etc.: up to two lines, "SLOs not meeting target" (red) before "SLOs
  meeting target" (green), each only present when its count is non-zero.
  Inserted first in the `panels` vec in `overview_dashboard.rs`, ahead of
  Alerts.

**History worth knowing before re-litigating**: the first attempt at
visualizing this was a full-width card below Status/Information, with
one small bordered chip per check (name + both pills) in a flex-wrap row
spanning the whole page width. User called it "terrible" — scrapped
entirely (component deleted, no trace left). The `slo_summary_panel`
approach above — just another tile in the existing 2×3 summary grid,
consistent with every other data source — is what replaced it. Don't
resurrect the full-width-row idea without being asked.

**Summary grid panels now have a `min-height`** (`.summary-panel {
min-height: 11.85rem; }` in `index.html`). Adding the SLOs panel pushed
the grid from 6 panels (exactly 2 full rows of 3) to 7, so the last panel
sits alone in a 3rd row. CSS Grid's `align-items: stretch` only matches
height *within a row*, so an orphaned single item has no sibling to
stretch against and renders at its own (shorter) natural height instead
of matching the rows above — visually it looked short/undersized next to
everything else. The fix is a `min-height` reserving space for 3 lines
(the current max any panel has — see `host_summary_panel`'s down/
unknown/up), computed by measuring a real 1-line and a real 2-line panel
in the browser and extrapolating, not guessed from font metrics. If a
panel ever needs a 4th line, bump this value — don't try to fix the
*other* direction (centering/stretching the lone orphan panel instead);
that was tried first (`grid-column: 1 / -1` + a centered max-width) and
looked worse than natural grid flow, because it broke the lone panel's
column alignment with whatever sits above it in a full row (the user
specifically wanted the last panel lined up **underneath** the panel in
the same column, not centered independently).

### Header icon assets — three separate SVGs, don't conflate them

- `favicon.svg` — browser tab icon. Kept as a separate file from the
  header icons (not referenced by `AppHeader`) so each could be iterated
  on independently during design, but as of the current design it's
  intentionally a byte-for-byte copy of `header-icon-dark.svg`. **Don't
  edit it directly** — if the header icon design changes again, ask
  whether the favicon should be re-synced too rather than assuming either
  way.
- `header-icon-dark.svg` / `header-icon-light.svg` — used only inside
  `AppHeader`, swapped via CSS (`.site-header-favicon-dark` /
  `.site-header-favicon-light`, toggled by the same `html[data-theme=...]`
  / `prefers-color-scheme` selector pattern the color vars use at the top
  of `index.html`). Both `<img>` tags are always in the DOM; CSS
  `display` picks which one shows.
- Current design (landed after a few rounds of iteration — see below):
  a house silhouette (`M16 6 L26 15 V26 H6 V15 Z`, white in the dark
  variant / black in the light variant) with its bottom-right 10×10
  quadrant (`x:16–26, y:16–26`) cut out via an evenodd path, and a green
  `rgb(34,197,94)` 7×7 square dropped into that cutout flush to the
  bottom-right corner, inset 3 units from both inner edges — i.e. the
  green square and the house silhouette never touch, with an even
  transparent gap on both sides. No background rect — fully transparent
  surround, blends into whatever's behind the header.
- History worth knowing before re-litigating: earlier attempts used a
  circular badge overlapping the house (looked like a status dot) —
  dropped because the gap between the cutout circle and the badge circle
  was too thin at render size and read as a stray white/black ring even
  after widening it. A green-door-only version (no cutout at all) was
  also tried and reverted — user wanted the quadrant-cutout + inset
  approach specifically. If asked to revisit the icon again, prefer
  small adjustments to the current geometry over reinventing it.

## Release / versioning (Docker Hub, not GitHub)

There is **no CI config in this repo** (no `.github/workflows`, no
Dockerfile-triggered Docker Hub automated build — its Docker Hub repo
settings show `is_automated: false`). Something external, outside this
repo, watches pushes to `main` on GitHub and rebuilds+pushes the `latest`
tag to Docker Hub under `allanelewis/homelab-dashboard` — observed to
take **about 30 minutes** after a push lands. There is no git-tag
versioning either; `git tag -l` is empty on this repo, it's not the
mechanism in use.

Versioning instead happens **as Docker Hub tags**, applied manually
(by Claude, when asked) after the fact: once the `latest` tag's digest
changes to reflect the new push, pull it, retag it `vYYYY.MM.N`, and
push that tag — e.g. `v2026.11.0` and `v2026.11.1` both point at the
exact digest `latest` had right after their respective merge. The `N` is
a sequence within the month, not a day-of-month. Check existing tags
first (`curl -s
"https://hub.docker.com/v2/repositories/allanelewis/homelab-dashboard/tags?page_size=25&ordering=last_updated"`)
to find the current `latest` digest and the most recent `vYYYY.MM.N` to
know what to increment. `docker` on this machine is already
authenticated to Docker Hub as `allanelewis` — no login step needed.

When asked to "commit, push, and tag" a change: commit + push to GitHub
first, then poll the Docker Hub `latest` tag's digest (it won't change
until the external build finishes, ~30 min later — pace polling to that,
don't hammer it every few seconds) until it differs from the digest
recorded before the push, then `docker pull`/`tag`/`push` the new
version tag.
