# Accessible CSS‑only Multi‑Layer Dropdown

This package contains a **pure HTML + CSS** dropdown menu that supports multiple levels. It uses semantic `<details>/<summary>` elements for native toggling and keyboard accessibility—no JavaScript required.

## Highlights
- Valid, semantic HTML5 and modern CSS (W3C‑friendly).
- Keyboard‑accessible: focus `summary`, toggle with **Enter/Space**, Tab through links.
- Multi‑layer: nest additional `<details>` for deeper levels.
- Touch/mouse friendly with large tap targets.
- DRY CSS using custom properties and shared selectors.
- Responsive: dropdowns become inline stacked menus on narrow screens.

## Files
- `index.html` – demo page with the menu.
- `styles.css` – styling for the menu and page chrome.

## How it works
- Each dropdown is a `<details>` with a `<summary>` label and a child `<ul class="submenu">`.
- CSS shows the submenu when `details[open]` is true.
- Nested `<details>` inside submenu list items create additional layers (fly‑out panels on wide screens).

## Accessibility notes
- `<summary>` is focusable and operable via keyboard by default.
- We avoid redundant ARIA where native semantics suffice.
- Focus outlines are visible (`:focus-visible`), and motion is minimized for reduced‑motion users.
- Color contrast favors readability; uses `color-scheme` for OS‑level dark/light awareness.

## Validate
Run your favorite validator (e.g., W3C HTML/CSS validator) against `index.html` and `styles.css`—no external libraries are used.

## Customize
- Edit CSS variables in `:root` for colors, spacing, radius, and shadows.
- Add or remove menu levels by duplicating a `<li><details>…</details></li>` block.

