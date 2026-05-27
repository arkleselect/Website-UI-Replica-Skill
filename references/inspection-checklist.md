# Website UI Replica Inspection Checklist

Use this checklist before implementing a 1:1 webpage replica. Evidence is mandatory; do not start by designing from memory or from generic UI patterns.

## Reference Priority

Before implementation, decide the reference order:

For URL-based replica tasks:

1. DOM, computed styles, stylesheets, assets, and class names from the live target page.
2. Live browser screenshot captured during this task.
3. User-provided screenshot as auxiliary visual comparison.

For screenshot-only tasks explicitly requested by the user:

1. User-provided screenshot of the target state.
2. Any supplied HTML/CSS/assets.

If URL evidence and screenshots conflict, do not silently choose the screenshot. Ask which state to match if the difference is material.

## Access Verification

Before collecting visual or CSS evidence from a URL, verify that the browser reached the requested target page:

- Compare requested URL and final URL.
- Record `document.title`.
- Check whether visible content is the target page, login page, SSO/account page, captcha, error page, or empty app shell.
- Check whether the target route appears in the final URL or app router state.
- If redirected or blocked, stop and report the blocker unless the user supplied a screenshot/HTML/CSS of the exact target page.
- If redirected to login/SSO/account selection, first request access to the user's authenticated browser session. After the user confirms login, revisit the original requested URL and rerun access verification.
- Do not copy a full Chrome/Edge profile by default. Prefer an existing logged-in browser, user login in an inspectable browser, or remote debugging.
- Before creating or copying any browser profile, check `/tmp` and destination free space. If space is low or profile copy fails, report the blocker and switch to a lightweight session path.
- If browser automation cannot execute JavaScript or query DOM/computed styles, treat that as an inspection blocker for URL-based replica tasks. Request remote debugging, automation permission, exported HTML/CSS, or HAR/assets instead of proceeding from screenshots.

Use:

```js
({
  href: location.href,
  title: document.title,
  bodyText: document.body.innerText.slice(0, 500),
});
```

Blocked response format:

```text
I could not inspect the requested target page, so I did not build a guessed replica.
Reason: redirected to login / unauthorized / captcha / error / empty shell.
Requested URL: ...
Final URL: ...
Page title: ...
Visible evidence: ...
Needed next: logged-in screenshot, exported HTML/CSS, HAR/assets, or access to an authenticated browser/session.
```

Login-blocked preferred response:

```text
I reached a login page instead of the requested target, so I will not guess the UI.
Reason: redirected to login / missing authenticated session.
Requested URL: ...
Final URL: ...
Page title: ...
Visible evidence: ...
Next step: please log in in your browser or allow me to use an already logged-in browser session. After you confirm login, I will reopen the original URL and continue inspection.
Fallback: if browser access is not possible, provide a logged-in screenshot, exported HTML/CSS, or HAR/assets.
```

Profile/disk-blocked response:

```text
I cannot copy the browser profile because disk space is too low / the profile is too large, so I did not inspect or guess the authenticated target page.
Reason: insufficient space for temporary browser profile.
Evidence: /tmp free space ..., destination free space ..., profile size or copy error ...
Next step: please allow me to use your existing logged-in browser session, or close/reopen Chrome/Edge with remote debugging so I can inspect the real page without copying the full profile.
Fallback: provide a logged-in screenshot, exported HTML/CSS, or HAR/assets.
```

DOM-inspection-blocked response:

```text
I can see the page visually, but I cannot inspect the DOM or computed styles, so I will not start a URL-based replica from screenshots alone.
Reason: browser automation / AppleScript / permission / CSP / tooling restriction prevents DevTools-style inspection.
Requested URL: ...
Visible evidence: ...
Next step: please allow an inspectable browser session, enable remote debugging, grant automation permission, or provide exported HTML/CSS/HAR/assets.
```

Record the visible regions in the reference screenshot:

- browser viewport dimensions or image dimensions
- top navigation/header presence and height
- sidebar presence, width, selected item, and bottom links
- main card/container position and size
- title, alert/message bar, toolbar button text
- table columns, visible rows, pagination controls
- large empty areas, because whitespace is part of the design

## Framework Detection

Inspect:

- `document.documentElement.innerHTML` class hints.
- Script URLs and bundle names.
- Global objects: `window.__NEXT_DATA__`, `window.__NUXT__`, React roots, Vue app markers.
- Loaded stylesheet URLs: `Array.from(document.styleSheets).map(s => s.href).filter(Boolean)`.
- CSS variables on `:root`, `body`, app root, layout shells, and component-library roots.
- Font faces and font-family declarations used by key elements.
- DOM classes from UI libraries:
  - Ant Design: `ant-btn`, `ant-table`, `ant-pagination`, `ant-picker`, `ant-select`, `ant-modal`, `ant-drawer`, `ant-tooltip`
  - Element Plus: `el-button`, `el-table`, `el-pagination`
  - MUI: `MuiButton-root`, `MuiTable-root`
  - Bootstrap: `container`, `row`, `btn`, `navbar`
  - Tailwind: `flex`, `gap-*`, `px-[...]`, `text-[#...]`, `rounded-[...]`
  - CSS Modules: names like `Component_className__hash`

