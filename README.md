# ACR Engineering — Official Website

**Live site:** https://acrengineeringph.com

Single-page website for ACR Engineering, a structural engineering and design firm in Iloilo City, Philippines. Hosted on GitHub Pages from the `main` branch (root folder) with a custom domain.

## 📁 File structure

```
acr-engineering-website/
├── index.html            ← The whole site (HTML, CSS and JavaScript in one file)
├── images/               ← Logo, project photos (WebP) and the social share image
│   ├── logo.webp
│   ├── og-cover.jpg      ← Preview image for Facebook / Messenger / LinkedIn links
│   ├── proj-*.webp       ← Full-size project photos
│   └── proj-*-800.webp   ← Smaller versions for the project gallery
├── favicon.png           ← Browser tab icon
├── apple-touch-icon.png  ← iPhone / iPad home-screen icon
├── robots.txt            ← Tells search engines they may index the site
├── sitemap.xml           ← Page list for Google Search Console
├── CNAME                 ← Custom domain: acrengineeringph.com
└── README.md             ← This file
```

## 🔧 Updating the website
1. Edit the files locally (or on GitHub).
2. Commit the change.
3. Push to `main`. GitHub Pages redeploys automatically within 1–2 minutes.

> The repository is **public**: everything committed here can be seen by anyone.

### Adding a project
1. Save a landscape photo (about 1600 px wide) as `images/proj-6-<name>.webp`, plus an 800 px version as `images/proj-6-<name>-800.webp`.
2. In `index.html`, add an entry to the `projects` list in the Projects script (type, name, location, year/status, description, tags, image paths).

## ✉️ Contact form
The contact form is powered by **Formspree** (form ID `xnjrvkdr`). Submissions are sent to `acr.engineering10@gmail.com`.

## 🔎 Search engines
- Page title, description, Open Graph / Twitter preview tags and LocalBusiness structured data are in the `<head>` of `index.html`.
- To appear in Google faster, add the site in [Google Search Console](https://search.google.com/search-console) and submit `https://acrengineeringph.com/sitemap.xml`.

## 📱 Browser support
Chrome / Edge, Safari, Firefox (latest) and mobile browsers (iOS Safari, Chrome Android).

---
*Built with HTML, CSS and JavaScript · © ACR Engineering · All rights reserved*
