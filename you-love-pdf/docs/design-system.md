# Design System

> **Status:** Foundation implemented. This document describes the brand identity, design tokens, and reusable CSS conventions for the You Love PDF frontend. No homepage, JavaScript behavior, or backend feature is included.

## 1. Brand identity

### Name and tagline

- **Name:** You Love PDF
- **Tagline:** Your PDF. Your Tools. One Place.

### Personality

Professional, modern, minimalist, friendly, trustworthy, and technology-focused. The interface should feel calm and precise rather than loud or promotional. Red is used as a deliberate accent, not as a background wash.

### Visual identity

The original mark is **“The Fold”**: a white document with a folded top-right corner and a red checkmark, set inside a red rounded tile. The fold suggests transformation; the checkmark suggests a finished, trustworthy result. The mark avoids hearts, document-stack clip art, and any iLovePDF assets or layout cues. The asset lives at `frontend/assets/images/logo-mark.svg`.

The wordmark is set in the interface typeface, with **PDF** in the accessible brand red. The tagline is secondary text and may be hidden in compact headers.

### Voice

- Clear, direct, and helpful.
- Explain what happens to a file and what the user should expect next.
- Avoid hype, urgency, and technical jargon in user-facing copy.
- Use sentence case for headings and labels.

## 2. Color system

| Token | Hex | Primary use |
| --- | --- | --- |
| `--color-primary` | `#E63946` | Brand accent, focus outlines, icons, large display text |
| `--color-primary-dark` | `#C92A36` | Primary button background, accessible red text |
| `--color-primary-darker` | `#A81F2B` | Hover and active states for primary actions |
| `--color-primary-soft` | `#FEF2F3` | Selected navigation, icon tiles, subtle accent surfaces |
| `--color-primary-tint` | `#FDE7E9` | Accent borders and hover outlines |
| `--color-primary-text` | `#C92A36` | Small red text and links on white |
| `--color-background` | `#FFFFFF` | Page background |
| `--color-surface` | `#FFFFFF` | Cards, inputs, and raised surfaces |
| `--color-surface-muted` | `#F8F9FA` | Secondary sections, footer, muted cards |
| `--color-surface-sunken` | `#F1F3F5` | Pressed states and deeper neutral surfaces |
| `--color-text` | `#202124` | Headings and primary body text |
| `--color-text-secondary` | `#6B7280` | Supporting text, hints, metadata, placeholders |
| `--color-border` | `#E5E7EB` | Decorative borders and dividers |
| `--color-border-input` | `#6B7280` | Form-control and interactive control boundaries |
| `--color-success` | `#16A34A` | Success icons and indicators |
| `--color-success-text` | `#15803D` | Small success text on soft green |
| `--color-error` | `#DC2626` | Error borders, icons, and destructive actions |
| `--color-error-text` | `#B91C1C` | Small error text on soft red |

### Contrast decisions

The provided palette is preserved, with a few derived values for accessibility:

| Combination | Approx. contrast | Decision |
| --- | --- | --- |
| `#FFFFFF` on `#C92A36` | 5.4:1 | Primary button background |
| `#FFFFFF` on `#E63946` | 4.2:1 | Not used for small white text |
| `#C92A36` on `#FFFFFF` | 5.4:1 | Links and small red text |
| `#202124` on `#FFFFFF` | 16.1:1 | Primary text |
| `#6B7280` on `#FFFFFF` | 4.8:1 | Secondary text |
| `#6B7280` on `#F8F9FA` | 4.6:1 | Secondary text on muted surfaces |
| `#15803D` on `#ECFDF3` | 4.8:1 | Success badge text |
| `#B91C1C` on `#FEF2F2` | 5.9:1 | Error text and badges |

`--color-primary` is the brand accent and meets the 3:1 requirement for non-text UI. `--color-primary-dark` is used where small white text sits on red. Form-control borders use `#6B7280` rather than the lighter decorative border so the control boundary is identifiable.

Status is never communicated by color alone. Pair a status color with text, an icon, or both.

## 3. Typography

### Family