Useful snippet:

```js
(() => {
  const html = document.documentElement.innerHTML;
  const classes = Array.from(document.querySelectorAll('[class]'))
    .flatMap((el) => String(el.className).split(/\s+/))
    .filter(Boolean);
  const has = (s) => classes.some((c) => c.includes(s)) || html.includes(s);
  return {
    next: !!window.__NEXT_DATA__,
    nuxt: !!window.__NUXT__,
    reactRoot: !!document.querySelector('[data-reactroot], #root, #__next'),
    antDesign: has('ant-'),
    tailwindLikely: classes.some((c) => /^(flex|grid|gap-|px-|py-|text-\[|bg-\[|rounded-\[)/.test(c)),
    cssModulesLikely: classes.some((c) => /__[a-zA-Z0-9_-]{5,}$/.test(c)),
    sampleClasses: [...new Set(classes)].slice(0, 80),
  };
})();
```

## Source CSS Extraction

When a live URL is accessible, collect the CSS behind the visible UI before writing replacement styles:

- Use DevTools-equivalent inspection to identify matched CSS rules for header, sidebar, content card, table, buttons, pagination, and alerts.
- Save exact computed values for dimensions, colors, font, border, radius, shadow, and spacing.
- Look for CSS variables and theme tokens. Prefer reusing the same variables instead of hardcoded approximations.
- If CSS is minified or hashed, preserve the values and structure even if local class names need to be renamed.
- If same-origin restrictions or bundling prevent reading stylesheet rules, record that limitation and fall back to computed styles.

Useful snippets:

```js
Array.from(document.styleSheets)
  .map((sheet) => sheet.href)
  .filter(Boolean);
```

```js
const root = getComputedStyle(document.documentElement);
Array.from(root)
  .filter((name) => name.startsWith('--'))
  .reduce((acc, name) => ({ ...acc, [name]: root.getPropertyValue(name).trim() }), {});
```

```js
function matchedRules(selector) {
  const el = document.querySelector(selector);
  if (!el) return [];
  return Array.from(document.styleSheets).flatMap((sheet) => {
    try {
      return Array.from(sheet.cssRules || []);
    } catch {
      return [];
    }
  }).filter((rule) => rule.selectorText && el.matches(rule.selectorText))
    .map((rule) => rule.cssText);
}
```

## DOM Skeleton

Record the exact hierarchy for the target surface. For a console UI, capture:

- top header
- left sidebar
- content shell
- panel wrapper
- page header
- summary/filter/tool rows
- table wrapper
- pagination

Prefer preserving the source hierarchy. If source content is:

```html
<div class="flex-1 min-h-full overflow-x-hidden overflow-y-hidden lg:overflow-hidden">
  <div class="rounded-xl px-[16px] pt-[16px] h-full lg:px-[12px] lg:pt-[12px]">
    <div class="h-full flex flex-col">
      <div class="flex flex-col gap-4 p-4 bg-white rounded-[8px] h-full">
```

then reproduce that structure instead of replacing it with a custom `content-shell` and `panel`.

Also record what is not present. For example, if the reference has no dark sidebar, no announcement banner, no extra helper cards, no account balance card, and only one table row, those absences are requirements.

## Computed Style Sampling

Sample repeated elements, not just one hero area:

- header height and border
- sidebar width, item height, selected item background
- panel padding, gap, border radius
- title font size, weight, line height
- button dimensions, radius, colors
- table header height/background
- table body row height and padding
- pagination button dimensions

For screenshot-only references, estimate values from the bitmap and then verify visually. Use image dimensions and relative positions rather than inventing comfortable defaults.

Use:

```js
function styleOf(selector) {
  const el = document.querySelector(selector);
  if (!el) return null;
  const s = getComputedStyle(el);
  const r = el.getBoundingClientRect();
  return {
    selector,
    width: r.width,
    height: r.height,
    padding: s.padding,
    margin: s.margin,
    display: s.display,
    gap: s.gap,
    backgroundColor: s.backgroundColor,
    color: s.color,
    border: s.border,
    borderRadius: s.borderRadius,
    fontSize: s.fontSize,
    fontWeight: s.fontWeight,
    lineHeight: s.lineHeight,
  };
}
```

## Table-Specific Checks

For data tables, inspect:

- Whether the source uses native Ant Table pagination or a separate pagination component.
- Whether the table uses `scroll={{ x: 'max-content' }}` behavior via `width: max-content; min-width: 100%; table-layout: auto`.
- Whether row height is fixed or natural.
- Which columns have fixed width and which column absorbs remaining space.
- Whether fixed-right columns are used.
- Header background color and hover/sort active colors.

## Verification Loop

After implementation:

1. Take a screenshot at the same viewport as the reference.
2. Measure any area that looks off.
3. Patch the smallest local cause.
4. Rebuild and recheck.
5. Compare against the reference using a short pass/fail list: header, sidebar, content card, alert, table, pagination, typography, colors, spacing.
6. Do not declare completion if obvious visual differences remain unexplained.

If the result has large structural differences from the screenshot, stop calling it complete. Revert to evidence gathering and rebuild the structure before polishing details.
