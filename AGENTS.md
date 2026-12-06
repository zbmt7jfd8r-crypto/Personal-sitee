# AGENTS.md

## Scope
One-page personal website, three languages (Kazakh, Russian, English), pink/white sakura theme. Static hosting only (InfinityFree). No backend, no login.

## Commands
- Run: open `index.html` in a browser.
- Check translation keys: every key used in `data-i`, `data-alt`, `data-aria` must exist in `T.kk`, `T.ru` and `T.en`.
- Deploy: upload `index.html` and `photo.jpg` to `htdocs`.

## Conventions
- Semantic HTML, one CSS block, vanilla JS. No frameworks, no CDN scripts, no tracking.
- All text goes into the `T` dictionary, never hard-coded in HTML (except the brand name KBTU and the Korean greeting).
- Colors only through CSS variables in `:root`. Keep the theme light (pink/white).
- Respect `prefers-reduced-motion`. Keep visible focus outlines.
- Typographic quotes and apostrophes in visible text.

## Privacy rules
Never add phone, home address, grades, documents, student ID or email. Contact is the Telegram link only.

## Acceptance criteria
- Site opens over HTTPS, no broken links, photo loads.
- Switching KK / RU / EN changes all text, title, aria labels and `<html lang>`.
- No horizontal scroll from 320 px to 1440 px.
- Body text contrast at least 4.5:1.
- No facts that are not true about the owner.
