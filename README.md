<div align="center">

# Personal Portfolio Website

A clean, minimal, and fully responsive personal portfolio website built using only HTML, CSS, and JavaScript — no frameworks required.

<h2>
  <a href="https://shahnaim.vercel.app/">naimshah.in</a>
</h2>

</div>

---

## Overview

This is a production-ready static portfolio website designed to showcase professional identity, technical skills, educational qualifications, project work, and contact information. It is built as a single-page application (SPA-like experience) using vanilla web technologies so it can be hosted anywhere — GitHub Pages, Vercel, Render, Netlify, Cloudflare Pages, or any static hosting.

**Target use case:** Developers / designers / engineers who want a fast, lightweight, no-build-step portfolio to present themselves to recruiters, clients, and open-source communities.

**What it solves:**
- Zero-config portfolio with no build tools or dependencies
- Works offline-first on every static server
- SEO-ready with meta tags, Open Graph, Twitter cards, sitemap and robots.txt
- Accessible and mobile-first responsive design

---

## Features

- ✅ Fully responsive layout (mobile, tablet, desktop)
- ✅ Mobile navigation with hamburger toggle
- ✅ Dark / Light theme toggle with `localStorage` persistence
- ✅ Typing animation on hero subtitle
- ✅ Interactive project cards with badges
- ✅ Collapsible skills section (toggle via JS)
- ✅ Education qualification timeline
- ✅ Working contact form powered by Formspree with success/error alerts and input validation
- ✅ Scroll-spy active nav link highlighting
- ✅ Scroll-to-top button
- ✅ Header shadow on scroll
- ✅ Scroll reveal with smooth anchor navigation
- ✅ 3D tilt effect on hero/blob image (Tilt.js)
- ✅ Swiper carousel (Swiper.js) — includes navigation + pagination
- ✅ Custom 404 page with redirect links
- ✅ Favicon + social media links
- ✅ SEO meta tags, canonical URL, Open Graph, Twitter card
- ✅ `sitemap.xml` + `robots.txt` for search engines

---

## Tech Stack

