# The Hotel Kyiv · Website and App Download

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

An Astro site for a hotel concept with a browser-based inquiry form and a downloadable Windows installer. The site presents the hotel and distributes the installer. Reservations and room inventory are outside its scope.

[Live site](https://thekyivhotel-serm.onrender.com/) · [Releases](https://github.com/andrew-berezovskyi/Hotel-Kyiv-Portal/releases) · [License](LICENSE)

## Features

- Hotel, guest experience and app information with GSAP and Lenis animations.
- A Preact inquiry form collects dates, guest count and a message, then sends them through EmailJS when configured.
- A Windows installer button serves the file stored in [public/downloads](public/downloads/). The repository supplies a Windows executable. No macOS artifact is included.

## Run locally

Use Node.js 22, the version configured by the GitHub workflows, and npm. The install step below matches the existing Render build:

```sh
npm install
npm run dev
```

Use the local URL printed by Astro. The dev script allows network access to the dev server via Astro's `--host` option. Run `npm run build` for Astro type checking and a static build, then `npm run preview` to inspect it. Pull requests run the same static build in GitHub Actions without publishing a release.

### Configure inquiries

Set the following names in a local `.env` file or in the deployment environment. Use values from your own EmailJS account.

| Variable | Purpose |
| --- | --- |
| `PUBLIC_EMAILJS_SERVICE_ID` | EmailJS service ID |
| `PUBLIC_EMAILJS_TEMPLATE_ID` | EmailJS template ID, using `from_name`, `from_email` and `message` |
| `PUBLIC_EMAILJS_PUBLIC_KEY` | Client-side EmailJS public key |

Astro exposes values prefixed with `PUBLIC_` to the browser. Use only browser-safe values here. Valid EmailJS configuration is required to send an inquiry.

## Project structure

- [src/pages](src/pages/) contains the landing page and project routes.
- [src/components](src/components/) contains site sections, the app download button and the form.
- [src/data](src/data/) contains content for the project cards.
- [astro.config.mjs](astro.config.mjs) configures the Astro 5 site, Preact integration, Tailwind CSS 3 and asset compression. The source uses TypeScript.
- [release.yml](.github/workflows/release.yml) runs Semantic Release on pushes to `main`. GitHub releases track the website package and are separate from the Windows installer served by the site.

## Related project and credits

The [Hotel Kyiv MVC showcase](https://github.com/andrew-berezovskyi/Hotel-Kyiv-Showcase) is a separate presentation demo implemented in ASP.NET Core.

The site is adapted from [ChiragChrg's portfolio](https://github.com/ChiragChrg/portfolio).

## License

The existing [MIT License](LICENSE) records ChiragChrg’s copyright notice for the upstream template and applies to the MIT-licensed code. The Windows installer, PDFs, fonts, images, logos, and other third-party materials are governed by their own permissions. See [Third-party notices](THIRD_PARTY_NOTICES.md).
