# Responsive Personal Profile Card — AveFold Assignment

A clean, responsive, single-file personal profile card built for the **AveFold Software Engineer Practical Assignment** using **OpenAI Codex**.

It showcases my profile as a Full-Stack & AI/ML Software Engineer with zero external dependencies, persistent theme switching, clipboard interaction, and accessibility support.

---

## Features

- **Responsive Design:** Adapts smoothly across desktop and mobile viewports (including narrow `<= 420px` screens where action buttons stack cleanly).
- **Light / Dark Mode Toggle:** Uses CSS custom properties (`data-theme="dark"`) with automatic OS preference detection (`prefers-color-scheme`) and persists the user's choice in `localStorage`.
- **One-Click Copy Email:** Copies `jyotikambar145@gmail.com` using the modern Clipboard API with a selection-based fallback (`execCommand`) for non-secure contexts, displaying a live `"Copied!"` toast notification.
- **Accessible & Zero-Dependency:** Semantic HTML, ARIA labels (`aria-pressed`, `aria-live`), visible keyboard focus outlines, and `prefers-reduced-motion` support—all inside a single `index.html` file.
- **Quick Links:** Direct links to GitHub and Portfolio opening safely in new tabs.

---

## Tech Stack

- **HTML5** (semantic markup)
- **CSS3** (custom properties, Flexbox, Grid, media queries)
- **Vanilla JavaScript** (`localStorage`, Clipboard API, DOM manipulation)
- **Tooling:** Built and iterated using **OpenAI Codex**

---

## How to Run Locally

1. Clone or download this repository:
   ```bash
   git clone [https://github.com/jyoti-4735/avefold-profile-card.git](https://github.com/jyoti-4735/avefold-profile-card.git)

Open index.html directly in any modern web browser (no build step or server required).
Testing Checklist
Theme Toggle: Verified switching between light and dark modes, icon/label updates, and persistence across page reloads.
Copy Email: Tested clipboard copy and "Copied!" toast confirmation.
Responsiveness: Checked layout across desktop and mobile (375px–420px) widths with no horizontal overflow.
Keyboard Navigation: Verified Tab focus order and visible focus rings on the theme toggle, Copy Email button, and social links.
Author

Jyoti Kambar — Full-Stack & AI/ML Software Engineer

Portfolio: jyoti-portfolio-seven.vercel.app
GitHub: github.com/jyoti-4735
LinkedIn: linkedin.com/in/jyoti-kambar
Email: jyotikambar145@gmail.com


