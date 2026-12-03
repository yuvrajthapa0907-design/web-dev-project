# Skillnest – Online Learning Platform

**Capstone – Responsive Website Project (Web Dev I, Lab Assignment 5)**
**Theme:** Online Learning Platform
**Built with:** HTML5 and CSS3 only (Flexbox + Grid), no JavaScript

Skillnest is a responsive landing page for a fictional online learning platform. It shows course cards, testimonials, pricing plans and a contact form.

## 📌 Project Information

| Field | Details |
|---|---|
| **Student Name** | Yuvraj Thapa |
| **Roll Number** | 2601730215 |
| **Course** | B.Tech CSE (AI/ML) — Section F |
| **University** | K.R. Mangalam University, Sohna, Gurugram, Haryana |
| **Instructor** | Ansari Muddassir |
| **Assignment** | Web Development I — Lab 5 (Capstone Project) |
| **Project Theme** | Online Learning Platform |
| **GitHub Repo** | [github.com/yuvrajthapa0907-design/web-dev-project](https://github.com/yuvrajthapa0907-design/web-dev-project) |

## Sections implemented

| Section | What it contains |
|---|---|
| Header / Nav | Skip-to-content link, SVG logo, internal navigation links, Login / Sign Up buttons, hamburger menu on small screens (CSS only) |
| Hero | Headline, tagline, search form, quick stats, illustration, slide-up and floating animations |
| Popular Categories | 8 category cards in a CSS Grid |
| Featured Courses | Filter sidebar (`<aside>`, visual only) and 6 course cards (`<article>`) in a Grid |
| How It Works | 3 numbered steps (ordered list) and an FAQ accordion built with `<details>` |
| Testimonials | 3 learner reviews with `<blockquote>` and avatars |
| Pricing | 3 plans (Starter, Pro, Teams) with the Pro plan highlighted |
| Contact | Form with labels, placeholders, `required` fields, select, textarea and checkbox, plus contact details |
| Footer | Navigation links, contact links, SVG social icons, copyright |

## Layout techniques

- **CSS Grid:** category, course, step, testimonial and pricing layouts, the hero, the contact section and the footer.
- **Flexbox:** header, navigation, buttons, card internals, search bar and form fields.
- **CSS variables** in `:root` for colors, fonts, spacing, radius and shadows.
- **Relative units:** `rem`, `em`, `%` and `clamp()` for fluid type.
- **Semantic HTML5:** `header`, `nav`, `main`, `section`, `article`, `aside`, `figure`, `blockquote`, `footer`.

## Breakpoints

| Breakpoint | Behaviour |
|---|---|
| ≥ 1400px | Larger root font size and a wider container |
| ≤ 1024px | Tighter navigation and a 2-column footer |
| ≤ 768px (tablet) | Single-column grids, stacked header with hamburger menu, 2-column categories |
| ≤ 480px (mobile) | Smaller root font, stacked search bar, single-column footer |

## Visual polish

- Poppins (headings) and Inter (body) from Google Fonts.
- Hover effects with `transition: all 0.25s ease` on cards, buttons, links and social icons.
- Keyframe animations: hero `slideUp` and the floating hero illustration.
- Reduced-motion support via `prefers-reduced-motion`.

## Accessibility

- Every image has a descriptive `alt`, and decorative icons use `aria-hidden`.
- Every form field has an associated `<label>`.
- `aria-label` is used on navigation, the menu toggle and social links.
- Visible focus outlines and a skip link.

## Project structure

```
skillnest/
├── index.html
├── style.css
├── README.md
└── images/
    ├── hero.svg
    ├── course-*.svg
    └── avatar-*.svg
```

All images are lightweight local SVGs, so the site works offline (apart from the Google Fonts).

## How to run

1. Download or clone this repository.
2. Open `index.html` in any modern browser (double-click it).
3. Resize the window to see the responsive layout.

**GitHub Pages (optional):** Settings → Pages → Deploy from branch `main` / root. Add your link here: `https://<your-username>.github.io/<repo-name>/`

## Screenshots

### Desktop

![Skillnest desktop homepage](screenshot-desktop.jpg)
