# CraveIn — Responsive Restaurant Landing Page

A modern, fully responsive restaurant landing page built with pure HTML, CSS, and vanilla JavaScript. No frameworks, no libraries — just clean frontend fundamentals.

**Live Demo:** [https://responsive-layout-web.netlify.app/](https://responsive-layout-web.netlify.app/)

---

## About the Project

CraveIn is a food restaurant landing page built as part of the **DecodeLabs Frontend Development Industrial Training — Project 2**. The goal was to master responsive web design using CSS Media Queries, CSS Grid, Flexbox, and fluid units — ensuring the layout works seamlessly across all screen sizes.

The theme is a fictional Delhi-based restaurant with sections for menu, about, reviews, and table reservation.

---

## Features

- **Fully Responsive** — works on mobile (320px), tablet (768px), and desktop (1200px+)
- **Mobile-First CSS Architecture** — base styles target mobile, enhanced via `min-width` media queries
- **Hamburger Navigation** — smooth slide-down mobile menu with open/close animation
- **CSS Grid Layout** — used for hero, menu cards, about section, and reviews grid
- **Flexbox Components** — navbar, buttons, stats bar, card footers, footer
- **Fluid Typography** — `clamp()` used throughout for font sizes and spacing
- **Scroll Animations** — cards fade in using `IntersectionObserver`
- **Image Zoom on Hover** — menu card images scale smoothly on hover
- **Accessible Touch Targets** — all interactive elements are minimum 44×44px (WCAG compliant)
- **Font Awesome Icons** — no emojis, clean SVG icons via CDN
- **Real Food Photography** — images sourced from Unsplash

---

## Tech Stack

| Technology | Usage |
|---|---|
| HTML5 | Semantic structure |
| CSS3 | Responsive layout, animations, media queries |
| Vanilla JavaScript | Hamburger toggle, filter pills, scroll observer |
| Font Awesome 6.5 | Icons (CDN) |
| Google Fonts | Playfair Display + DM Sans |
| Unsplash | Food photography |

---

## Project Structure

```
cravein/
└── index.html      # Single file — all HTML, CSS, JS included
```

---

## Sections

| Section | Description |
|---|---|
| Navbar | Fixed, glassmorphism, hamburger on mobile |
| Hero | Two-column grid, blob image, floating badges |
| Stats Bar | 4 key numbers with Font Awesome icons |
| Menu | Filter pills + responsive card grid with real photos |
| About | Two-column layout with chef photo and feature list |
| Reviews | Dark background testimonial cards |
| Reservation | CTA section with input form |
| Footer | Logo, copyright, nav links |

---

## Responsive Breakpoints

```css
/* Mobile base (default) — 0px and up */

/* Tablet */
@media (max-width: 900px) { ... }

/* Mobile */
@media (max-width: 600px) { ... }

/* Large Desktop */
@media (min-width: 1200px) { ... }
```

---

## PDF Checklist — All Requirements Met

- [x] Meta viewport tag — `width=device-width, initial-scale=1.0`
- [x] Mobile-First Base CSS
- [x] CSS Grid for macro layout
- [x] Flexbox for micro components
- [x] Fluid units — `clamp()`, `rem`, `vw`, `%`
- [x] Hamburger / responsive navigation
- [x] Accessible touch targets — min 44×44px
- [x] Zoom not restricted — WCAG compliant

---

## How to Run Locally

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/responsive-layout-web.git

# Open in browser
open index.html
# OR just double-click the file in your file explorer
```

No build step needed — it's a single HTML file.

---

## Screenshots

> Desktop and mobile views available at the live demo link above.

---

## Author

**Aishi** — BCA Student, Delhi University
Internship Project @ DecodeLabs | Batch 2026

---

## License

This project is open source and available under the [MIT License](LICENSE).
