# Arnav Kumar Portfolio Website

This repository contains a static multi-page portfolio website for Arnav Kumar. It is designed to work for job applications, PhD outreach, and general professional sharing without requiring a build step.

## What the site covers

- AI product engineering and internal tools
- agentic systems, LLM workflows, and applied AI builds
- selected public and sanitized private project case studies
- research interests and SSRN papers
- resume and contact information

## Files

- `index.html` for the home page
- `about.html`, `projects.html`, `research.html`, `resume.html`, `contact.html`
- project detail pages for individual case studies
- `styles.css` for shared styling
- `script.js` for light interaction
- `assets/me-image.png` for the portrait image
- `resume.pdf` for the downloadable resume and `cv.pdf` as a compatibility copy

## Local preview

Open `index.html` directly in a browser for a quick preview.

For a local static server, you can also run:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## GitHub Pages deployment

1. Push the contents of this folder to the target repository.
2. In GitHub, open repository settings.
3. Enable GitHub Pages and choose the branch and root folder that contain these static files.
4. Save the settings and wait for the site to publish.

## Content updates

- Replace `resume.pdf` when you have a newer resume and update `cv.pdf` if you want to keep older links working.
- Update public repo links if project visibility changes.
- Add sanitized screenshots or diagrams later if you want stronger visual proof on project pages.
- Keep private project descriptions high-level and sanitized.

## Safety note

Do not commit secrets, internal credentials, private API keys, private company screenshots, or unsanitized proprietary details.
