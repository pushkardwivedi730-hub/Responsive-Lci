# Lakshaya Computer Institute — Responsive Website

> A modern, fully responsive website for **Lakshaya Computer Institute**, New Delhi — built with HTML5, CSS3, Bootstrap 5 and vanilla JavaScript.

[![Live Website](https://img.shields.io/badge/Live%20Website-Visit%20Site-0d6efd?style=for-the-badge&logo=githubpages&logoColor=white)](https://pushkardwivedi730-hub.github.io/Responsive-Lci/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3.8-7952B3?style=flat-square&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

---

## 🌐 Live Demo

**Website:** https://pushkardwivedi730-hub.github.io/Responsive-Lci/

**Repository:** https://github.com/pushkardwivedi730-hub/Responsive-Lci

---

## 📖 About the Project

**Lakshaya Computer Institute** is a computer training institute located in Chanakya Place,
New Delhi. This project is the institute's responsive website — designed to present its
courses, faculty, infrastructure, placement partners and student work on every screen size.

The page is built as a single-page website with a Bootstrap carousel, custom CSS layouts and a
small amount of vanilla JavaScript for the mobile navigation and the student-projects slider.
All fonts, icons and framework files are stored **locally** inside the repository, so the site
does not depend on external CDNs.

---

## ✨ Features

- **Fully responsive layout** — tailored for desktop, tablet and mobile with custom media queries
- **Bootstrap 5 carousel** — seven banner slides on the home page
- **Sticky navigation bar** — with a hamburger menu on small screens
- **Six diploma course cards** — course overview, duration, tools and module details
- **Faculty introduction** — profile of the institute's mentor and teaching experience
- **Infrastructure gallery** — nine photographs of the institute
- **Placement partner wall** — logos of hiring partners
- **Student projects slider** — horizontal image gallery with previous/next controls
- **Student review cards** — testimonials from former students
- **Contact section** — Google Maps embed, click-to-call phone links and email
- **Enquiry form UI** — name, phone and address fields (front-end only)
- **Local assets** — Bootstrap, Font Awesome and the Archivo/Inter fonts are bundled in the repo
- **Custom favicon** — uses the institute logo

---

## 🎓 Courses Covered

| Course | Main modules |
| --- | --- |
| **Web Designing** | UX research, UI design, HTML5, CSS3, responsive design, JavaScript/jQuery, WordPress, hosting and SEO |
| **Digital Marketing** | SEO, web analytics, Google Ads, social media marketing, email and e-commerce marketing |
| **Graphic Design** | Computer fundamentals, MS Office, PageMaker, CorelDraw, Photoshop and printing/scanning |
| **Video Editing** | Sound Forge, Adobe Premiere Pro, After Effects, VFX, Combustion and Toon Boom |
| **e-Accounting** | Tally ERP, BUSY, GST, TDS/TCS, income-tax returns and online statutory filing |
| **MIS (Management Information System)** | Advanced Excel, Access, dashboards, VBA, SQL and PowerPoint |

Each course is presented as a **12-month diploma programme** with a module-wise breakdown.

---

## 🛠️ Tech Stack

| Technology | Usage |
| --- | --- |
| **HTML5** | Page structure and semantic content |
| **CSS3** | Custom styling, layouts, typography and animations |
| **Bootstrap 5.3.8** | Responsive grid, carousel and utility classes (bundled locally) |
| **Font Awesome 7.2.0** | Icons (bundled locally) |
| **JavaScript (ES6)** | Mobile nav toggle and student-projects slider |
| **Archivo / Inter** | Local variable fonts loaded with `@font-face` |
| **Google Maps Embed** | Institute location map |
| **GitHub Pages** | Live hosting |

---

## 📁 Project Structure

```text
Responsive-Lci/
├── index.html                      # Complete single-page website
├── style.css                       # Main styles, fonts and components
├── media.css                       # Responsive breakpoints
├── javascript.js                   # Mobile menu + projects slider
├── Images/                         # Banners, gallery, logos and student work
│   ├── top-banner-img1.jpg … img7.jpg
│   ├── Ins-infra-1.jpg … Ins-infra-9.jpg
│   ├── logo.png
│   ├── 1.png … 14.png              # Placement partner logos
│   └── student_projects/
│       └── p-1.jpg … p-6.jpg
├── bootstrap-5.3.8-dist/           # Local Bootstrap CSS and JS
├── fontawesome-free-7.2.0-web/     # Local Font Awesome icons and webfonts
├── Archivo,Inter/                  # Local Archivo and Inter font files
├── Archivo,Inter.zip               # Archived copy of the fonts
├── .gitignore
├── LICENSE                         # MIT License
└── README.md                       # Project documentation
```

---

## 📄 File Overview

| File / Folder | Description |
| --- | --- |
| `index.html` | The complete website: navigation, Bootstrap carousel, course cards, faculty section, infrastructure gallery, placement partners, student projects, reviews, Google Map, contact details and enquiry form. |
| `style.css` | Core design file — resets, `@font-face`, navbar, carousel, course cards, galleries, review cards, contact section and footer. |
| `media.css` | Responsive rules for screens up to 1280px, 991px and 767px, plus a min-width 768px block. Controls the mobile menu, stacked layouts and image sizes. |
| `javascript.js` | Adds the mobile hamburger-menu toggle and scrolls the student-projects slider left/right using the arrow buttons. |
| `Images/` | All local photography and branding: top banners, infrastructure photos, placement logos, institute logo and student project screenshots. |
| `bootstrap-5.3.8-dist/` | Local copy of Bootstrap 5.3.8 CSS and JavaScript (used for the grid and carousel). |
| `fontawesome-free-7.2.0-web/` | Local copy of Font Awesome 7.2.0 — icons and webfonts. |
| `Archivo,Inter/` | Archivo and Inter variable font files. `style.css` loads the Archivo variable font for headings and navigation. |
| `Archivo,Inter.zip` | Zipped archive of the font files (kept for reference). |
| `.gitignore` | Excludes logs, environment files, build folders, OS junk and Windows shortcuts from Git. |
| `LICENSE` | MIT License for the source code. |
| `README.md` | This documentation file. |

---

## 🚀 Run Locally

No build tools, package manager or installation is required.

```bash
# 1. Clone the repository
git clone https://github.com/pushkardwivedi730-hub/Responsive-Lci.git

# 2. Enter the project folder
cd Responsive-Lci
```

Then open `index.html` in any modern browser.

> **Important:** keep the folder structure exactly as it is — all images, fonts, Bootstrap and
> Font Awesome files are loaded through relative paths.

**Optional:** use the VS Code **Live Server** extension for auto-reload while editing.

---

## 🌍 Deployment

The website is deployed with **GitHub Pages** from the `main` branch:

1. Push the latest changes to `main`.
2. GitHub Pages rebuilds the site automatically.
3. Live URL: **https://pushkardwivedi730-hub.github.io/Responsive-Lci/**

To view or change the hosting settings: **Repository → Settings → Pages**.

---

## 🎨 Customisation

| What to change | Where |
| --- | --- |
| Course names, modules and duration | `.container-box .box` cards inside `index.html` |
| Banner slides | Bootstrap carousel at the top of `index.html` |
| Colours, fonts and spacing | `style.css` |
| Responsive behaviour | `media.css` (edit the relevant breakpoint) |
| Mobile menu and project slider | `javascript.js` |
| Address, phone numbers and email | `#api` contact section in `index.html` |
| Map location | Google Maps `<iframe>` inside `#api` |

---

## 📞 Institute Contact

- **Address:** L-36, 1st Floor, Main 40 Ft Road, Chanakya Place Part II, Tuesday Market, Near New Jagdamba Sweet, New Delhi – 110059
- **Phone:** [09313736198](tel:9313736198) · [09871596882](tel:09871596882)
- **Email:** [info@lakshayacomputerinstitute.com](mailto:info@lakshayacomputerinstitute.com)

---

## 📜 License

The source code in this repository is available under the [MIT License](LICENSE).

The Lakshaya Computer Institute name, logo, photographs and course content belong to the
institute. The website footer credits **Mwebx** for the original design.

---

## 👤 Maintainer

**Pushkar Dwivedi**

- GitHub: [@pushkardwivedi730-hub](https://github.com/pushkardwivedi730-hub)
- Project: [Responsive-Lci](https://github.com/pushkardwivedi730-hub/Responsive-Lci)
- Live Site: [pushkardwivedi730-hub.github.io/Responsive-Lci](https://pushkardwivedi730-hub.github.io/Responsive-Lci/)
