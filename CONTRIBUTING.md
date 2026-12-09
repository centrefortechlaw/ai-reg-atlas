# Contributing to the CTL AI Regulation Atlas

The atlas takes two kinds of contributions. They are reviewed by different
people against different rules, and a single pull request should do one or the
other, never both.

|  | What it covers | Reviewed by |
|---|---|---|
| **Code** | The atlas itself — markup, styles, map, views, router, tooltip, `tools/build.py` | A CTL maintainer, as ordinary code review |
| **Data** | What a plate says — instruments, synthesis, contributors, coverage list | CTL editors, against the codebook |

If you are unsure which one your change is, open an issue first and a maintainer
will route it.

## Code contributions

### What counts as code

- Everything in `index.html` outside the generated `DATA` block: the page shell,
  CSS, the inline SVG map template, the hash router, views and tooltip.
- `tools/build.py`.
- This file and `README.md`.

Coded content — instrument values, synthesis text, contributor names, the
coverage list — is data, even though it is stored in JSON. Code contributions
never change what a plate says.

### Ground rules

1. **No dependencies.** The atlas is one self-contained page: plain HTML, CSS
   and JavaScript in `index.html`. Google Fonts is the only external asset. Do
   not add frameworks, bundlers, npm packages, CDN scripts or polyfills.
2. **Python standard library only.** `tools/build.py` must run on a stock
   Python 3.8+ with no `pip install`.
3. **Never hand-edit generated output.** The block between `/* DATA:BEGIN` and
   `/* DATA:END */` in `index.html`, and `data/atlas-register.csv`, are written
   by the build script. Edit the plate files and run the build.
4. **Views render from `DATA`.** No plate content is hard-coded in a view.
5. **Keep the accessibility contract.** Every jurisdiction is keyboard
   reachable and announced; tooltips work on hover, focus and touch; motion
   respects `prefers-reduced-motion`.
6. **Keep the single-file structure.** Styles stay in the `<style>` block and
   behaviour in the one `<script>` block; do not split the page into modules.

### Set up and preview

You need a GitHub account, Git and Python 3.8 or newer.

1. **Fork the canonical repo.** Open
   <https://github.com/centrefortechlaw/ai-reg-atlas> and choose **Fork**.
   This creates `https://github.com/<your-username>/ai-reg-atlas`.
2. **Clone your fork, not the canonical repo.** You push to your fork; the
   canonical repo is read-only for you.

   ```sh
   git clone https://github.com/<your-username>/ai-reg-atlas.git
   cd ai-reg-atlas
   ```

3. **Add the canonical repo as `upstream`.** This is a local nickname for its
   URL, used only to fetch the latest code. You cannot push to it.

   ```sh
   git remote add upstream https://github.com/centrefortechlaw/ai-reg-atlas.git
   git fetch upstream
   ```

4. **Branch from the latest canonical code**, not from your fork's possibly
   stale `main`:

   ```sh
   git switch -c code/<short-description> upstream/main
   ```

5. **Build and preview:**

   ```sh
   python3 tools/build.py
   python3 -m http.server 8000
   ```

   Open <http://localhost:8000>. The build should print
   `Built 5 plates, 43 instruments.` and leave `git status` clean. If it
   changes `index.html` or `data/atlas-register.csv`, stop: the committed data
   is out of sync. Mention it in your pull request instead of folding the
   regeneration into an unrelated code change.

The atlas also works from `file://`, but use the server so URLs behave as they
will in production.

Maintainers with write access to the canonical repo can skip the fork: clone
`centrefortechlaw/ai-reg-atlas`, branch, push a topic branch to `origin`, and
open the pull request there.

### Open an issue first

Open an issue before a pull request that:

- edits map geometry — SVG paths, markers, labels, or the set of jurisdictions;
- changes the codebook vocabularies or validation rules in `tools/build.py`.

The first is hand-drawn coordinate work that is hard to review as a surprise
diff; the second changes what counts as valid coded data. An issue lets a
maintainer confirm the approach before you spend time on it. Every other code
change can go straight to a pull request.

### Making changes

**Styles.** Reuse the custom properties in `:root`; add a token only when the
value is used in more than one rule. Keep the existing type system (Young Serif
for display, Public Sans for body, IBM Plex Mono for labels and metadata) and
the paper/ink palette. Test at 360 px, 768 px and 1280 px; the layout is
single-column below 720 px. Anything moving must be disabled under
`prefers-reduced-motion`.

