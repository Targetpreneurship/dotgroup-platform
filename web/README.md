# DOTGROUP homepage — Stage 2 preview

This directory contains the Stage 2 official homepage build as a local, dependency-free static site.

**Status:** Preview build. No live DNS, production deployment, payment or production database change has been made. The original logo has not been supplied; the site uses a clearly marked placeholder.

## Files

- `index.html` — page structure and content.
- `styles.css` — responsive design, branding, animations and layout.
- `script.js` — loading-screen hide, mobile navigation, header state, scroll reveal and year.
- `assets/logo-placeholder.svg` — temporary globe-and-arrow placeholder mark.
- `assets/favicon.svg` — simplified favicon placeholder.

## Preview

From this directory:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

There is no build step, package installation or external runtime dependency. The page uses local HTML, CSS and JavaScript only.

## Placeholder content

- **Logo:** `assets/logo-placeholder.svg` is a temporary globe-and-arrow placeholder. Replace it only after the original asset is supplied and approved. Do not distort or approximate the original.
- **Mission and motto:** use the proposed Stage 1 wording. Confirm or revise before final launch.
- **Announcements:** currently preview/placeholder entries. Replace with approved announcements before live use.
- **Contact:** email, phone and office details are placeholders. Replace with approved official details.
- **Service stages:** reflect the current roadmap. Do not present Stage 3–6 services as live.

## Accessibility and behavior

- Semantic landmarks, headings and skip link.
- Keyboard-operable mobile menu and visible focus states.
- Responsive layout from small phone widths through desktop.
- `prefers-reduced-motion` support for animations and smooth scrolling.
- The loading screen fades automatically and has a CSS fallback; it does not block the page indefinitely.
- No authentication form or credential collection is included. Login/registration entry points lead to the central member-access explanation.

## Deployment

No deployment is configured. Live DNS, TLS/production routing and deployment require explicit approval. Keep this preview separate from production until the required approvals and checks are complete.

## Security notes

- Do not add secrets, API keys or private credentials to this site.
- Do not add a form that collects member credentials before the central identity service is approved.
- Keep external dependencies minimal; this preview intentionally has none.
