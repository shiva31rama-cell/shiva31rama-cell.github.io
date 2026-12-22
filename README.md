# Rama / Builds — Developer Portfolio

A static, responsive portfolio for **Manda Tirumala Shiva Rama Krishna Gupta**, focused on business websites, digital menus, custom web applications and practical software systems.

**Website repository:** `shiva31rama-cell/shiva31rama-cell.github.io`  
**Expected GitHub Pages URL:** https://shiva31rama-cell.github.io/

## Purpose

This portfolio is designed for business owners and prospective clients. It presents selected work by project type, explains what each implementation actually contains, distinguishes public source from private client work, and makes it easy to enquire about a new project.

The portfolio deliberately avoids presenting every repository as production software. Prototype status, private-source status, incomplete integrations and important limitations are disclosed where relevant.
The portfolio uses a text-led project list rather than fabricated interface mockups. Where client source is private, request permission before sharing screenshots or live demonstrations.

## Featured work

### Business websites and customer experiences

- **SRI HASH Jewellers** — customer-facing jewellery website and authenticated owner workspace for catalogue, appointments, services, gallery, feedback and reporting; includes a gold calculator and bill-generation workflow. Cloudflare R2 media storage is not configured in the documented implementation.
- **Suprabhath Digital Menu** — React and TypeScript restaurant menu with category browsing, search, dietary filters, item details and a local cart preview. The described version does not include online checkout, payment processing or server-side order submission. Source repository is private.
- **Biryani Spot Digital Menu** — 113 menu entries across 13 categories, bilingual display, search, dietary filters, Half/Full pricing and PWA/offline app-shell support.
- **Vemparajugari Vantillu** — restaurant and pickle catalogue in one bilingual experience, with item details, search, install metadata and an offline app-shell fallback.
- **7 Senses Digital Menu** — static English/Telugu menu with 251 listed rows across 32 categories, predictive search, food filters, signature-dish discovery and four selectable themes. It does not include ordering, payment or an admin backend. The source repository is public; client assets and business details should still be shared in line with the owner's approval.
- **Chocodew — The Bakeshop** — premium bilingual menu with keyboard-assisted search, sticky category navigation, size selection, favourites and a waiter-ready order list. It does not process online payments or submit orders automatically. Source repository is private.\n- **Venkateswara Book Store Corner** — an existing WordPress e-commerce website taken over for maintenance and planned updates. Its inherited stack includes WooCommerce, PHP, Razorpay and Hostinger; this is continuation work, not a from-scratch build.

### Software systems

- **CyberRakshak** — cyber-safety learning and incident-triage application with authentication, AI-assisted guidance, message/URL triage, reporting and educational workflows. Scanner results are guidance, not definitive fraud determinations; URL analysis is heuristic rather than a live reputation check.
- **Kids World Workforce** — attendance workflow with selfie evidence, server-side geofence checks, secure sessions and reports. It does not perform automated facial identity matching or liveness detection; production deployment still requires environment and device verification.

### Academic and educational systems

- **HostelHub — HRMS** — Flutter application with Node/Express API, MongoDB and a Python FastAPI ML service using TF-IDF and Multinomial Naive Bayes for maintenance-ticket classification.
- **Pharmacy Inventory Management** — educational full-stack prototype for medicine batches, expiry tracking, suppliers, stock movements, low-stock alerts and audit history. It is not a dispensing, billing or regulatory-compliance system.

## Design update

The visual style is intentionally restrained and personal: warm neutral colours, readable system typography, clear project descriptions and no invented product screenshots. It is designed to feel like an independent developer's portfolio rather than a software template.

## Engineering approach

A project may involve several layers beyond the visual interface:

1. Information architecture and reusable content models.
2. Customer journeys, responsive layouts and practical interactions.
3. Form validation, API boundaries, authentication and data persistence where needed.
4. Build verification, deployment configuration, documentation and handover.

Not every project uses every layer. Each featured project is described according to its documented scope rather than implying that all capabilities are present everywhere.

## Inherited project work

**Venkateswara Book Store Corner** is an existing WordPress e-commerce website that I have taken over for maintenance and planned updates. The inherited stack includes WordPress, WooCommerce, PHP, Razorpay and Hostinger. My role is to review the existing setup and handle agreed maintenance, content updates and feature changes where client access permits. This is a continuation of an inherited implementation, not an original from-scratch build. Its existing structure and configuration need to be understood before making changes.

Private client projects are identified as private. Their source code is not linked publicly; walkthroughs or screenshots should be shared only where the client has approved disclosure.

## Services

- Business websites and responsive storefronts.
- QR digital menus and bilingual catalogues.
- Booking, enquiry and business workflow interfaces.
- Custom web applications, dashboards and API/database integration.
- Website improvements and maintenance.
- **Google Ads campaign setup and local promotion:** campaign planning, keyword research, Search ad copy, location targeting and conversion-measurement setup.

Google Ads media spend is paid separately by the client to Google. Campaign performance depends on the offer, market, landing page, budget and other factors; clicks, leads and sales are not guaranteed. The portfolio owner does not claim Google Partner status or Google certification.

## Technology areas

HTML, CSS, JavaScript, React, TypeScript, Node.js, Express, Python, Flutter, MongoDB, Cloudflare Workers/Pages, Git and GitHub.

## Local preview

No package installation is required. From the repository directory, run a local static server, for example:

```bash
python -m http.server 5500
```

Then open `http://localhost:5500` in a browser.

## Deploy with GitHub Pages

1. Open the repository settings.
2. Go to **Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch `main` and folder `/(root)`, then save.
5. After GitHub Pages finishes publishing, open `https://shiva31rama-cell.github.io/`.

The site uses relative paths for its local CSS, JavaScript and favicon assets. No build step is needed.

## Contact

Phone / WhatsApp: `+91 89855 79991`  
Email: `tirumalamanda31@gmail.com`  
GitHub: https://github.com/shiva31rama-cell  
LinkedIn: https://www.linkedin.com/in/tirumala-manda-983993336

## Maintenance checklist

- Keep project descriptions aligned with the current repository README and implementation status.
- Do not expose private repositories, client credentials, customer data, secrets or unpublished business information.
- Ask clients before publishing their logos, screenshots, names or private project details.
- Update the selected-work count and category filters whenever a project card is added or removed.
- Re-check mobile layout, keyboard navigation, links and the deployed Pages site after edits.

## Project interview guide

For simple explanations of the portfolio projects, their workflows, technology choices, current limitations and interview talking points, see [docs/PROJECT_INTERVIEW_GUIDE.md](docs/PROJECT_INTERVIEW_GUIDE.md).
