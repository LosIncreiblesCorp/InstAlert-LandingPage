# InstAlert Landing Page

![InstAlert](img/instalert-logo.svg)

InstAlert helps local businesses and their staff coordinate safety information. This repository contains the public landing page that introduces the service, explains its plans, and links visitors to the web application.

**Release:** `v3.0.0` · **Team:** LosIncreiblesCorp

- **Landing page:** <https://losincreiblescorp.github.io/InstAlert-LandingPage/>
- **Web application:** <https://instalert-c3f7f.web.app/>
- **Create an account:** <https://instalert-c3f7f.web.app/sign-up>
- **Sign in:** <https://instalert-c3f7f.web.app/sign-in>
- **API documentation:** <https://instalert-backend-yqe9.onrender.com/scalar/>
- **Support:** <mailto:contact@instalert.com>

## What this repository contains

The landing page presents InstAlert to business administrators and operational staff. Its sections cover the product, features, testimonials, plans, team, and frequently asked questions. It also provides language and currency controls, product and team videos, and links to the service documents in the footer.

The landing page is separate from the InstAlert web application and API. Account registration, staff invitations, alerts, maps, notifications, and subscriptions are handled by the linked application and services.

## Features

- Responsive layouts for desktop and mobile screens.
- English and Spanish content, with the selected language remembered in the browser when storage is available.
- Plan prices displayed in PEN or USD.
- Sign-in and sign-up navigation to the web application.
- Embedded product and team videos, with copy-link controls.
- Footer links to the Help Center, Privacy Notice, and Terms of Service PDFs.

## Technology

The site uses HTML5, CSS3, and browser JavaScript. Lucide icons are included locally in `scripts/vendor/lucide.min.js`. There is no frontend framework, package installation, build step, or application runtime dependency.

## Open locally

1. Download or clone this repository.
2. Open the repository folder.
3. Open `index.html` in a modern web browser.

The page uses relative files from this repository and can be previewed directly in the browser. No backend is needed to view the landing page. Sign-in and sign-up buttons navigate to the hosted web application.

## Project structure

```text
index.html                  Landing page content and footer links
styles/main.css             Layout, colors, and responsive styles
scripts/main.js             Navigation, language, pricing, and video actions
scripts/pricing.js          Plan prices shown on the landing page
scripts/site-config.js      Public application and video URLs
scripts/vendor/lucide.min.js Local icon library
img/                        Logo, illustrations, and team images
docs/                       Project documentation
output/pdf/                 Footer PDFs
VERSION                     Current landing page release
```

## Public configuration

Edit `scripts/site-config.js` to change public links or the default language. Authentication buttons use the `auth.signup` and `auth.login` URLs. Product and team video buttons use `videos.product` and `videos.team`.

Only public URLs belong in this file. Do not add passwords, tokens, API credentials, payment secrets, or other private values to browser-visible code.

The HTML loads scripts in dependency order using `defer`: Lucide, pricing data, site configuration, and then the main page script. Preserve this order when changing `index.html`.

## Plans and language

Plan amounts are maintained in `scripts/pricing.js`; plan descriptions and benefits appear in `index.html`. When changing a plan, keep the displayed price, benefits, and English and Spanish text consistent with the application.

English is the default language. Spanish translations are stored in `data-es`, `data-es-alt`, `data-es-label`, and `data-es-title` attributes. The language selector updates the page text and accessible labels. When adding a translation, attach it to the smallest text element possible so the update does not replace nested icons or links.

The displayed PEN and USD amounts are configured separately. The selector does not convert between currencies in real time.

## Footer documents

- [Help Center](output/pdf/instalert-help-center.pdf)
- [Privacy Notice](output/pdf/instalert-privacy-policy.pdf)
- [Terms of Service](output/pdf/instalert-terms-of-service.pdf)

Keep these relative paths and the matching links in the footer synchronized when replacing a document.

## Deployment

This is a static site. Publish the repository root to a static hosting service; no build or `dist/` directory is required. GitHub Pages serves the public landing page at the URL listed above. After publishing, check that images, styles, scripts, PDFs, videos, and sign-in/sign-up destinations load correctly.

## Manual review checklist

- Check navigation and the mobile menu.
- Switch between English and Spanish.
- Switch between PEN and USD and review the displayed plans.
- Open the sign-in and sign-up links.
- Play each video and check its copy-link action.
- Open all three footer PDFs.
- Review desktop and mobile layouts, keyboard navigation, and text zoom.

## GitFlow

| Branch | Purpose |
| --- | --- |
| `main` | Released versions. |
| `develop` | Integration branch. |
| `feature/*` | Product or documentation changes branched from `develop`. |
| `release/*` | Release preparation; merge into `main` and back into `develop`. |
| `hotfix/*` | Urgent fixes branched from `main` and integrated into `develop`. |

Start a feature from an up-to-date `develop` branch:

```bash
git fetch origin
git switch develop
git pull --ff-only origin develop
git switch -c feature/short-description
```

Use a Conventional Commit message that describes the change, then open a pull request to `develop`:

```bash
git add <files>
git diff --cached
git commit -m "feat(landing): describe the change"
git push -u origin feature/short-description
```

The current version is recorded in [`VERSION`](VERSION) and the release tag is `v3.0.0`.

## Related repositories

- [InstAlert web application](https://github.com/LosIncreiblesCorp/Instalert-FrontEnd)
- [InstAlert backend](https://github.com/LosIncreiblesCorp/Instalert-BackEnd)
- [Project report](https://github.com/LosIncreiblesCorp/losIncreibles-project-report)

## Team and credits

LosIncreiblesCorp:

- Jean Fabio Noriega Collado
- Yngrid Nahir Ruiz Villegas
- José Gustavo Asto Jacome
- Simon Calderon Ismael Sebastian
- Sebastián Víctor André Díaz Mendoza

Lucide and other third-party media remain subject to their respective licenses and terms. This repository does not define a general project license; contact the team before redistributing project materials.

For questions about InstAlert or this landing page, email <contact@instalert.com>.