```css
--font-sans:
  "Inter", "Inter var", -apple-system, BlinkMacSystemFont, "Segoe UI",
  Roboto, "Helvetica Neue", Arial, sans-serif;
```

Inter is the preferred family. The stylesheet does not import a web font, which keeps the foundation dependency-free and offline-safe. Until Inter is self-hosted, the stack falls back to the platform UI sans-serif. Self-hosting Inter with an OFL license is a suitable follow-up asset task.

### Scale

| Token | Size | Typical use |
| --- | --- | --- |
| `--font-size-xs` | 12px | Eyebrows, badges, legal text |
| `--font-size-sm` | 14px | Labels, buttons, supporting copy |
| `--font-size-base` | 16px | Body text and inputs |
| `--font-size-md` | 18px | Lead text and card titles |
| `--font-size-lg` | 20px | Small section headings |
| `--font-size-xl` | 24px | H4 |
| `--font-size-2xl` | 28–32px | H3 |
| `--font-size-3xl` | 32–40px | H2 and section titles |
| `--font-size-4xl` | 40–52px | H1 |
| `--font-size-5xl` | 48–64px | Reserved for large display moments |

Weights are `400`, `500`, `600`, `700`, and `800`. Headings use `700` with tight letter spacing; labels and buttons use `600`; body text uses `400`. Line heights are `1.15` for headings, `1.5` for body text, and `1.65` for longer supporting copy.

## 4. Design tokens

All tokens live in `frontend/assets/css/design-system.css` under `:root`.

| Group | Examples | Purpose |
| --- | --- | --- |
| Brand colors | `--color-primary`, `--color-primary-dark`, `--color-primary-text` | Consistent brand and accessible accent usage |
| Neutral surfaces | `--color-background`, `--color-surface-muted`, `--color-border` | Page, card, and divider hierarchy |
| Typography | `--font-sans`, `--font-size-*`, `--font-weight-*`, `--line-height-*` | Type hierarchy and rhythm |
| Spacing | `--space-1` through `--space-24` | 4px-based layout spacing |
| Radii | `--radius-control`, `--radius-card`, `--radius-pill` | Consistent corner treatment |
| Shadows | `--shadow-xs` through `--shadow-xl`, `--shadow-primary` | Subtle elevation |
| Containers | `--container-narrow`, `--container-default`, `--container-wide` | Page width and reading measure |
| Transitions | `--duration-*`, `--ease-*`, `--transition-colors` | Consistent interaction motion |
| Breakpoints | `--breakpoint-sm` through `--breakpoint-xl` | Documented responsive thresholds |
| Controls | `--control-height-sm`, `--control-height`, `--control-height-lg` | Touch-friendly control sizing |
| Stacking | `--z-sticky`, `--z-overlay`, `--z-modal`, `--z-toast` | Predictable layering |

CSS custom properties cannot be used inside media queries. The breakpoint tokens document the literal values used by the stylesheet: `480px`, `768px`, `1024px`, and `1280px`.

## 5. Component conventions

### Page shell

```html
<body class="page">
  <a class="skip-link" href="#main">Skip to content</a>
  <header class="site-header">…</header>
  <main class="page__main" id="main">
    <section class="section">
      <div class="container">…</div>
    </section>
  </main>
  <footer class="site-footer">…</footer>
</body>
```

Use `.container--narrow` for reading-focused content and `.container--wide` for large tool grids. Use `.section--muted` to separate major page regions without adding heavy backgrounds.

### Brand and navigation

```html
<div class="navbar">
  <a class="brand" href="/">
    <img class="brand__mark" src="assets/images/logo-mark.svg" alt="" width="40" height="40">
    <span class="brand__text">
      <span class="brand__name">You Love <span class="brand__accent">PDF</span></span>
      <span class="brand__tagline">Your PDF. Your Tools. One Place.</span>
    </span>
  </a>

  <nav class="nav" aria-label="Primary">
    <ul class="nav__list">
      <li><a class="nav__link" href="/tools/">Tools</a></li>
      <li><a class="nav__link" href="/how-it-works/">How it works</a></li>
      <li><a class="nav__link" href="/about/">About</a></li>
    </ul>
  </nav>

  <div class="navbar__actions">
    <a class="btn btn--primary btn--sm" href="/tools/">Open a tool</a>
  </div>
</div>
```