**Views, routes and tooltip.** The routes are `#/` (map) and `#/j/<id>`
(plate). Every plate must stay deep-linkable and survive a reload. Render with
the existing functions — `homeView()`, `jurView(id)`, `route()` — and keep the
tooltip consistent across `tipHTML()`, `showTip()` and `bindMap()`. The tooltip
must follow the cursor, flip near the viewport edge, and on touch (`COARSE`,
i.e. `hover: none`) use the existing two-step tap: first tap opens the
tooltip, second opens the plate.

**The map.** The SVG lives inline in `<template id="mapTpl">`. Each coded or
listed jurisdiction is a group:

```html
<g class="jur" data-j="eu" tabindex="0" role="link" aria-label="European Union">
  <path d="…"/>
</g>
```

- `data-j` must equal an `id` in `data/jurisdictions.json`; `aria-label` is the
  full name.
- Small states are markers rather than polygons:
  `<g class="jur marker" …><circle class="mk" …/><circle class="dot" …/></g>`.
- Do not hard-code `fill` on jurisdiction paths or marker circles. `homeView()`
  applies the hatch patterns from the instrument count, and the "coming soon"
  styling is automatic.
- The `text.mlabel` country labels are positioned by hand; update them when a
  plate is added or removed.
- Do not edit the base `.land` geometry while making an unrelated change.

**The build script.** The vocabularies at the top of `tools/build.py`
(`STATUS`, `TYPES`, `ACTORS`, `DUTIES`, `RIGHTS`, `MODELS`) mirror the CTL
codebook. Changing them changes what counts as valid coded data: agree it with
the CTL editors, and change the codebook and the script together. Keep error
messages in the existing form (`plate eu #3 <name>: <field> …`) and keep output
deterministic — plates and instruments are sorted, so JSON order never matters.

When adding a new field, update it end to end: validate it, escape it with
`esc()` before it enters `DATA`, and add it to the CSV row if it belongs in the
cross-plate register.

**Prose.** Match the atlas's house style: British spelling, plain sentences and
no exclamation marks.

### Regenerate and test

Run the build after every change:

```sh
python3 tools/build.py
git diff --stat
```

For a pure code change, `DATA` and the CSV must not change. There is no
automated test suite yet, so the check is manual:

- [ ] The map, legend and international shelf render on the home view, with
      hatch density matching 1–2, 3–4 and 5+ instruments.
- [ ] Jurisdictions without a plate show the dashed "coming soon" treatment,
      and their tooltip says "Coming soon".
- [ ] A deep link such as `#/j/eu` works in a fresh tab and survives a reload;
      the back link returns to the map.
- [ ] `#/j/us` shows the coming-soon plate.
- [ ] Keyboard only: Tab reaches each jurisdiction, Enter or Space opens it, and
      focus shows the tooltip.
- [ ] Touch: first tap opens the tooltip, second opens the plate, tapping
      elsewhere dismisses it.
- [ ] The tooltip stays inside the viewport at the right and bottom edges.
- [ ] No horizontal scrolling at 360 px, 768 px or 1280 px.
- [ ] With reduced motion emulated, layout and behaviour are intact.
- [ ] The browser console is clean.

Say in the pull request which of these you ran and in which browser.

### Commits and pull requests

- One concern per pull request. Do not reformat lines you did not change:
  `index.html` is a 1,700-line single page, and whitespace churn makes review
  impossible.
- Write commit subjects in the imperative, scoped by area:
  `map: keep tooltip inside the viewport on small screens`,
  `build: report the failing field for a bad source URL`.
  Use the body for why, not what.
- Push your branch to `origin` (your fork), then open the pull request on
  GitHub: **base repository** `centrefortechlaw/ai-reg-atlas`, **base branch**
  `main`; **head repository** your fork, **compare** your branch. Do not open
  the pull request against your own fork.
- The pull request description states what changed, why, how it was tested, and
  includes before/after screenshots or a short recording for visual changes.
- A CTL maintainer reviews code changes. Because a code pull request never
  alters coded content, it does not need codebook review.

### Please do not

- Edit the generated `DATA` block or `data/atlas-register.csv` by hand.
- Add a dependency, a CDN `<script>`, or a second HTML page.
- Change plate content, contributor names or the coverage list in a code pull
  request — that is a data contribution.
- Change the validation vocabularies unilaterally.
- Insert new values with `innerHTML` without escaping them first.

## Data contributions

> This section is being written next. It will cover the plate JSON fields, the
> codebook vocabularies, the 5–12 instrument rule, the two-convergences /
> two-gaps requirement, contributor attribution and citation, and editorial
> review. Until it lands, do not open a pull request that changes
> `data/plates/*.json` or `data/jurisdictions.json` without prior agreement
> from a CTL editor.
