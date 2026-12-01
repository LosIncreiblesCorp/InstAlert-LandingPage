# InstAlert Landing Page

InstAlert connects local businesses and their authorized staff with tools for coordinating safety information. This repository contains the public website that introduces the service, explains its plans, and routes visitors to the web application.

**Landing Page release:** `v3.0.0`

## Live services

- **Landing Page:** <https://losincreiblescorp.github.io/InstAlert-LandingPage/>
- **InstAlert Web Application:** <https://instalert-c3f7f.web.app/>
- **Create an account:** <https://instalert-c3f7f.web.app/sign-up>
- **Sign in:** <https://instalert-c3f7f.web.app/sign-in>
- **Backend API documentation:** <https://instalert-backend-yqe9.onrender.com/scalar/>
- **Support:** <mailto:contact@instalert.com>

## About InstAlert

InstAlert is a web platform for commercial security coordination. Administrators can set up a business, manage staff memberships and invitations, maintain emergency contacts, and manage a subscription. Operational staff can review nearby alerts, submit incident information, use the panic workflow, view maps and risk information, and manage notifications. Administrative and operational dashboards present information relevant to each account.

The platform supports account-based access for business administrators and employees. Invitations are tied to their intended recipients and business memberships. Alert and location information is shown to authorized users and recipients needed for the relevant safety-coordination features.

## Website features

- Responsive product, company, plan, testimonial, and FAQ sections.
- English and Spanish content with a saved language preference.
- Plan cards with a PEN/USD display control.
- Login and sign-up buttons linked to the InstAlert web application.
- Product and team video links.
- Downloadable Help Center, Privacy Notice, and Terms of Service PDFs in the footer.

## Technology

The landing page is a static site built with HTML, CSS, and vanilla JavaScript. It uses Lucide icons and does not require a bundler or frontend framework.

Public links for authentication and videos are maintained in `scripts/site-config.js`. Keep credentials, API secrets, private keys, and payment-provider secrets out of this repository and out of browser-visible configuration.

## Run locally

Open `index.html` in a modern web browser. The page uses relative HTML, CSS, JavaScript, image, and PDF files from this repository; it does not require Python, Node.js, a package manager, a build step, or other application runtime dependencies.

## Repository structure

```text
index.html                  Landing page markup and footer links
styles/                     Responsive styles and visual components
scripts/main.js             Language, pricing display, navigation, and CTAs
scripts/site-config.js      Public application and video links
img/                        Logo and page images
docs/                       Supporting project documents
output/pdf/                 Footer PDFs
```

## Footer documents

- [Help Center](output/pdf/instalert-help-center.pdf)
- [Privacy Notice](output/pdf/instalert-privacy-policy.pdf)
- [Terms of Service](output/pdf/instalert-terms-of-service.pdf)

These documents describe InstAlert's accounts, business and staff access, emergency contacts, alerts, maps, notifications, and subscriptions. The Privacy Notice also explains the categories of information and service providers involved in operating the site and application.

## Deployment

The site is published as static content through GitHub Pages. Keep asset and document links relative to the repository root so they work under the project-site path. Verify the footer PDFs and the sign-in/sign-up destinations after publishing a release.

## Project contact

For questions about InstAlert or this website, contact [contact@instalert.com](mailto:contact@instalert.com).
