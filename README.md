# GameDock: Mobile-Friendly Website (Task 4)

Task 4 of the ELEVATE Labs Web Development Internship: **make an existing desktop page mobile-friendly using CSS media queries.**
The starting point is my Task 1 website, **GameDock** (a fictional PC game store, 15 pages of plain HTML5 and CSS3, no JavaScript). I kept the desktop design and added a dedicated mobile layer to `style.css` so every page works well on phones.

## What I changed
All changes are in the section **"TASK 4: MOBILE-FRIENDLY LAYER"** at the bottom of `style.css`. The HTML already had the viewport meta tag.

| Hint from the task | What I did |
|---|---|
| Identify fixed-width elements / large images | Checked every page at 320, 375, 414 and 768px. Images use `max-width: 100%; height: auto` and `object-fit: cover`. The spec table scrolls inside its own box. |
| Media queries for max-width 768px | `@media (max-width: 768px)` for tablets and large phones, plus `480px` (small phones), `340px` (320px phones) and a landscape-phone query. |
| Stack columns, reduce font sizes | Grids collapse to one column. Headings, paragraphs and section spacing shrink. Footer stacks. |
| Nav menu collapses | Hamburger menu (CSS-only checkbox) at 900px and below. The open menu never gets taller than the screen and scrolls if needed. |
| Test with Chrome DevTools | Tested iPhone SE, iPhone 14 and iPad sizes, portrait and landscape. See screenshots. |
| Fix overflow and scrolling | No sideways page scroll at any width. Store genre chips scroll sideways in one row on phones. |
| Images scale in containers | `aspect-ratio` covers, `max-width: 100%` on all media. |

### Extra mobile improvements
- **Compact game cards on phones (480px and below):** cover on the left, details on the right. The home page is about 30% shorter to scroll.
- **Touch-friendly:** buttons, menu links, chips, footer links and FAQ rows are at least 44px tall.
- **Forms:** 16px text in fields so iPhones do not zoom in when you tap one; buttons are full width.
- **No hover-only effects** on touch screens (`@media (hover: none)`).
- **Safe areas and text size:** `env(safe-area-inset-*)` for notched phones, `text-size-adjust` so phones do not inflate text.

## Key concepts used
Media queries, responsive web design, the viewport meta tag, flexible units (`%`, `rem`, `vw` via `clamp()`), Flexbox, CSS Grid, `aspect-ratio`.

## How to test
1. Open the folder in VS Code and run `index.html` with Live Server (or open it in Chrome).
2. Press **F12**, then **Ctrl+Shift+M** for the device toolbar.
3. Choose iPhone SE / iPhone 14 / iPad, or drag the width through 768px and 480px.

## Files
| File | Purpose |
|---|---|
| `index.html`, `store.html`, `genres.html`, `support.html`, `login.html`, `install.html`, `thanks.html` | Site pages |
| `games/*.html` | 12 game detail pages |
| `style.css` | All styling. Mobile layer is at the bottom. |
| `images/` | SVG cover art |
| `screenshots/` | Desktop, tablet (768px) and mobile screenshots |
| `INTERVIEW-ANSWERS.md` | Short answers to the 10 interview questions |

## Screenshots
**Desktop (1280px)**
![Desktop](screenshots/desktop-full.png)

**Tablet (768px)**
![Tablet](screenshots/tablet-768.png)

**Mobile (375px): home, menu open, store, game page**
![Mobile home](screenshots/mobile-home.png)
![Mobile menu](screenshots/mobile-menu-open.png)
![Mobile store](screenshots/mobile-store.png)
![Mobile game page](screenshots/mobile-game-page.png)

*All game names and prices are fictional and used for demonstration only.*
