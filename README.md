# The Hotel Kyiv — Website and Windows App Download

An Astro hotel website with informational sections, an inquiry form, and a Windows installer download. The website is separate from the desktop hotel management application and does not provide its booking backend.

## Tech stack

Astro 5, TypeScript, Tailwind CSS, Preact, GSAP, and EmailJS.

## Run locally

Install Node.js and npm, then run from the repository root:

```bash
npm install
npm run dev
```

The terminal prints the local URL. Use `npm run build` to check and build the site, and `npm run preview` to inspect the build.

## Inquiry form and download

The contact form uses EmailJS in the browser. Set `PUBLIC_EMAILJS_SERVICE_ID`, `PUBLIC_EMAILJS_TEMPLATE_ID`, and `PUBLIC_EMAILJS_PUBLIC_KEY` for your own EmailJS service in a local `.env` file or deployment environment. Messages cannot be sent without valid values.

The button in `src/components/AppDownload.astro` links to `/downloads/TheHotelKyivSetup.exe`. The installer is stored at `public/downloads/TheHotelKyivSetup.exe` and is copied into the static build. It targets Windows; installation on a particular machine is not verified here.

## Project layout

- `src/pages/` — pages.
- `src/components/` — sections, Preact components, and the form.
- `src/data/` — content for project cards.
- `public/downloads/` — Windows installer.
- `astro.config.mjs` — Astro configuration.

This site is adapted from [ChiragChrg's portfolio](https://github.com/ChiragChrg/portfolio); see [LICENSE](LICENSE) for license terms and attribution.
