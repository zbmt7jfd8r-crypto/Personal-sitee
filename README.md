# Personal website of Airina Suleimenova

Static personal website (Kazakh / Russian / English) for the Software Engineering course, TSIS #01.

- Live site: https://airina.freedev.app/
- Hosting: InfinityFree (free hosting and free subdomain, HTTPS)
- Stack: one `index.html` (semantic HTML, CSS, vanilla JavaScript). No frameworks, no external scripts.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole site: layout, styles, translations (`T` dictionary) and language switcher |
| `photo.jpg` | Own photo of the owner (cropped waist-up, metadata removed) |
| `AGENTS.md` | Instructions for AI coding assistants |
| `docs/*.mmd` | Mermaid source of the UML diagrams |

## Run locally

Open `index.html` in a browser. No build step.

## Deploy

Upload `index.html` and `photo.jpg` to the `htdocs` folder (InfinityFree File Manager).

## How languages work

All visible text lives in the `T` object in `index.html` under `kk`, `ru`, `en`. Elements use `data-i="key"`. `setLang()` fills the text, `<html lang>`, page title, meta description and aria labels. The chosen language is saved in `localStorage` (optional).

## Privacy

Published: name, KBTU major and year, school, interests, activities, plans, Telegram link.
Not published: phone, address, grades, documents, student ID, email.

## Licenses

- Code: MIT License (original work, AI-assisted with Claude).
- Photo: owner's own photo, all rights reserved.
- No third-party libraries, icons or web fonts (system fonts only).
