# Gaurav Tiwari — Portfolio

A single-page, fully responsive developer portfolio built with vanilla HTML, CSS, and JavaScript — no frameworks, no build step, no dependencies to install.

**Live Demo:** _add your deployed link here (GitHub Pages / Netlify / Vercel)_

![Status](https://img.shields.io/badge/status-live-3ddc97) ![Made with](https://img.shields.io/badge/made%20with-HTML%2FCSS%2FJS-7c81f0)

---

## ✨ Features

- **Animated hero section** with a typing-effect terminal window that renders profile info as JSON
- **Scroll-reveal animations** powered by the Intersection Observer API
- **3D tilt hover effect** on project cards
- **Animated timeline** for work experience with a scroll-triggered draw-in line
- **Fully responsive** — optimized for mobile, tablet, and desktop
- **Dark glassmorphism UI** with an ambient animated gradient background
- Respects `prefers-reduced-motion` for accessibility
- Zero dependencies — just open `index.html` in a browser

## 🗂️ Sections

| Section | Description |
|---|---|
| Hero | Name, role, quick summary, social links |
| About | Key stats and professional summary |
| Tech Stack | Frontend, Backend, Integrations, Tools & Cloud |
| Experience | Timeline of past and current roles |
| Projects | Cards for key projects with links |
| Education | Academic background |
| Achievements | Published apps, packages, open-source work |
| Contact | Email, phone, LinkedIn |

## 🛠️ Tech Stack

- **HTML5** — semantic structure
- **CSS3** — custom properties, keyframe animations, glassmorphism, responsive grid/flexbox
- **Vanilla JavaScript** — Intersection Observer for scroll reveals, typing effect, mobile nav toggle, card tilt interaction

## 🚀 Getting Started

### Run locally
```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
```
Then just open `index.html` in your browser — no build step required.

### Deploy for free

**GitHub Pages**
1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to your default branch (`main`) and root folder
4. Your site will be live at `https://<your-username>.github.io/<your-repo>/`

**Netlify / Vercel**
1. Import the GitHub repo on [netlify.com](https://netlify.com) or [vercel.com](https://vercel.com)
2. No build command needed — set the publish directory to the repo root
3. Deploy

## ✏️ Customization

All content lives in `index.html` — no separate config files. To personalize:

- **Profile info**: edit the hero, about, and terminal-effect JSON lines directly in the HTML/JS
- **Projects & achievements**: update the placeholder links (`example.com`, `github.com/gauravtiwari-dummy`, etc.) with your real URLs
- **Resume download**: point the "Resume ↓" button in the nav to your actual resume PDF
- **Avatar**: replace the "GT" initials avatar with a real photo by swapping the `.avatar` div for an `<img>` tag
- **Colors**: all theme colors are defined as CSS custom properties (`:root` variables) at the top of the `<style>` block — change them in one place to re-theme the whole site

## 📄 License

Free to use and modify for personal portfolio purposes.

## 📬 Contact

- **Email:** gauravtiwari29500@gmail.com
- **Phone:** +91 98961 48837
- **LinkedIn:** [linkedin.com/in/ergauravtiwari](https://linkedin.com/in/ergauravtiwari)
