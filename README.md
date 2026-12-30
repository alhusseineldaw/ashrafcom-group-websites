# ASHRAFCOM Group Websites

Multi-brand corporate websites for ASHRAFCOM Group, built with a shared component system so every group company gets a consistent, fast and responsive web presence while keeping its own identity.

## Overview
A single codebase powers multiple brand websites. Brand name, logo, colors, navigation and contact details live in configuration, so launching or updating a company site does not require duplicating pages.

## Features
- Multi-brand configuration (name, colors, logo, contact, social links)
- Responsive layouts for mobile, tablet and desktop
- Shared components: header, hero, services, about, projects, contact, footer
- Contact / enquiry form with validation
- SEO-friendly semantic HTML and meta tags
- Fast static pages with no build step required

## Tech Stack
- HTML5, CSS3 (custom properties for brand theming), Vanilla JavaScript
- Deployable on GitHub Pages, Netlify, Vercel or any static host

## Project Structure
```
index.html      # Landing page rendering the selected brand
styles.css      # Shared styles + brand theme variables
app.js          # Brand configuration and rendering logic
README.md
```

## Getting Started
```bash
git clone https://github.com/alhusseineldaw/ashrafcom-group-websites.git
cd ashrafcom-group-websites
# open index.html in a browser, or serve it:
python3 -m http.server 8000
```
Then visit http://localhost:8000 and switch brands with the brand selector.

## Configuration
Edit the `BRANDS` object in `app.js` to add a company: name, tagline, primary color, services and contact details. The page re-themes automatically.

## Roadmap
- CMS-driven content per brand
- Arabic / English bilingual pages (RTL support)
- Analytics and lead tracking per company

## Author
Alhussein Eldaw — Rawabi Systems, Muscat, Oman
GitHub: https://github.com/alhusseineldaw