### Frontend
- HTML5 (semantic markup)
- CSS3 (custom properties / CSS variables, grid, flexbox, media queries)
- Vanilla JavaScript (ES6+)
- [Google Fonts — Poppins](https://fonts.google.com/specimen/Poppins)

### Frontend Libraries (CDN)
- [jQuery](https://jquery.com/) — for input border validation
- [Swiper.js](https://swiperjs.com/) — portfolio carousel
- [Typed.js](https://github.com/mattboldt/typed.js/) — typing animation
- [Tilt.js (jQuery)](https://github.com/gijsroge/tilt.js) — 3D tilt effect
- [Unicons (Iconscout)](https://iconscout.com/unicons) — UI icon set
- [Font Awesome](https://fontawesome.com/) — icon toolkit

### Backend / Server
None — this is a **fully static site**. No backend is required.

### Database
None. All content is hard-coded in the HTML.

### Authentication
None.

### Infrastructure / Services
- [Formspree](https://formspree.io/) — handles contact form submissions (POST endpoint in the form `action`)
- [Google Analytics (gtag.js)](https://developers.google.com/analytics) — optional visitor analytics
- Hostable on: **GitHub Pages / Vercel / Render / Netlify / Cloudflare Pages / any static host**

---

## Project Architecture

```
Browser (Client)
  │
  ├─ Request → /index.html
  │    └─ Static response (HTML + CSS + JS from CDN / local assets)
  │
  ├─ User submits contact form
  │    └─ POST → Formspree API (3rd party) → email / dashboard
  │
  └─ User visits any unknown route
       └─ 404.html
```

Because this is a 100% static website, there is no server, API layer, or database in this repository. All interactivity runs in the browser using the bundled JS files. External services are only invoked for contact-form delivery and analytics.

---

## Folder Structure

```
naim/
├── assets/
│   ├── css/
│   │   ├── style.css                  # All custom styles + dark-theme vars
│   │   └── swiper-bundle.min.css      # Swiper carousel styles
│   ├── img/                           # Icons, logos, about, blob, favicon
│   └── js/
│       ├── main.js                    # Core interactivity (nav, theme, skills, swiper, form, etc.)
│       ├── 404-error.js               # 404 page script
│       ├── typed.js                   # Typing animation library
│       ├── tilt.jquery.min.js         # 3D tilt library
│       ├── jquery.min.js              # jQuery
│       └── swiper-bundle.min.js       # Swiper carousel library
├── .gitignore
├── 404.html                           # Custom not-found page
├── index.html                         # Main portfolio page (single page)
├── README.md
├── robots.txt
└── sitemap.xml
```

---

## Installation

This project has **no dependencies to install** and **no build step**. It is plain static HTML/CSS/JS.

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
```

### 2. Serve the project locally

Because some browsers restrict `file://` URLs (for fonts, CDN scripts, Formspree POST), you should serve the folder with a small static server instead of double-clicking `index.html`.

**Option A — Python 3 (built-in):**
```bash
python -m http.server 5500
```
Then open: http://localhost:5500

**Option B — Node.js (http-server):**
```bash
npx http-server . -p 5500
```

**Option C — VS Code:**
Use the *Live Server* extension and click "Go Live".

### 3. Configure environment / integrations

There is no `.env` file needed. Update the following directly in the source:

| Where | What to change |
|---|---|
| `index.html` line 450 | `action="https://formspree.io/f/XXXXXXX"` → your own Formspree endpoint |
| `index.html` line 34 | `G-Q55ZCQXDWJ` → your own Google Analytics Measurement ID (or remove the whole `gtag` block if you don't want analytics) |
| `sitemap.xml` | Update `loc` URLs to your actual deployed domain |
| `robots.txt` | Update sitemap URL to match your domain |
| `index.html` (meta tags, title, nav, content) | Replace "Naim Shah", social links, email, projects, skills, etc. with your own |

---

## Usage / Customization

Everything visible on the page lives inside `index.html`. Here are the sections and where to edit them:

| Section | HTML ID |
|---|---|
| Home / Hero | `#home` |
| About | `#about` |
| Skills | `#skills` |
| Qualifications | `#qualification` |
| Projects | `#projects` |
| Contact | `#contact` |
| Footer | `<footer class="footer">` |

**Theme colors** are controlled via CSS variables in [assets/css/style.css](file:///c:/Users/DELL/Desktop/naim/assets/css/style.css#L3-L46):
```css
--first-color: #00d4ff;
--first-color-second: #002024;
```

**Typing animation strings** live in [assets/js/main.js](file:///c:/Users/DELL/Desktop/naim/assets/js/main.js#L223-L231):
```js
var typed = new Typed(".type", {
  strings: ["Full-stack ", "UI/UX Designer", "MERN · Next.js · TypeScript"],
  ...
});
```

---

## Pages / Routes

| File | Route | Purpose |
|---|---|---|
| `index.html` | `/` | Main single-page portfolio |
| `404.html` | `/*` (host-dependent) | Custom 404 error page with navigation back to home |

---

## Scripts / Interactivity (main.js)

| Code block | What it does |
|---|---|
| `handleSubmit` | Submits contact form via Formspree and shows toast-style alerts |
| Input border handlers | Adds `.valid` / `.invalid` / `.focusIn` states on form inputs |
| Nav menu toggle | Opens / closes mobile nav; auto-closes after link click |
| Skills | Toggle `.skills_open` on skill header click |
| Qualification tabs | Switch between Education / Work views (Education is active by default) |
| Swiper | Portfolio carousel with loop + navigation + pagination + wheel + keyboard |
| `scrollActive()` | Adds `.active-link` to nav link of the section currently in viewport |
| `scrollHeader()` | Adds `.scroll-header` shadow to navbar after 80 px scroll |
| `scrollUpfunc()` | Shows scroll-to-top button after 560 px |
| Theme toggle | Toggles `.dark-theme` on body; persists choice in `localStorage` under `selected-theme` |
| Typed | Hero typing animation |

---

## Deployment

Because this is a pure static site, deployment is zero-config on all major hosts:

### Vercel
```bash
# install Vercel CLI (optional): npm i -g vercel
vercel
```
No build command needed, output directory is the project root `.`.

### GitHub Pages
1. Push repository to GitHub.
2. Go to **Settings → Pages**.
3. Source: `Deploy from a branch` → branch `main` / folder `/ (root)`.
4. Your site will be live at `https://<user>.github.io/<repo>/`.

### Netlify
Drag-and-drop the folder into Netlify Drop, or connect the repo and set:
- Build command: *empty*
- Publish directory: `.`

### Render
Create a **Static Site**, point to the repo, set:
- Build command: *empty*
- Publish directory: `.`

---

## SEO / Search Readiness

Files included out of the box:
- `sitemap.xml` — list of URLs for crawlers
- `robots.txt` — crawler rules + sitemap location
- Meta tags in `<head>` of `index.html`:
  - description / keywords / author
  - Open Graph (Facebook, LinkedIn, WhatsApp preview)
  - Twitter card
  - Theme color
  - Canonical URL

---

## Browser Support

All modern browsers (Chrome / Edge / Firefox / Safari). Uses:
- CSS variables (IE11 not supported)
- Flexbox / Grid
- Standard ES6+ (no Babel / polyfills included)

---

## License

You are free to fork, modify, and use this project as a template for your own portfolio.
