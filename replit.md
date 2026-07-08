# Mahkhbo

A privacy-first communication platform — currently in early frontend development.

## Project overview

Mahkhbo (from the Hebrew *machbo* — a hiding place) is a minimalist, privacy-focused communication platform being built incrementally. This stage contains only the visual frontend foundation: a landing page and an About page.

Future stages will add authentication, private messaging, notifications, settings, educational content, and additional pages.

## Stack

| Layer | Technology |
|-------|-----------|
| Frontend framework | React 18 + Vite 5 |
| Routing | React Router v6 |
| Styling | CSS Modules + CSS custom properties |
| Fonts | Inter (Google Fonts) |

## How to run

```bash
npm run dev     # dev server on port 5000
npm run build   # production build
npm run preview # preview production build locally
```

## Project structure

```
src/
  components/
    layout/       Navbar (sticky header, theme toggle, about nav link)
    ui/           Button (reusable, variant/size props)
    character/    Character (SVG humanoid mascot — "Him")
  context/        ThemeContext (dark/light mode, persisted to localStorage)
  pages/          Landing, About
  styles/         global.css (CSS custom properties, reset, typography)
App.jsx           Route config + ThemeProvider
main.jsx          React entry point
index.html        Shell
```

## Design decisions

- **Dark / light mode** — persists to `localStorage`; respects `prefers-color-scheme` on first visit.
- **CSS Modules** — all component styles are scoped to avoid collisions as the project grows.
- **CSS custom properties** — all theme tokens live in `:root` / `[data-theme]` blocks inside `global.css`; changing a value propagates everywhere.
- **Mobile-first** — breakpoints use `max-width` overrides; base styles target small screens.
- **Character SVG** — inline SVG in `Character.jsx`; scales via `viewBox`, no external assets needed.

## User preferences

- Clean, modular, maintainable code — every component reusable.
- Minimalist design with generous whitespace.
- No placeholder ads, no filler content.
- Slightly sarcastic, self-aware, humorous tone in copy — never childish.
- Honest about current limitations (no E2E encryption, etc.).
