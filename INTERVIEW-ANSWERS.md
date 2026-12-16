# Task 4: Interview Questions

**1. What are media queries?**
CSS rules that apply only when a condition is true, such as screen width. Example: `@media (max-width: 768px) { ... }` changes the layout on small screens.

**2. Mobile-first vs desktop-first?**
Mobile-first writes the base CSS for phones and adds `min-width` queries to enlarge the layout. Desktop-first writes for large screens and uses `max-width` queries to shrink it. Mobile-first usually gives lighter, simpler CSS for phones.

**3. How do you test responsiveness?**
Chrome DevTools device toolbar (Ctrl+Shift+M), dragging the viewport width, testing real phones through Live Server on the same Wi-Fi, and checking portrait and landscape.

**4. Which units are best for responsive layouts?**
Relative units: `%`, `rem`, `em`, `vw`/`vh`, `fr` and `clamp()`, rather than fixed `px` widths.

**5. What is the viewport meta tag?**
`<meta name="viewport" content="width=device-width, initial-scale=1">` tells mobile browsers to use the real device width. Without it, phones pretend to be about 980px wide and media queries do not work as expected.

**6. How does flexbox help?**
Items can grow, shrink and wrap (`flex-wrap`, `flex: 1`), and `flex-direction` can switch from row to column in a media query.

**7. Absolute vs relative units?**
Absolute units (`px`, `cm`) are fixed. Relative units (`%`, `rem`, `vw`) depend on the parent, root font size or viewport.

**8. How to handle images?**
`img { max-width: 100%; height: auto; }`, `object-fit: cover`, `aspect-ratio`, and `srcset`/`<picture>` for different sizes.

**9. Adaptive vs responsive?**
Responsive layouts flex continuously with the screen width. Adaptive layouts switch between a few fixed layouts at set breakpoints.

**10. CSS grid responsiveness?**
Use `repeat(auto-fit, minmax(250px, 1fr))` for automatic columns, or change `grid-template-columns` inside a media query (for example 3 columns to 1).
