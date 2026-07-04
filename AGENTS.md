# PercentPro

Free, fully client-side percentage calculator, monetized via Google AdSense.
This is a **deliberate single-purpose site** — one keyword-matched domain per tool is
the whole SEO strategy. Do NOT add other tools, a multi-tool nav, or links out to
sibling projects (anyconvert, vitalcalc, hueforge, etc). If a second tool idea comes up,
it gets its own standalone project/domain, not a page here.

## What it does

One page (`/`) with three tabs:

1. **X% of Y** — find a portion of a number (e.g. 20% of 150 = 30).
2. **X is what % of Y** — find the ratio between two numbers as a percentage.
3. **Increase / Decrease** — find the percent change between two numbers (From X to Y).

Everything is computed client-side with plain JavaScript as you type — no upload, no
backend, no API key, no per-use cost.

## Stack

- **AstroJS** (static output) + **Tailwind v4** (`@tailwindcss/vite` plugin, imported
  in `src/styles/global.css`)
- Plain TypeScript in a `<script>` block — no calculation dependencies at all. This
  tool needs zero extra packages beyond Astro + Tailwind.
- **@astrojs/sitemap** for `sitemap-index.xml`.
- **Netlify** hosting.

## Design system (mandatory — do not deviate)

Premium cream/gold aesthetic, deliberately NOT the generic white/cyan AI-tool look:

- Background: `#FAF6EC` (warm cream)
- Card/surface: `#FFFFFF`, border `#E8DFC8` (warm, not gray)
- Headings text: `#2B2013` (warm espresso brown, not pure black)
- Body text: `#5C4F3D` (warm brown-gray)
- Accent/CTA/links/active state: `#C9982E` (warm gold), hover `#B8860B` (darker gold)
- Fonts: **Fraunces** (Google Font, soft-serif/display) for all headings — loaded via
  `<link>` in `Layout.astro`'s `<head>`, `font-display: swap`. **Inter** (Google Font)
  for body/labels/buttons/UI. Headings use weight 600–700 with slightly negative
  letter-spacing for a tightened, premium look.
- Generous whitespace, soft shadows only (never harsh), rounded-xl/2xl corners, no
  gradients, no dark mode toggle — cream-only is the whole point.

Tokens live in `src/styles/global.css` under `@theme` (`--color-cream`,
`--color-surface`, `--color-border-warm`, `--color-espresso`, `--color-brown`,
`--color-gold`, `--color-gold-dark`, `--font-display`, `--font-body`). Prefer the
arbitrary-value Tailwind classes (`text-[#2B2013]` etc.) already used throughout
`src/pages/*.astro` and `src/layouts/Layout.astro` to stay consistent with the
existing code rather than introducing a second token naming scheme.

## Structure

- `src/layouts/Layout.astro` — shared shell: simple header (brand name only, no nav to
  other tools by design), footer (About/Privacy/FAQ + copyright), SEO meta tags.
- `src/pages/index.astro` — the tool. Three tabs (X% of Y / X is what % of Y /
  Increase-Decrease), each with two number inputs and a live result card that updates
  on every keystroke.
- `src/pages/about.astro`, `privacy.astro`, `faq.astro`, `404.astro` — required
  AdSense-eligibility pages, linked from both the homepage body and the footer.
- `public/robots.txt`, `public/ads.txt` (placeholder — replace with the real AdSense
  publisher line once approved), `public/favicon.svg`, `public/favicon.ico`.

## Percentage logic (source of truth, ported from anyconvert's percentage-calculator.astro)

- **X% of Y**: `result = (x / 100) * y`.
- **X is what % of Y**: `result = y !== 0 ? (x / y) * 100 : 0`.
- **Increase/Decrease**: `diff = y - x`; `result = x !== 0 ? (diff / Math.abs(x)) * 100 : 0`.
  Positive result = increase (gold accent), non-positive = decrease/neutral (espresso).
- All displayed numbers are rounded to 4 decimal places and formatted with
  `toLocaleString('en-US', { maximumFractionDigits: 4 })` to trim trailing zeros and
  add thousands separators.

## Security

Any user-controlled or computed text rendered via `innerHTML`/`textContent` is routed
through an `escapeHtml()`-style helper first (standing requirement across this whole
tool family). See the helper at the top of the `<script>` block in
`src/pages/index.astro` — every result string and sentence is passed through it before
being assigned to `textContent`, as defense-in-depth and as the canonical pattern to
copy if this code is ever adapted to use `innerHTML`.

## Dev / test

- `npm run dev` — runs on port **4347** (claimed sibling ports as of this build:
  getdecisionmaker 4326, reelshift 4333, vitalcalc 4340, hueforge 4341, luckytoss 4342,
  reel-clarity 4343, clarity-lens 4344, qrsmith 4350, wordtally 4358, tagsmith 4359 —
  4345/4346 were observed occupied by a concurrent sibling build during this project's
  own setup, so 4347 was picked instead. Keep PercentPro on its own port since sibling
  tool projects may be running concurrently).
- Test by switching each tab, filling both inputs (e.g. `#of-x` / `#of-y`), and reading
  the corresponding result element (`#of-result`, `#wp-result`, `#ch-result`) and its
  sentence — standard form interaction, no file picker or worker complexity involved.

## iCloud sync hygiene

This project lives in iCloud Drive (`~/iCloud/website/percentpro`). `node_modules` is
renamed to `node_modules.nosync` with a symlink back to `node_modules` so iCloud does
not try to sync build-tool dependency trees (it chokes on the file count). `dist/` and
`.astro/` are device-local and already gitignored.

`tsconfig.json`'s `exclude` array includes **both** `"node_modules"` and
`"node_modules.nosync"` — `tsc`/`astro check` does not recognize the `.nosync` suffix
as implicitly excluded, so without the explicit entry `astro check` crashes trying to
type-check into the dependency tree.

## Deploy

Netlify site `percentpro` (or whatever suffixed name Netlify assigned if that name was
taken — check `.netlify/state.json` for the actual site ID/URL). Deployed via:

```bash
source ~/.claude/credentials/netlify.env
export NETLIFY_AUTH_TOKEN=$NETLIFY_API_KEY
netlify deploy --prod --dir=dist
```

Run `npm run build` first and confirm no errors before deploying.

## Single-purpose site strategy

This is intentional, not an oversight: PercentPro has no nav or footer links to any
other tool, no shared multi-tool homepage, and no "AnyConvert" branding anywhere. The
strategy across this site family is one narrow, keyword-matched tool per domain (this
one: percentage calculation), each independently indexable and rankable, rather than
one big multi-tool hub. Do not merge this back into anyconvert or add tool-switcher UI.
