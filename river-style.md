# River style spec

How to make a page look exactly like [river.page](https://river.page). Written for coding agents: follow the values here literally, do not approximate them.

Captured from the live site on 2026-11-24. The complete rules, unedited apart from formatting, are in four stylesheets. They are the source of truth; this document explains how to use them.

| File | What it is | Used on |
| --- | --- | --- |
| [river-style/base.css](https://logan.valeski.org/river-style/base.css) | Tokens, reset, shared components, utility classes | Every page |
| [river-style/feed.css](https://logan.valeski.org/river-style/feed.css) | Feed of everyone's posts | `river.page/everyone` |
| [river-style/profile.css](https://logan.valeski.org/river-style/profile.css) | One person's page, tag filter, post composer | `name.river.page` |
| [river-style/auth.css](https://logan.valeski.org/river-style/auth.css) | Landing, sign in, sign up | `river.page/?splash=true` |

Load `base.css` first, then exactly one page layer. The page layers redefine the same selectors (`body`, `.container`, `.post`, `.signin-toggle`) with different values, so never load two of them together.

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#f3f3f3">
<link rel="stylesheet" href="https://logan.valeski.org/river-style/base.css">
<link rel="stylesheet" href="https://logan.valeski.org/river-style/profile.css">
```

For a new project, copy the files in rather than hotlinking.

## The look in one paragraph

A single narrow column, 500px wide, centred on a flat light-grey page. System font, small sizes (11 to 16px), dark grey text rather than black. Posts sit directly on the page with no card, border or shadow. Controls are plain text: buttons look like links, inputs are a single bottom border. The only colour is one blue, used for the wordmark, links and the add button. Photos fill the column with 8px corners, and captions and dates are centred beneath them.

## Rules that are easy to get wrong

1. **No web fonts.** The font is the system stack. Do not add Inter, Google Fonts or any `@font-face`.
2. **The page background is `rgb(243, 243, 243)`, not white.** White is only for pills, menus and modals.
3. **Text is `#333`, never `#000`.** Body copy inside posts is `#444`, secondary text `#666`, muted text `#999`.
4. **Posts are not cards.** `base.css` defines a white card style for `.post`, but every page layer cancels it (`background: none; box-shadow: none`). Only use `.card` if a card is explicitly wanted.
5. **Headings are weight 500.** Weight 600 appears once (the River wordmark); 700 is never used in the UI.
6. **Sizes are in px, not rem.** The largest text on a content page is 16px.
7. **Titles use `letter-spacing: -0.02em`.** Everything else has normal spacing.
8. **Buttons have no chrome.** Sign in, submit and cancel are bare text, 13px, with underline on hover or by default. The only filled control is the blue `.add-btn` pill.
9. **Captions and dates are centred.** Captions switch to left-aligned only when expanded.
10. **Spacing comes from the scale**: 4, 8, 12, 16, 20, 24, 32, 40, 48, 64. A few rules deliberately step off it by 1 to 2px (for example `calc(var(--space-4) - 1px)` = 15px); keep those as written.
11. **Lowercase UI copy.** "sign in", "read more", "view more", "all", "forgot password?". Names and the wordmark "River" are capitalised.
12. **No dark mode.** The site has a single light theme.

## Tokens

These are the exact `:root` values from `base.css`.

### Colour

| Token | Value | Use |
| --- | --- | --- |
| `--color-background` | `rgb(243, 243, 243)` (`#f3f3f3`) | Page background |
| `--color-background-white` | `white` | Pills, menus, modals, cards |
| `--color-background-hover` | `#f8f8f8` | Hover fill on pills and menu items |
| `--color-text-primary` | `#333` | Default text, titles, active pill fill |
| `--color-text-content` | `#444` | Post body text and captions |
| `--color-text-secondary` | `#666` | Secondary text, pill labels |
| `--color-text-muted` | `#999` | Dates, placeholders, cancel buttons |
| `--color-text-inverse` | `white` | Text on blue or dark fills |
| `--color-primary` | `#4682B4` | The one accent blue |
| `--color-primary-hover` | `#5a9ad6` | Link hover |
| `--color-primary-dark` | `#36648e` | Pressed and hover on filled blue |
| `--color-border` | `#ddd` | Input underlines, pill borders |
| `--color-border-light` | `#e0e0e0` | Dividers, menu borders |
| `--color-border-dark` | `#999` | Border on hover |
| `--color-success` | `#10b981` | "available" messages |
| `--color-error` | `#ef4444` | Errors, delete |
| `--color-warning` | `#f59e0b` | Warnings |

The feed page alone overrides `--color-primary` to a brighter `#066bf9`. Everywhere else the accent is `#4682B4`. Destructive hover fill is `#fee`. Modal backdrop is `#0000004d` (black at 30%).

### Type

```css
--font-family-base: -apple-system, BlinkMacSystemFont, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
--font-family-mono: ui-monospace, SFMono-Regular, "SF Mono", Consolas, "Liberation Mono", Menlo, monospace;
```

| Token | Size | | Token | Value |
| --- | --- | --- | --- | --- |
| `--text-xs` | 11px | | `--font-normal` | 400 |
| `--text-sm` | 12px | | `--font-medium` | 500 |
| `--text-base` | 14px | | `--font-semibold` | 600 |
| `--text-md` | 15px | | `--font-bold` | 700 |
| `--text-lg` | 16px | | `--leading-tight` | 1.2 |
| `--text-xl` | 20px | | `--leading-normal` | 1.5 |
| `--text-2xl` | 24px | | `--leading-relaxed` | 1.75 |

Always set `-webkit-font-smoothing: antialiased; -moz-osx-font-smoothing: grayscale;`. The one serif on the site is `.auth-section` on the landing page: `Georgia, Times New Roman, serif`.

### Space, radius, shadow, motion, layout

| Space | | Radius | | Shadow | |
| --- | --- | --- | --- | --- | --- |
| `--space-1` | 4px | `--radius-sm` | 3px | `--shadow-sm` | `0 1px 2px 0 rgba(0,0,0,.05)` |
| `--space-2` | 8px | `--radius-md` | 8px | `--shadow-md` | `0 2px 8px rgba(0,0,0,.1)` |
| `--space-3` | 12px | `--radius-lg` | 12px | `--shadow-lg` | `0 4px 12px rgba(0,0,0,.15)` |
| `--space-4` | 16px | `--radius-xl` | 20px | `--shadow-xl` | `0 8px 24px rgba(0,0,0,.2)` |
| `--space-5` | 20px | `--radius-full` | 9999px | | |
| `--space-6` | 24px | | | | |
| `--space-7` | 32px | | | | |
| `--space-8` | 40px | | | | |
| `--space-9` | 48px | | | | |
| `--space-10` | 64px | | | | |

- `--space-between-posts: 40px`
- `--max-width-content: 500px`, `--max-width-wide: 1200px`
- Transitions: `--transition-fast: .15s ease-in-out`, `--transition-base: .2s ease-in-out`, `--transition-slow: .3s ease-in-out`
- Z-index: dropdown 10, sticky 20, modal 30, tooltip 40 (the sign-in modal overlay uses 999)
- Breakpoints in use: `max-width: 640px` and `max-width: 768px`. The landing page also uses 960px.

## Page frame

```css
* { margin: 0; padding: 0; box-sizing: border-box; }
html { font-size: 16px; }                       /* 15px at <= 640px */
body {
  font-family: var(--font-family-base);
  font-size: 16px;                              /* content pages; base default is 14px */
  line-height: 1.6;
  color: #333;
  background: rgb(243, 243, 243);
}
.container {
  width: 90%;
  max-width: 500px;
  margin: 0 auto;
  padding: 20px 0;
  position: relative;
}
```

Small screens:

- Feed, at 768px and below: `.container { padding: 16px; }`
- Profile, at 640px and below: `.container { width: 100%; padding: 20px; }` and body text drops to 15px.
- At 768px and below, inputs are forced to 16px so iOS does not zoom.

Other resets from `base.css`: lists have no bullets, `p` has `margin-bottom: 16px`, links are the accent blue with no underline until hover, `:focus` outlines are removed on form controls, images are `display: block; max-width: 100%`, text selection is white on the accent blue, and scrollbars are 8px with a `#ddd` thumb.

## Components

Computed values are given so the result can be checked by eye. Class names match the stylesheets.

### Header

Feed (`.nav-header`): `margin: 24px 0`, `padding-bottom: 16px`, `border-bottom: 2px solid #e0e0e0`.
Profile (`.signin-section`): flex column, `gap: 8px`, `margin-bottom: 15px`, `padding-bottom: 15px`, `border-bottom: 1px solid #e0e0e0`.

- `.river-link` (wordmark): 17.5px, weight 600, accent blue, `opacity: .7` (1 on hover), flex with `gap: 7px`, no underline. On the feed it has `margin-bottom: 16px`.
- `.river-logo`: `height: 24px; width: auto`.
- `.signin-toggle`: bare text button, 13px, `#333`, `opacity: .8`; on hover it turns the accent blue at full opacity.

```html
<div class="nav-header">
  <a href="/" class="river-link"><img src="/river-logo.png" alt="River" class="river-logo"> River</a>
  <button class="signin-toggle">sign in</button>
</div>
```

### Page title and tag filter (profile)

- `.blog-header`: flex, space-between, `margin: 24px 0 0`.
- `.blog-title`: 16px, weight 500, `letter-spacing: -.02em`, `margin-bottom: 12px`.
- `.tag-filter`: `margin-bottom: 20px`. `.tag-filter-list`: flex wrap, `gap: 6px`.
- `.tag-filter-item` (pill): `padding: 6px 12px`, `border: 1px solid #ddd`, white fill, `border-radius: 20px`, 13px, `#666`, `line-height: 1`, not selectable.
  - Hover: border `#999`, fill `#f8f8f8`.
  - `.active`: fill `#333`, border `#333`, white text.
- `.add-btn`: same shape as a pill, but filled accent blue with white text; `#36648e` on hover.

```html
<div class="blog-header"><div class="blog-title"><span>Logan</span></div></div>
<div class="tag-filter">
  <div class="tag-filter-list">
    <span class="tag-filter-item active">all</span>
    <span class="tag-filter-item">boulder</span>
  </div>
</div>
```

### Posts

`.post` has no background, border, radius or shadow. Gap below each post: 40px on a profile, 24px on the feed, 15px on small screens.

**Photo post**

- `.post-image img`: `width: 100%`, `height: auto`, `display: block`, `border-radius: 8px`.
- `.post-image-caption`: 15px, `line-height: 1.75`, `#444`, `margin-top: 8px`, centred, `white-space: pre-wrap`. 13px on small screens.
  - `.collapsed`: `max-height: 4.875em; overflow: hidden`.
  - `.expanded`: left-aligned with 20px side padding (15px on small screens).
- `.post-image-date`: 12px, centred, `margin-top: 8px`. `#999` on a profile, `#666` on the feed. 11px on small screens.
- `.view-more`: 14px, accent blue, underlined, centred, `margin-top: 4px`, block. 12px on small screens. Hidden until the caption overflows.

**Text post**

- `.post-text`: `padding: 20px` on a profile (20px 15px on small screens), no padding on the feed.
- `.post-text-content`: 15px, `line-height: 1.75`, `#444`, centred, `white-space: pre-wrap`, `word-break: break-word`. Collapsed and expanded states behave like captions; when expanded the left margin is 40px and the right 20px.
- `.post-text-title`: 16px, `line-height: 1.5`, underlined, `margin-bottom: 8px`, inherits colour.
- `.post-text-date`: same as the photo date.

**Author line (feed only)**

- `.post-image-author`: flex, space-between, `margin-bottom: 8px`.
- `.post-image-author a`: 16px, weight 500, `letter-spacing: -.02em`, `#333`, underline on hover.

```html
<div class="post post-clickable">
  <div class="post-image">
    <img src="photo.jpg" alt="" loading="lazy" decoding="async">
    <div class="post-image-caption collapsed">Last year. River Cafe</div>
    <span class="view-more" style="display: none;">read more</span>
    <div class="post-image-date">Nov 21, 2026</div>
  </div>
</div>

<div class="post post-clickable">
  <div class="post-text">
    <div class="post-text-content">A short written post.</div>
    <span class="view-more" style="display: none;">view more</span>
    <div class="post-text-date">Dec 3, 2025</div>
  </div>
</div>
```

Dates are written `Mon D, YYYY`. `.post-clickable:hover` fades to `opacity: .95`.

### Menus

- Trigger (`.ugc-menu-btn`, `.post-menu-btn`): a bare `⋯`, `#999`, 18 to 20px, darkening on hover.
- Dropdown: white, `1px solid #e0e0e0`, radius 3 to 6px, shadow `0 2px 8px #00000014`, anchored top right, `margin-top: 4px`.
- Items: 12 to 13px, `padding: 8px 12px`, hover fill `#f4f4f4` or `#f8f8f8`. Destructive items are `#c0392b`, or turn `#fee` with `#ef4444` text on hover.

### Forms and sign in

- Inputs (`.signin-input`, `.form-input-borderless`): no box, `border-bottom: 1px solid #ddd`, transparent background, 14px, `padding: 8px 2px`. Focus changes the underline to the accent blue; there is no focus ring. Placeholders are `#999`.
- `.signin-submit`, `.btn-submit`: bare text, underlined, `#333`, accent blue on hover.
- `.signin-cancel`, `.btn-cancel`: bare text, `#999`, underline on hover.
- Sign-in page (`.signin-page`): full viewport height, everything centred in a column with `gap: 24px` and `padding: 20px`. The title is the logo (22px tall) plus "River" in the accent blue at 26.4px, weight 500. The form is `max-width: 280px` with `gap: 12px`. Helper links (`.signin-page-small`) are 12px `#666`.
- Modal (`.signin-form` inside `.signin-modal-overlay`): white, radius 8px, `padding: 20px`, `max-width: 320px`, shadow `0 4px 20px #00000026`, sliding up 8px over .15s.
- `.drop-zone`: `2px dashed #ddd`, radius 3px, `padding: 20px`, `min-height: 100px`; border turns accent blue on hover or drag.

```html
<main class="signin-page">
  <h1 class="signin-page-title"><img src="/river-logo.png" alt="" class="splash-logo"> River</h1>
  <form class="signin-page-form">
    <input type="email" placeholder="email" class="signin-input">
    <input type="password" placeholder="password" class="signin-input">
    <button type="submit" class="signin-submit">sign in</button>
    <a href="#" class="signin-page-small">forgot password?</a>
  </form>
</main>
```

### Also in base.css

Defined in the shared layer and available when needed: `.btn` (with `-primary`, `-secondary`, `-sm`, `-lg`, `-pill`), `.tag`, `.card`, `.form-input`, `.form-textarea`, `.menu`, `.fab`, `.upload-zone`, `.spinner`, and Tailwind-style utilities bound to the tokens (`.flex`, `.gap-2`, `.mt-4`, `.px-5`, `.text-sm`, `.text-muted`, `.rounded`, `.shadow-sm`, and so on). The live pages mostly use the quieter, text-only controls described above, so prefer those.

## Checklist before calling it done

- Background is `#f3f3f3` and the column is 500px at most, centred.
- No font is downloaded; text renders in the system face.
- No text is pure black and nothing is bold (700).
- Posts have no card behind them; photos have 8px corners.
- Captions and dates are centred, dates are 12px.
- The only saturated colour on screen is the accent blue.
- At 375px wide the column has 16 to 20px side padding and inputs are 16px.