Set `aria-current="page"` on the active navigation link. The navigation wraps below the brand on small screens; a disclosure menu would require JavaScript and is intentionally not part of this foundation.

> Asset paths in these examples assume a page at the frontend root. Pages under `frontend/pages/` should prefix shared asset paths with `../`, for example `../assets/css/design-system.css` and `../assets/images/logo-mark.svg`.

### Buttons

```html
<button class="btn btn--primary" type="button">Choose a file</button>
<a class="btn btn--secondary" href="/tools/">Browse tools</a>
<button class="btn btn--ghost" type="button">Learn more</button>
<button class="btn btn--primary" type="button" disabled>Unavailable</button>
```

- `.btn--primary` is the main action. It uses `--color-primary-dark` for accessible white text.
- `.btn--secondary` is a bordered neutral action.
- `.btn--ghost` is a low-emphasis accent action.
- `.btn--danger` is reserved for destructive actions.
- `.btn--sm`, `.btn--lg`, `.btn--block`, and `.btn--icon` adjust size and layout.

Every button includes hover, active, focus-visible, and disabled states.

### Fields

```html
<div class="field">
  <label class="field__label" for="email">Email address</label>
  <input class="input" id="email" name="email" type="email"
         autocomplete="email" aria-describedby="email-hint"
         placeholder="you@example.com">
  <p class="field__hint" id="email-hint">We only use this to send your download link.</p>
</div>
```

For an invalid field, add `aria-invalid="true"` and reference an error message:

```html
<div class="field">
  <label class="field__label" for="email-error">Email address</label>
  <input class="input" id="email-error" name="email" type="email"
         aria-invalid="true" aria-describedby="email-error-message">
  <p class="field__error" id="email-error-message">Enter a valid email address.</p>
</div>
```

Use `.textarea` for multi-line input and `.select` for native selects. Labels are required; placeholders are not a substitute for labels.

### Search

```html
<div class="search">
  <svg class="search__icon" viewBox="0 0 24 24" fill="none"
       stroke="currentColor" stroke-width="2" aria-hidden="true">
    <circle cx="11" cy="11" r="7"></circle>
    <path d="m20 20-3.5-3.5"></path>
  </svg>
  <label class="visually-hidden" for="tool-search">Search tools</label>
  <input class="search__input" id="tool-search" type="search"
         placeholder="Search tools">
</div>
```

Use `.search--lg` for prominent search fields. The icon is decorative and must be hidden from assistive technology; the label supplies the accessible name.

### Cards

```html
<a class="card card--interactive" href="/tools/merge">
  <div class="card__header">
    <h3 class="card__title">Merge PDF</h3>
  </div>
  <div class="card__body">
    <p class="card__description">Combine multiple PDFs into one organized file.</p>
  </div>
  <div class="card__footer">
    <p class="card__meta">Organize</p>
  </div>
</a>
```

Use `.card--interactive` only when the whole card is clickable. Static cards should use `.card` without the interactive class.

### Tool cards

```html
<div class="tool-grid">
  <a class="tool-card" href="/tools/merge">
    <span class="tool-card__icon" aria-hidden="true">
      <!-- Inline SVG icon -->
    </span>
    <h3 class="tool-card__title">Merge PDF</h3>
    <p class="tool-card__description">Combine multiple PDFs into one file.</p>
    <span class="tool-card__arrow">
      Open tool
      <!-- Inline arrow SVG -->
    </span>
  </a>
</div>
```

`.tool-grid` uses an auto-fitting grid, so it adapts without page-specific media queries.

### Upload area

```html
<label class="upload">
  <input class="upload__input" type="file" accept="application/pdf">
  <span class="upload__icon" aria-hidden="true">
    <!-- Inline upload SVG -->
  </span>
  <span class="upload__title">Drop your PDF here</span>
  <span class="upload__description">
    or <span class="upload__browse">browse your device</span>
  </span>
  <span class="upload__meta">PDF only · up to 25 MB</span>
</label>
```

