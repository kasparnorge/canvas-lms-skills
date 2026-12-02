---
name: canvas-html
description: What Canvas LMS does to the HTML of a page, and how to meet WCAG 2.1 AA within it - the sanitizer allowlist, the CSS and attributes Canvas strips, dark mode in the Canvas apps, what the Canvas Student app can't do, jQuery UI tabs and sorting, details/summary, tables, icons and accessibility. Use it whenever writing, editing or reviewing HTML for a Canvas page, assignment, announcement or syllabus, or code that generates Canvas HTML (such as Canvas Designer's block modules), and when someone asks why something breaks or looks wrong in Canvas.
---

# What Canvas does to HTML

This skill covers **what survives Canvas and how Canvas shows it**: the sanitizer, dark mode in the Canvas apps, the Student app, and the editor. Code that looks right in a browser can break in Canvas.

**Every page must meet WCAG 2.1 level AA.** This is a requirement, not a polish step. Canvas both helps and limits here: it strips scripts and `tabindex`, so anything interactive has to be a native element. The [Accessibility](#accessibility-wcag-21-aa) section says what each criterion means inside those limits, and the checklist at the end includes it.

**This file has no design recipes on purpose.** It says what works in Canvas, not how a page should look. Keep colours, spacing and block designs in a design skill of their own (in the Canvas Designer repo, that is canvas-design); they change more often than Canvas does. When a design skill and this one disagree about whether something works in Canvas, this one wins.

The home of this skill is [github.com/kasparnorge/canvas-lms-skills](https://github.com/kasparnorge/canvas-lms-skills). The facts marked "verified" were tested on Nord University's Canvas, on the dates given.

## The published allowlist and what Canvas really does

Instructure publishes a [Canvas HTML Editor Allowlist](https://community.instructure.com/en/kb/articles/387066-canvas-html-editor-allowlist). Its August 2026 version is much longer than the April one, but **Canvas does not follow it**, above all for CSS: most of the CSS it added is still stripped. The list is wrong in both directions. Some things it lists are stripped (`rel`, `srcset`, most of the new CSS), and some things it leaves out are kept: `data-*` worked long before the article mentioned it, and `rules` on `<table>` is kept although the article no longer lists it. Other unlisted tags and attributes may well work too. So this skill goes by tests, not by the article. If something isn't covered here, a quick API test settles it either way.

**Test of 3 December 2026:** a page created through the REST API in Nord's Canvas (test course 36963) with every disputed tag, attribute and property, then read back. Where this section says "tested", it means that test. Not tested: an open-and-save in the rich content editor (RCE), which may strip more.

## CSS Properties Canvas STRIPS (never use these in inline styles)

All of these are removed silently, although the August 2026 article lists most of them:

| Property | What to use instead |
|----------|-------------------|
| `font-weight` (all values: bold, 100-900) | Use `<strong>` or `<b>` tags to make text bold |
| `text-transform` (uppercase, lowercase, capitalize) | Write text in the desired case directly |
| `letter-spacing` | No alternative |
| `opacity` | Use rgba colours for transparency |
| `box-shadow`, `text-shadow` | Use `border` for visual separation |
| `transform` | No alternative; use `position` for layout |
| `transition`, `animation` | None: no animation in Canvas |
| `text-overflow` | No alternative |
| `counter-reset` / `counter-increment` | Use explicit numbers in HTML instead of CSS counters |
| `box-sizing` | Don't rely on it. Padding and borders add to the width, so give fixed sizes without them where size matters (Canvas Designer's rings are nested fixed-size `<div>`s, not a border plus padding). |
| `outline` | Use `border` (and see 2.4.7 below: you can't remove Canvas's focus ring either) |
| `aspect-ratio`, `object-fit` | Give `width` and `height`, or a padding-top ratio box for embeds |
| `column-count` (multi-column) | Use grid or flex columns |
| `hyphens`, `overflow-wrap`, `word-break` | None; keep long words and URLs short or in link text |
| `accent-color`, `pointer-events`, `text-underline-offset` | None |
| `position: sticky` / `position: fixed` | Only `static`, `relative`, `absolute` |

Tested 3 December 2026 (earlier tests: `font-weight`, `text-transform`, `letter-spacing` April 2026; `box-sizing` October 2026).

**This is about the `style` attribute in page content only.** The institution's theme CSS (Theme Editor: custom CSS for the browser, mobile CSS for the apps) is not sanitized, so it can use any property, `:hover`, media queries and so on. That is how a theme can do what a page can't, for example by styling `data-*` hooks or Canvas's own classes. But it is the institution's choice and applies to every course, so a page must look right without it.

The `font-weight` stripping is the #1 gotcha. Even `font-weight: bold` is removed. Headings and `<th>` are bold already, but for any other element, wrap text in `<strong>` or `<b>`.

**Kept, from the new properties in the article (tested):** `font-style`, `background-image` (gradients too), `place-items`, `outline-offset`, `user-select`. Everything else the article added and this skill doesn't list as kept is untested: test before you use it.

**Rewritten, not stripped (October 2026):** on an editor save, Canvas turned `border` plus `border-top` into `border-width` / `border-style` / `border-color`. The page looks the same, but don't expect the saved HTML to match what you wrote character for character.

## HTML tags

### Allowed HTML tags

As in the August 2026 article; the ones it added (`h1`, `figure`, `figcaption`, `abbr`, `mark`, `font`) all survived the test.

```
a, abbr, acronym, address, area, article, aside, audio, b, bdo, big, blockquote,
br, caption, cite, code, col, colgroup, dd, del, details, dfn, div, dl, dt, em,
embed, figcaption, figure, font, footer, h1, h2, h3, h4, h5, h6, header, hr, i,
iframe, img, ins, kbd, legend, li, map, mark, nav, object, ol, p, param, picture,
pre, q, rp, rt, ruby, samp, section, small, source, span, strike, strong, sub,
summary, sup, table, tbody, td, tfoot, th, thead, time, tr, track, tt, u, ul,
var, video
```

`font` is deprecated: don't use it. The article says **Pages remove `object` and `embed`**; calendar event descriptions also remove `param` and any iframe that isn't a Canvas media or app path starting with `/`; discussion replies drop `id` except on inline-media links.

**MathML:** annotation, annotation-xml, maction, maligngroup, malignmark, math, menclose, merror, mfenced, mfrac, mglyph, mi, mlabeledtr, mlongdiv, mmultiscripts, mn, mo, mover, mpadded, mphantom, mprescripts, mroot, mrow, ms, mscarries, mscarry, msgroup, msline, mspace, msqrt, msrow, mstack, mstyle, msub, msubsup, msup, mtable, mtd, mtext, mtr, munder, munderover, none, semantics. `annotation-xml` with `encoding="text/html"` or `application/xhtml+xml` is removed with everything inside it.

### Tags NOT in the allowlist (removed by Canvas)

| Tag | Why it's missing | What to use instead |
|---|---|---|
| `<button>` | Interactive element | Use `<a>` styled as a button |
| `<form>`, `<input>`, `<select>`, `<textarea>`, `<label>` | No forms in Canvas content | Use Canvas native quiz/assignment features |
| `<script>`, `<style>`, `<link>` | No scripts or external CSS | Inline styles only |
| `<svg>`, `<path>`, `<g>`, `<canvas>` | No SVG or canvas elements | Use `<img>` with an https image (an `.svg` file is fine as an image). For icons, see [Icons](#icons) below. |
| `<main>` | Semantic tag not in list | Use `<div>` or `<section>` |
| `<progress>`, `<meter>` | Not in list | Use styled `<div>` bars |
| `<dialog>` | Not in list | Use styled `<div>` |
| `<output>` | Not in list | Use `<span>` |

**`<h1>` is kept but don't use it.** The page title is already the h1, and Canvas styles an `<h1>` in content like an `<h2>`. Always start at `<h2>`.

## Attributes

### Universal attributes (allowed on ALL elements)

```
style, class, id, title, role, lang, dir, data-*, and the aria-* attributes listed below
```

A few `id` values that clash with browser internals are removed (`id="body"`, `id="length"`).

**`aria-*`: only the listed ones.** The August 2026 article says "any `aria-*`", but the test stripped `aria-current`, `aria-roledescription` and `aria-details`. Use only these:
```
aria-labelledby, aria-atomic, aria-busy, aria-controls, aria-describedby,
aria-disabled, aria-dropeffect, aria-flowto, aria-grabbed, aria-haspopup,
aria-hidden, aria-invalid, aria-label, aria-live, aria-owns, aria-relevant,
aria-autocomplete, aria-checked, aria-expanded, aria-level, aria-multiline,
aria-multiselectable, aria-orientation, aria-pressed, aria-readonly,
aria-required, aria-selected, aria-sort, aria-valuemax, aria-valuemin,
aria-valuenow, aria-valuetext
```

**`tabindex` is stripped (tested again December 2026).** Nothing in page content can be made keyboard-focusable that isn't already (links, `<summary>`, media controls). So avoid boxes that scroll sideways: a keyboard user can't reach them. Let content wrap instead (`white-space: pre-wrap` for code).

### `data-*` attributes

Canvas keeps `data-*`, and the August 2026 article now says so. **Verified October 2026** by creating a page through the REST API and reading it back: `data-*` attributes on `div`, `h3`, `p`, `a`, `span`, `ol`, `li` and `strong` all survived unchanged, including a JSON value (`data-x='{"type":"box"}'`, returned with `&quot;` entities). They are also used in practice as hooks for an institution's custom theme JavaScript, which runs on every page in the browser and in the mobile app's web view.

**Six names are renamed on save** (the value is kept): `data-url`, `data-method`, `data-remote`, `data-remove`, `data-confirm` and `data-disable-with` become `data-custom-url` and so on (tested for `data-url`). Don't use those six names.

Use `data-*` for information a script or a tool needs, never for styling:
- hooks for theme JavaScript (`data-quiz-id="3"`, `data-reveal="answer-2"`)
- an authoring tool's own markers, so it can load a page back as editable blocks

Prefer them to custom class names for this. The institution's theme CSS loads on every page, and a made-up class (`.box`, `.card`, `.hero`) can collide with a rule in it. Theme CSS has no reason to target your data attributes, and they have no visual effect.

Canvas Designer, for example, writes its block markers as `data-cd` attributes when it publishes a page to Canvas, so it can load the page back as editable blocks; its copied and exported HTML carries no markers.

### Element-specific attributes

What the test showed, where it differs from the August 2026 article:

| Element | Allowed attributes |
|---|---|
| `<a>` | `href`, `target`, `name`. **`rel` and `download` are stripped**, although the article lists them, and Canvas did not add `rel="noopener"` to `target="_blank"` |
| `<iframe>` | `src`, `width`, `height`, `name`, `align`, `allowfullscreen`, `frameborder`, `scrolling`, `loading`, `allow`, `sandbox` (NO `referrerpolicy`, `srcdoc`). In `sandbox`, unknown tokens and `allow-top-navigation` are removed; if none are left it stays as `sandbox=""` |
| `<img>` | `align`, `alt`, `height`, `src`, `title`, `usemap`, `width`, `loading`. **`srcset` and `decoding` are stripped**, although the article lists them |
| `<video>` | `name`, `src`, `allowfullscreen`, `muted`, `poster`, `width`, `height`, `controls`, `playsinline`. **`preload` and `loop` are stripped**, although the article lists them |
| `<audio>` | `name`, `src`, `muted`, `controls`, `poster` (and per the article `allow`, `width`, `height`, `playsinline`, untested) |
| `<source>` | `height`, `media`, `sizes`, `src`, `srcset`, `type`, `width` (article; untested) |
| `<table>` | `summary`, `width`, `border`, `cellpadding`, `cellspacing`, `frame`, `rules` (`rules` is kept though the article dropped it) |
| `<th>` | `abbr`, `colspan`, `rowspan`, `width`, `align`, `valign`, `dir`, `scope` |
| `<td>` | `abbr`, `axis`, `colspan`, `rowspan`, `width`, `align`, `valign`, `dir` |
| `<ol>` | `start`, `type`. **`reversed` is stripped**, although the article lists it |
| `<ul>` | `type` |
| `<col>`, `<colgroup>` | `span`, `width` |
| `<del>`, `<ins>` | `cite`, `datetime` |
| `<q>`, `<blockquote>` | `cite` |
| `<track>` | `default`, `kind`, `label`, `src`, `srclang` |

### Allowed URL protocols

- Links, images and embeds: `http`, `https`, `ftp`, `mailto`, `tel` (`tel:` tested: kept)
- **`skype:` is gone**: the test kept the `<a>` but removed its `href`
- NO `sms:`, `javascript:` or `data:` URIs

### CSS properties on the published list

The August 2026 article lists about 150 properties in categories and says longhands work wherever the shorthand is listed. **Don't trust that list:** see the strips table at the top. What is known to survive:

```
background (incl. background-color, background-image), border (and its
longhands), border-radius, border-collapse, border-spacing, clear, color, cursor,
direction, display, flex (and flex-*), float, font (font-size, font-style; NOT
font-weight), grid (and grid-template-*), gap, align-items, justify-content,
place-items, height, left, right, top, bottom, line-height, list-style, margin,
max-height, max-width, min-height, min-width, outline-offset, overflow,
overflow-x, overflow-y, padding, position (static, relative, absolute),
table-layout, text-align, text-decoration, text-indent, user-select,
vertical-align, visibility, white-space, width, z-index, zoom
```

**Canvas sanitizer testing (April 2026) confirmed that `align-items`, `justify-content`, `flex-direction`, `flex-wrap`, `flex-shrink`, `gap`, `grid-template-columns`, and `grid-template-rows` all survive.** When in doubt, test.

### Noteworthy allowed CSS properties often overlooked

- **`cursor`** — for clickable-looking elements (`cursor: pointer` on `<a>` buttons)
- **`list-style`** — custom bullet styles
- **`text-indent`** — article-style first-line indenting
- **`vertical-align`** — table cell and inline content alignment
- **`visibility: hidden`** — conditional hiding (keeps layout space)
- **`white-space`** — preserve whitespace (`pre-wrap`, `nowrap`)
- **`table-layout: fixed`** — predictable table column widths
- **`zoom`** — non-standard but supported, useful for scaling
- **`direction: rtl`** — right-to-left text (though rarely needed in Nordic contexts)

## CSS Properties Canvas PRESERVES (safe to use) — commonly used subset

All of these have been verified through direct testing and align with the official allowlist above:

**Layout:** `display: flex`, `display: grid`, `align-items`, `justify-content`, `flex-direction`, `flex-wrap`, `flex-shrink`, `flex` (shorthand — `flex: 2 1 300px` works), `gap`, `grid-template-columns`, `grid-template-rows`

**Responsive layouts without media queries (verified April 2026):**
- Equal columns: `grid-template-columns: repeat(auto-fit, minmax(min(100%, 280px), 1fr))` — stacks on mobile
- Ratio columns: `display: flex; flex-wrap: wrap` with `flex: 2 1 300px` / `flex: 1 1 200px` on children — preserves ratio on desktop, wraps on mobile
- Both patterns work inside Canvas and survive the HTML sanitizer

**Spacing:** `margin`, `padding` (all shorthand and individual sides)

**Sizing:** `width`, `height`, `max-width`, `max-height`, `min-width`, `min-height`

**Colors & Backgrounds:** `color`, `background`, `background-color`, `background: rgba(...)`, `background: linear-gradient(...)`

**Borders:** `border`, `border-left`, `border-top`, `border-bottom`, `border-right`, `border-radius`

**Typography:** `font-size`, `line-height`, `font-style` (italic), `text-align`, `text-decoration`, `text-indent`, `list-style`, `vertical-align`, `white-space`

**Positioning:** `position: relative`, `position: absolute`, `left`, `top`, `right`, `bottom`, `z-index`, `float`, `clear`

**Interactive:** `cursor` (e.g. `cursor: pointer`)

**Other:** `overflow: hidden`, `visibility`, `table-layout`, `zoom`

## HTML Elements Canvas Filters

See the "Tags NOT in the allowlist" table above for the complete list. Quick summary of the most common pitfalls:

- **`<h1>`** — Canvas keeps it, but the page title is already the h1, so content starts at `<h2>` and goes down. A hero heading can use `font-size: 2em` on its `<h2>`.
- **`<button>`** — use `<a>` styled as buttons instead
- **`<form>`, `<input>`, `<select>`, `<textarea>`, `<label>`, `<button>`** — use `<div>` containers; no forms in Canvas content
- **`contenteditable` attribute** — stripped by Canvas (verified April 2026). Tested by pasting `<span contenteditable="true">` into a Canvas page — on save the attribute is removed and the span becomes read-only. There is no way to have typable input fields in Canvas page content. For "fill-in-the-blank" activities, use the "mental blank + reveal" pattern (student commits mentally, clicks to reveal correct answer).
- **`<svg>`** — use an `<img>` of an https image instead (see [Icons](#icons))
- **`<script>` tags and JS event attributes** (`onclick`, `onchange`, etc.)
- **External CSS** (`<link>`, `<style>` tags) — use inline styles only. That also rules out media queries and `:hover`.
- **Empty `<div>` elements are removed** — use `<div>&nbsp;</div>` if you need a decorative empty div
- **`<b>` tags** are auto-converted to `<strong>` (both work for bold)

### Bold text — never use font-weight

```html
<!-- WRONG — Canvas strips font-weight -->
<span style="font-weight: bold;">Important</span>

<!-- CORRECT — use tags -->
<strong>Important</strong>
<b>Also works</b>
```

Headings and `<th>` are already bold and need nothing.

### Decorative empty divs

```html
<!-- WRONG — Canvas removes this -->
<div style="position: absolute; ..."></div>

<!-- CORRECT — &nbsp; keeps it alive -->
<div style="position: absolute; ...">&nbsp;</div>
```

## Icons

Canvas has no icon font and strips `<svg>`. What that leaves:

| Icon kind | Works in | Notes |
|---|---|---|
| **Emoji** | every Canvas and the Student app, no setup | Drawn with the device's own emoji font, so they look a little different on each platform. |
| **Hosted image** (`<img>` of an https `.svg` or `.png`) | every Canvas and the Student app, no setup | Canvas keeps an https `<img>`. The colour is baked into the file, so it **can't follow dark mode**: give an icon that sits on the page's own background a colour that reads on both (Canvas Designer uses grey `#6b7780`, 4.6:1 on white and 4.1:1 on Canvas's dark background). |
| **Letters or numbers** in a holder | everywhere | Wrap in `<b>` (no `font-weight`) and type the final case (no `text-transform`). |
| **Font Awesome** (`<i class="fa-solid …">`) | **only** where the institution has added Font Awesome to its Canvas theme: the custom CSS for the browser, and the mobile CSS for the apps | Canvas doesn't load Font Awesome itself. Without it the `<i>` is empty and shows nothing. Never assume it. |

**Canvas Designer's Lucide icons** are the hosted-image kind. Every Canvas-bound export writes each icon as an `<img>` from `https://icons.learnsmith.eu/<set>/<version>/<hex>/<name>.svg`, with `alt="" role="presentation"`, `width` and `height`, and `style="width: 1.2em; height: 1.2em; vertical-align: -0.2em;"`. The colour is part of the address, so a file never changes under it.

Icons are decorative: `aria-hidden="true"` on the holder (or `alt=""` on an image), and the text says what the icon shows.

## Canvas jQuery UI enhance-ables — interactivity without custom JS

Canvas loads jQuery UI globally. Certain class names on elements cause Canvas's own jQuery UI instance to activate interactive behaviours automatically — no custom JavaScript needed from us. These classes are the ONLY way to get real drag-and-drop or tab switching into a Canvas page without writing scripts (which Canvas strips anyway).

### ⚠ Canvas mobile app does NOT load jQuery UI

**Important gotcha:** the Canvas mobile app (Student and Teacher apps on iOS/Android) does NOT include jQuery UI. Elements that rely on the `enhanceable_content` classes work fine in Canvas **web** browsers but are **visually broken in the Canvas mobile app**:

- `enhanceable_content tabs` — nav bar + panels render as a static stacked list; no tab switching
- `enhanceable_content sortable` — cards render as a static vertical list; students can't drag
- `enhanceable_content dialog` — dialog content renders inline; no popup behaviour
- `class="Button"` on `<a>` — button style renders OK but dialog-opening behaviour is lost

Students who do most of their course work in the mobile app will experience these elements as non-interactive content, unless their institution has installed the app kit (below). Tell teachers this up-front if they're building for a mobile-first audience.

**The mitigation** for critical content is either:
1. **Replace with pure HTML5 primitives** where possible (`<details>`/`<summary>` works everywhere including the mobile app).
2. **Install Canvas Designer's app kit** (below): one JavaScript file in the institution's theme that makes tabs, sorting and popups work in the apps. It needs Theme Editor access, so it's the institution's choice, and pages must still work without it.
3. **Accept the degradation** and choose element types that still communicate the content even when non-interactive (e.g. sortable quizzes still show the cards in a readable stack, just not draggable).

### The app kit (tabs, sorting and popups in the apps)

One JavaScript file, `canvas-designer-app-kit.js`, free to download with install steps at [learnsmith.eu/designer/app-kit-en.html](https://learnsmith.eu/designer/app-kit-en.html) (Norwegian: `app-kit.html`; since 30 October 2026). The institution uploads it in the Theme Editor as the JavaScript file for the mobile apps. It works on any page that uses Canvas's own `enhanceable_content` classes, not only on Canvas Designer pages.

- **Only in the apps.** On Canvas's web pages it does nothing (it stops when `ENV` or jQuery UI's tabs exist), and jQuery UI does the work there.
- **Tabs:** click and arrow keys (Home, End too), real `tab` / `tabpanel` roles and `aria-selected`. Tabs with their own colours, such as the Faner block, keep their web look.
- **Sorting:** each card gets a drag handle and **↑ / ↓ buttons** labelled "Flytt opp: …" / "Flytt ned: …" (or English), and a live region says "Flyttet til plass 2 av 5". It replaces the Sorteringsquiz's "you can't drag in the app" note.
- **Popups** (`enhanceable_content dialog`): open and close under their link, with `aria-expanded`.
- **Without it nothing is lost:** panels stay visible one under the other, cards keep their order, popups stay open. That's why the page must never hide tab panels inline (see below).
- **Installing:** anything in the same file that uses jQuery stops in the app, so the kit goes first in a shared file; and the app keeps saved copies of pages, so test on a page the app has never opened.

Write pages for both cases: they must read well without the kit, and work better with it.

**Philosophy:** prefer pure HTML5 primitives (`<details>`/`<summary>`, `<table>`, etc.) whenever they cover the use case — they're portable, don't depend on Canvas internals, work in the mobile app, and won't break if Instructure ever deprecates jQuery UI. Reach for the enhance-able classes ONLY when they unlock functionality that HTML5 can't provide on its own (real drag-to-sort, multi-panel tabs). The extra risk is small but real: document it when you use them.

### The four enhance-able classes

| Class combo | Put on | What Canvas does | HTML5 alternative? |
|---|---|---|---|
| `enhanceable_content tabs` | Wrapper `<div>` around a `<ul>` nav + panel `<div>`s | Activates jQuery UI tabs — click to switch panels | No. `<details>` groups approximate it but lose the nav-bar look. Use this for real tabs. |
| `enhanceable_content sortable` | Wrapper `<div>` around draggable child `<div>`s | Makes direct children draggable and reorderable by the student | No. Required for any drag-to-sort activity. |
| `enhanceable_content dialog` | Any `<div>` | That div's content appears as a jQuery UI modal popup when triggered | **Yes** — use `<details>`/`<summary>` for in-place reveal instead. Prefer `<details>` unless a real popup is required. |
| `Button` (capital B) on an `<a>` | An `<a>` tag, with `href="#target-id"` | Styles the link as a Canvas button AND wires it to open the dialog `<div>` whose id matches the href fragment | **Yes** — use styled `<a>` + `<details>` instead. Prefer the HTML5 path. |

### Critical: don't inline a background on tab <li>/<a>

When `tabs` activates, jQuery UI toggles `ui-state-active` on the `<li>` elements at click time. This class change is what visually distinguishes the active tab. If you set `background` inline on the `<li>` or `<a>`, the inline style wins on specificity and all tabs look identical regardless of which is selected.

**Rule:** set `background` only on the `<ul>` container (the nav bar). Leave the `<li>` and `<a>` elements with layout styles (border, border-radius, padding, margin, display); Canvas's tab CSS draws the open tab white. A fixed dark text `color` on the `<a>` is fine and needed: the bar is a light panel, so its text must have its own colour (see Dark mode).

### Don't author what jQuery UI sets: the Student app shows every panel

Write all panels **visible**, with no `display: none`, and leave out `aria-hidden`, `aria-expanded`, `aria-selected` and the `ui-*` state classes. On the web, jQuery UI hides the inactive panels and sets those attributes itself. In the Canvas Student app nothing runs, so a panel you hid inline stays hidden, for sighted users and screen readers alike, and the content is simply gone. Give each panel its tab's name as a heading, so the panels read as sections when they are shown one under the other.

### Minimal working tabs example

The colours here only show the mechanics. Canvas Designer's Faner (tabs) block follows these rules.

```html
<div class="enhanceable_content tabs" style="margin: 24px 0;">
  <ul role="tablist" style="display: flex; flex-wrap: wrap; gap: 4px; margin: 0; padding: 8px 8px 0; list-style: none; background: #d9f0f1; border-bottom: 1px solid #b3e2e4;">
    <li role="tab" style="margin: 0; padding: 0; list-style: none; border: 1px solid #b3e2e4; border-radius: 8px 8px 0 0;"><a href="#fane-1" style="display: inline-block; padding: 8px 16px; color: #003d4c; text-decoration: none;"><strong>Tab one</strong></a></li>
    <li role="tab" style="margin: 0; padding: 0; list-style: none; border: 1px solid #b3e2e4; border-radius: 8px 8px 0 0;"><a href="#fane-2" style="display: inline-block; padding: 8px 16px; color: #003d4c; text-decoration: none;"><strong>Tab two</strong></a></li>
  </ul>
  <div id="fane-1" role="tabpanel" style="padding: 18px 24px 20px; background: #ffffff; border: 1px solid #b3e2e4; border-top: none;">
    <h3 style="margin: 0 0 8px 0; color: #003d4c;">Tab one</h3>
    <p style="margin: 0; color: #4a5568;">First tab content.</p>
  </div>
  <div id="fane-2" role="tabpanel" style="padding: 18px 24px 20px; background: #ffffff; border: 1px solid #b3e2e4; border-top: none;">
    <h3 style="margin: 0 0 8px 0; color: #003d4c;">Tab two</h3>
    <p style="margin: 0; color: #4a5568;">Second tab content.</p>
  </div>
</div>
```

On the web, jQuery UI tabs work with the keyboard (Tab to the tab list, arrow keys between tabs). In the app with the app kit they work the same way; without it, the tab names are plain links that jump to their panel.

### Minimal working sortable example

```html
<!-- Canvas jQuery UI makes the direct-child <div>s draggable/reorderable -->
<div class="enhanceable_content sortable ui-sortable"
     style="display: flex; flex-direction: column; gap: 10px; max-width: 460px; background: #ffffff;">
  <div style="background: #e1edf0; border: 2px solid #94B7BB; border-radius: 12px; cursor: grab;">
    <p style="padding: 14px 20px; margin: 0;"><strong>First item</strong></p>
  </div>
  <div style="background: #94B7BB; border: 2px solid #6FA0A6; border-radius: 12px; cursor: grab;">
    <p style="padding: 14px 20px; margin: 0; color: #003D4C;"><strong>Second item</strong></p>
  </div>
  <div style="background: #00B0B9; border: 2px solid #008e95; border-radius: 12px; cursor: grab;">
    <p style="padding: 14px 20px; margin: 0; color: #ffffff;"><strong>Third item</strong></p>
  </div>
</div>
```

Every direct `<div>` child of the `.enhanceable_content.sortable` becomes a drag handle. Child structure inside each card is free — put whatever content you want. The `ui-sortable` class is a style hook jQuery UI adds at runtime; pre-pending it to the authored HTML is harmless and some authors include it for clarity.

**⚠ WCAG: on the web, drag-to-sort has no keyboard way.** jQuery UI sortable moves cards only by mouse or touch drag. On Canvas's web pages, a keyboard, switch or screen-reader user can't reorder them, so the activity fails **2.1.1 Keyboard** (level A), and in WCAG 2.2 also 2.5.7 Dragging Movements, unless the same task can be done another way on the page. In the apps, the app kit's ↑ / ↓ buttons are that way (where the institution has installed it); the app kit doesn't run on the web. So on the web, give one on the page: the cards as a numbered list the student orders in their head or notes, with the answer behind a `<details>`; or a link to a Canvas quiz with an ordering question. A reveal of the right order alone shows the answer but doesn't let the student do the task.

### Preview note

Outside Canvas (e.g. in the Canvas Designer preview), jQuery UI isn't running, so:
- `tabs`: all panels render stacked, as in the Student app. Don't hide the inactive ones with `style="display: none"` to make the preview look like tabs (see above)
- `sortable`: cards render as a static list, drag-and-drop does nothing
- `dialog`: the div just renders inline since there's no dialog framework to turn it into a popup

A preview can draw the open tab with its own CSS (Canvas Designer does); in Canvas, Canvas's tab CSS draws it. Preview CSS must never be part of the exported HTML.

### When NOT to use jQuery UI enhance-ables

- **Reveal-a-secret button** (e.g. "show answer"): prefer `<details>`/`<summary>`. Works everywhere, no dependency, same UX.
- **Styling-only buttons** (just look like buttons, no reveal behaviour): use an `<a>` with inline styles. `class="Button"` is only useful if you ALSO want the dialog-open behaviour.
- **Collapsible sections** (FAQ, accordion): always prefer `<details>`/`<summary>` — native HTML, no enhance class needed.
- **Hover reveal**: Canvas strips `:hover` handlers. Use `<details>` (click to reveal) instead.

## Collapsible content: `<details>` / `<summary>`

Canvas keeps native `<details>` and `<summary>`. They open and close without script in the browser and in the Canvas Student app. The browser's own marker (▶/▼) turns by itself when the element opens.

**Pitfalls:**
- `font-weight` on `<summary>` is stripped. Wrap the title in `<strong>`.
- `display: flex` or `list-style: none` on `<summary>` removes the browser's marker. Canvas Designer keeps the marker; don't remove it unless you draw your own.

Minimal working pattern (no text colour, so it follows dark mode):

```html
<details style="margin: 0 0 8px 0;">
    <summary style="padding: 12px 0; cursor: pointer;"><strong>Question or title</strong></summary>
    <p style="margin: 8px 0 0 0;">The answer or hidden content.</p>
</details>
```

### `<details>` in grid and flex columns

**April 2026 report:** a page saved from Canvas's rich-text editor (not the HTML view) lost its `<summary>` tags when the `<details>` sat inside a `display: grid` container. The summary text was unwrapped into `<details>`, and the browser showed its default label ("Details" / "Detaljer"). Canvas's own `grid-row` / `col-md-*` classes were used as a workaround.

**Not reproduced on 14 October 2026.** A save test on Nord University's Canvas (paste in the HTML editor → switch to the rich-text editor → edit words inside the summaries → save) kept every `<summary>` in all three cases: inside a column `<div>` of an inline `display: grid` container, inside a `display: flex; flex-wrap: wrap` column, and directly as grid items. So:

- Use inline grid (equal columns) or flex-wrap (ratio columns), as Canvas Designer's sections do.
- **Don't use `grid-row` / `col-md-*`.** They make the page depend on Canvas's own CSS, which the page shouldn't do.
- If summaries ever show the browser's "Details" label on another Canvas instance, re-test there before changing anything.

## Tables

- Canvas keeps `<table>`, `<caption>`, `<thead>`, `<tbody>`, `<tr>`, `<th>`, `<td>` and the `scope` attribute. It wraps rows in `<tbody>` on save if you leave it out.
- `font-weight` on `<th>` or `<td>` is stripped. `<th>` is bold by default. For a bold first column, use `<th scope="row">` or wrap the content in `<strong>`.
- **Give every cell both a `background` and a `color`.** A table is a panel in dark mode terms (next section): without a cell background, fixed text colours turn unreadable on the dark page; without a text colour, Canvas turns the text white on your light cell.
- Use `<caption>` and `scope="col"` / `scope="row"` so screen readers can follow the table.

## Dark mode in the Canvas apps

The Canvas apps have a dark mode. Canvas only switches its **own** colours. Colours you write inline stay exactly as written.

### How Canvas dark mode works

| Element | Dark Mode Behavior |
|---------|-------------------|
| Unstyled text (no `color` set) | Becomes white (Canvas inverts it) ✅ |
| Unstyled background (no `background` set) | Becomes black (Canvas inverts it) ✅ |
| Hardcoded `color: #003d4c` | **Stays #003d4c** — dark text on black bg = unreadable ❌ |
| Hardcoded `background: #f7fafa` | **Stays #f7fafa** — light box on black page = stands out ⚠️ |
| **rgba background (3-15% opacity)** | **Transparent — composes with page bg** (light in light mode, dark in dark mode) ✅ |
| Hardcoded `color: white` on dark `background` | Still works fine (self-contained contrast) ✅ |
| `var(--ic-brand-*)` variables in inline `style=""` | NOT resolved in mobile dark mode — fallback is used |
| Hosted icon image (`<img>`) | **Keeps the colour baked into the file** ⚠️ |

### Three kinds of element

Every element is one of these. Pick one per element and never mix them. Other files call the first two **Pattern A** and **Pattern B**. The old Pattern C was a gradient header; Canvas Designer no longer uses gradients, so it is now simply a dark fill.

**1. Open (Pattern A): no text colour.** Leave `color` unset on all text, links included, and Canvas switches it with the mode. The element has no background, or a faint rgba tint (3–12%) that composes with the page behind it. Lines and borders can have any colour; they don't need to be readable as text.

**2. Light panel (Pattern B): a solid light background and fixed dark text.** The container gets a solid hex background (not rgba), and **every** text element inside gets an explicit `color`: headings, paragraphs, list items, links, spans. The panel stays light in dark mode, which is fine: it stands out as a box. Leave one text element unset and Canvas turns it white on the light panel.

**3. Dark fill: a solid dark background and white text.** It brings its own contrast and looks the same in both modes. Make the fill dark enough for white text to reach 4.5:1.

**A good panel background** is the solid hex that looks like a light rgba tint on white, so the panel keeps its colour without rgba. For each channel: `round(255 × (1 − a) + c × a)`, where `c` is the colour's channel and `a` the tint (0.08 gives a soft panel). Canvas Designer computes its panels this way.

### Rules

1. **Never put fixed dark text on rgba or on no background.** In dark mode the page behind turns dark and the text stays dark.
2. **Never leave text unset inside a light panel.** Canvas turns it white, on a light background.
3. **A border alone decides nothing.** A container with only a border is fine when its text is unset (open), and needs a solid background when its text has a colour (panel).
4. **Keep rgba tints faint (3–12%).** Higher values stop following the page and fight dark mode. Greyish colours lose their colour as rgba (`rgba(148, 183, 187, …)` turns grey); bright colours keep it (verified in Canvas mobile dark mode, April 2026).
5. **Don't use `var(--ic-brand-*)` in inline styles.** The mobile app doesn't resolve them.

## Accessibility: WCAG 2.1 AA

Universal design is a requirement for every page. The table lists the success criteria that page content can pass or fail, and what each means inside Canvas's limits. Canvas itself provides the page title (the H1), the page language, a skip link and the focus ring; the page's HTML is responsible for the rest.

### Perceivable

| Criterion | In a Canvas page |
|---|---|
| **1.1.1 Non-text content** (A) | Every informative image has `alt` that says what the picture shows, not "bilde", "image" or a file name. A decorative image gets `alt=""`. Icons are decorative: `aria-hidden="true"` on the holder, `alt="" role="presentation"` on an icon image, and the text next to it says the same thing. |
| **1.2.1–1.2.5 Audio and video** (A/AA) | Pre-recorded video has captions (1.2.2). Where the picture shows something the sound doesn't say, AA needs audio description (1.2.5); the simplest way is a speaker who says what is shown. Audio alone has a transcript (1.2.1). Captions belong to the media host (Canvas Studio, Panopto, YouTube), not the page; the page can link a transcript next to the video. |
| **1.3.1 Info and relationships** (A) | Structure is in the markup, not only in the look. Real headings in order: the page title is the H1, so content starts at `<h2>` and never skips a level (a title inside a box or card under an H2 is an `<h3>`). Lists are `<ul>`/`<ol>`, quotes `<blockquote>`, data tables have `<caption>` and `<th scope>`. A bold paragraph is not a heading, and a table is not a layout tool. |
| **1.3.2 Meaningful sequence** (A) | The reading order is the source order. Columns stack on phones in source order, so write the blocks in the order they should be read. Don't reorder with `flex-direction: row-reverse`, `order` or absolute positioning. |
| **1.3.3 Sensory characteristics** (A) | No "see the box on the right" or "click the green button": on a phone the right column is below, and colours don't reach a screen reader. Name the thing. |
| **1.4.1 Use of colour** (A) | Meaning never comes from colour alone: the type of a box or activity is in its title or label, not only in its stripe. A link in running text is underlined (the simple way to pass); don't remove the underline with `text-decoration: none`. Links styled as buttons or cards don't need one. |
| **1.4.3 Contrast (minimum)** (AA) | Text has 4.5:1 against its background; large text (24px, or about 18.7px bold) 3:1. **Check both light and dark mode**: open text follows Canvas and is always fine, while every fixed colour must reach the ratio on its own panel. Pale grey help text, light labels and links inside panels are the usual failures. |
| **1.4.4 Resize text** (AA) | The page works at 200% text size. Prefer `em` to `px` for font sizes, so text follows the reader's own size settings. No fixed `height` on anything that holds text (use `min-height`), and no `overflow: hidden` on it, or enlarged text is cut off. |
| **1.4.5 Images of text** (AA) | No text baked into images: banners, headings, quotes or slides as pictures. Write the text as text, over or beside the image. |
| **1.4.10 Reflow** (AA) | Nothing scrolls sideways at 320px width, the size of a phone or a 400% zoom. Canvas has no media queries, so: `grid-template-columns: repeat(auto-fit, minmax(min(100%, 280px), 1fr))` or `flex-wrap`; `max-width` instead of `width` on wide things; images `max-width: 100%; height: auto`; code with `white-space: pre-wrap`. Keep tables narrow enough to fit, or split them. |
| **1.4.11 Non-text contrast** (AA) | What you need to see to use or understand something has 3:1 against its surroundings: the outline of an outlined button, the ring around a number that carries an order, the lines of a chart. Decorative lines and tints need nothing. |
| **1.4.12 Text spacing** (AA) | Text survives a user's larger line height and letter and word spacing. The same fix as 1.4.4: no fixed heights or clipping on text. |
| **1.4.13 Content on hover or focus** (AA) | Canvas strips `:hover` anyway. Don't put information only in a `title` tooltip: touch and keyboard users never see it. |

### Operable

| Criterion | In a Canvas page |
|---|---|
| **2.1.1 Keyboard** (A) | Everything works with the keyboard alone. With scripts and `tabindex` stripped, only native controls work: links, `<summary>`, media players, embedded iframes, jQuery UI tabs on the web, and in the apps what the app kit adds (tabs, sorting buttons, popups). **Drag-to-sort fails on the web** unless the task can be done another way (see the sortable section above). |
| **2.1.2 No keyboard trap** (A) | Embedded tools (iframes) must let the keyboard out again. Test an embed before using it. |
| **2.4.2 Page titled** (A) | The Canvas page title says what the page is: "Uke 3: Kildekritikk", not "Side 3". |
| **2.4.3 Focus order** (A) | Follows the source order, as 1.3.2. |
| **2.4.4 Link purpose** (A) | Link text says where the link goes, also read alone in a screen reader's list of links: never "klikk her", "les mer" or a bare address. Say when a link opens a file: "Emneplan (PDF, 2 MB)". |
| **2.4.6 Headings and labels** (AA) | Headings say what the section holds, so a reader can find their way from the headings alone. |
| **2.4.7 Focus visible** (AA) | Canvas strips `outline` (tested December 2026), so the page can't turn off Canvas's focus ring. Don't hide it either: nothing positioned on top of links. |
| **2.5.3 Label in name** (A) | The visible text is the name. Leave out `aria-label` on links and controls; if one is needed, it starts with the visible words. |

### Understandable and robust

| Criterion | In a Canvas page |
|---|---|
| **3.1.2 Language of parts** (AA) | Canvas sets the page language from the course or the user. Mark anything in another language with `lang`, which Canvas allows on every element: `<blockquote lang="en">`, `<span lang="da">`. A screen reader then pronounces it right. |
| **3.2.4 Consistent identification** (AA) | The same thing looks and is named the same across the course: one block per kind, the same type labels and icons. |
| **4.1.2 Name, role, value** (A) | Native elements carry their own role and state: `<details>`/`<summary>` for open and close, `<a href>` for a link that looks like a button. Don't write ARIA that promises behaviour the page doesn't have: `role="button"` on a `<div>`, or `aria-expanded` with no script to change it. Don't write the states jQuery UI sets itself (`aria-hidden`, `aria-selected`, hidden tab panels): nothing updates them in the Student app. |

### WCAG 2.2

WCAG 2.2 adds AA criteria to 2.1. Two of them touch page content, and meeting them now costs little:

- **2.5.7 Dragging movements:** anything done by dragging has a single-tap or click way too. jQuery UI's sortable on the web doesn't; the app kit's ↑ / ↓ buttons are one in the apps.
- **2.5.8 Target size (minimum):** buttons and other targets are at least 24 × 24 px, or have that much space around them. Links in running text are exempt.

### Checking

- **Canvas Designer's AI connector** runs `validate_page` on every page it writes: it checks headings, link text, alt text and contrast (it refuses free hex colours) and flags quotes that may need `lang`. Hand-written HTML has no such check, so go through the list above.
- **Canvas's own accessibility checker** in the rich-text editor catches some of it (alt text, headings, table headers, contrast of fixed colours). It doesn't see dark mode, reading order or language.
- **By hand:** tab through the page; zoom to 400% or make the window 320px wide; turn on dark mode in the Student app; read the list of links and headings with a screen reader (VoiceOver: rotor).

## Quick Reference Checklist

Before committing any HTML that goes into Canvas:

**Stripped by Canvas:**
- [ ] No property from the strips table in any inline style (`font-weight`, `text-transform`, `letter-spacing`, `opacity`, shadows, `transform`, `transition`, `outline`, `aspect-ratio` and the rest), and no `position: sticky/fixed`
- [ ] Nothing depends on `box-sizing`
- [ ] Bold text uses `<strong>` or `<b>` (also in `<summary>` and emphasized `<td>`)
- [ ] No `tabindex`, `contenteditable`, event attributes, `<script>`, `<style>`, `<svg>`, `<button>` or form elements
- [ ] No empty `<div>` elements (add `&nbsp;` if one is needed)

**Dark mode:**
- [ ] Each element is open (no text colour), a light panel (solid background + a colour on every text element, links too) or a dark fill (white text)
- [ ] No fixed dark text on rgba or on no background
- [ ] Every `<th>` and `<td>` has a `background` and a `color`
- [ ] Icon images that sit on the page background have a colour that reads on light and dark

**Accessibility (WCAG 2.1 AA):**
- [ ] Headings start at `<h2>` and skip no level; lists, quotes and tables use their real elements
- [ ] Every informative image has real `alt`; decorative images `alt=""`; icons `aria-hidden` or `alt=""`
- [ ] Text reaches 4.5:1 (large text 3:1) in light **and** dark mode; button outlines and meaningful rings 3:1
- [ ] Nothing means something by colour alone; links in running text are underlined
- [ ] Reflows at 320px with no sideways scroll; no fixed heights or clipping on text
- [ ] Everything works with the keyboard; a drag-to-sort has another way to do the task
- [ ] Link text says where it goes; no "klikk her"
- [ ] Text in another language has `lang`
- [ ] No ARIA that promises behaviour the page doesn't have; no hidden tab panels
- [ ] Video has captions; audio has a transcript
- [ ] No text in images; no "the box on the right"

**Works everywhere:**
- [ ] All styles are inline: no media queries, no `:hover`
- [ ] No Canvas classes (`grid-row`, `col-md-*`) except `enhanceable_content tabs/sortable/dialog` where they are really needed, and then the page still reads well in the Student app without the app kit
- [ ] No Font Awesome unless the institution loads it in Canvas
- [ ] Data for a script or a tool sits in `data-*` attributes, not in custom class names

**Look:** colours, spacing, radius, type sizes and icon holders come from your design skill, not from this file.