The file input is visually hidden but remains focusable, and `.upload:focus-within` provides a visible keyboard focus ring. Use `.upload--compact` in constrained panels and `.upload--dragover` only while a drag interaction is active.

### Badges

```html
<span class="badge badge--primary">New</span>
<span class="badge badge--success"><span class="badge__dot"></span>Ready</span>
<span class="badge badge--error">Failed</span>
<span class="badge badge--neutral">Draft</span>
```

Badges always include text; the dot is an optional visual accent, not the only status signal.

### Footer

```html
<footer class="site-footer">
  <div class="container footer">
    <div class="footer__grid">
      <div class="footer__brand">
        <a class="brand" href="/">…</a>
        <p class="footer__tagline">Your PDF. Your Tools. One Place.</p>
      </div>

      <div>
        <h2 class="footer__heading">Product</h2>
        <ul class="footer__links">
          <li><a class="footer__link" href="/tools/">All tools</a></li>
          <li><a class="footer__link" href="/how-it-works/">How it works</a></li>
        </ul>
      </div>

      <div>
        <h2 class="footer__heading">Company</h2>
        <ul class="footer__links">
          <li><a class="footer__link" href="/about/">About</a></li>
          <li><a class="footer__link" href="/privacy/">Privacy</a></li>
        </ul>
      </div>
    </div>

    <div class="footer__bottom">
      <p>© 2026 You Love PDF. All rights reserved.</p>
      <ul class="footer__legal">
        <li><a href="/privacy/">Privacy</a></li>
        <li><a href="/terms/">Terms</a></li>
      </ul>
    </div>
  </div>
</footer>
```

## 6. Responsive behavior

The stylesheet is mobile-first.

| Breakpoint | Token | Main changes |
| --- | --- | --- |
| Base | — | Single-column layout, 16px container padding, wrapped navigation |
| 480px | `--breakpoint-sm` | 20px container padding |
| 768px | `--breakpoint-md` | 24px padding, 64px section spacing, inline navigation, brand tagline visible, three-column footer |
| 1024px | `--breakpoint-lg` | 32px padding, 80px section spacing, larger section header gap |
| 1280px | `--breakpoint-xl` | Wide container available |

Tool grids and cards adapt automatically through `auto-fit` and `minmax()`. Avoid fixed card widths.

## 7. Accessibility

- Global `:focus-visible` uses a 2px brand-red outline with a 3px offset.
- Form controls use an accessible boundary color and a visible focus outline.
- Default controls are 44px tall, meeting the recommended touch-target minimum.
- The skip link is available for keyboard users.
- `prefers-reduced-motion` disables smooth scrolling and reduces transitions and hover movement.
- `prefers-contrast: more` strengthens borders and secondary text.
- `forced-colors` mode adds system borders to key controls.
- Status is never color-only.
- The upload input is visually hidden but remains keyboard-focusable.
- Decorative icons must use `aria-hidden="true"`; meaningful icons need an accessible name.

## 8. Reuse guidance

1. Link the stylesheet once per page:
   ```html
   <link rel="stylesheet" href="assets/css/design-system.css">
   ```
   Use `../assets/css/design-system.css` from pages inside `frontend/pages/`.
2. Use tokens instead of raw colors, spacing, radii, or shadows.
3. Compose the documented classes. Do not fork a component for a one-off look.
4. Put page-specific layout in a separate stylesheet; do not redefine tokens there.
5. Use semantic HTML first: `header`, `nav`, `main`, `section`, `footer`, `label`, and `button`.
6. Keep the default 44px control height unless a compact context justifies `.btn--sm`.
7. Test every interactive element with keyboard focus and at a 320px viewport.
8. When adding a new component, add its tokens and states to the design system rather than styling it inline.

## 9. Out of scope

This foundation does not include a homepage, page templates, JavaScript behavior, upload handling, API calls, or any backend functionality. Those belong to later tasks and must use these conventions.
