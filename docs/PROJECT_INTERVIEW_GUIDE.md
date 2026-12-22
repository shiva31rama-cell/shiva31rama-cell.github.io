# GitHub Portfolio — Project Explanations and Interview Guide

This guide explains the repositories in plain language and gives a truthful way to talk about them in interviews. It is written as a study guide: read a project section, open its source, run the project where possible, and practise explaining one feature without memorising the wording.

## 1. A simple way to explain any project

Use this sequence in an interview:

1. **Problem:** What practical problem or learning goal does the project address?
2. **User:** Who uses it?
3. **Workflow:** What happens from the first screen/command to the result?
4. **Technology:** Why were these tools chosen?
5. **Your implementation:** Which parts of the code handle the key behavior?
6. **Verification:** What tests/build checks did you run?
7. **Limitations:** What is not implemented yet?
8. **Next improvement:** What would you build or refactor next?

A concise answer is stronger when you can open the code and trace the feature.

## 2. Business websites and digital menus

### SRI HASH Jewellers — `sri-hash-jewellers`

**Plain explanation:** A jewellery business website with a customer-facing catalogue and a separate private owner workspace.

**Workflow:** Customer browses reference designs/services and can submit an appointment request or feedback. The request is validated and stored in Cloudflare D1. The owner signs in to review/manage business information and use the Gold Desk for calculations and bill/estimate preparation.

**Technology:** Cloudflare Workers, Workers Static Assets, JavaScript/HTML/CSS, D1 SQL migrations, Wrangler, signed owner sessions and server-side validation/rate limiting.

**Interview point:** Explain the split between public customer routes and owner-protected routes. Show a migration and the authentication helper. The Gold Desk uses entered assumptions; it is not a live gold-market feed or purity certificate.

**Limitations:** R2 media binding is not configured; customer sign-in/Firebase integration is not implemented; no payment/POS/inventory accounting; Google review import needs owner credentials; appointment requests remain pending until confirmed.

### Suprabhath Multi Cuisine Restaurant — `Restaurant-bhimavaram-supra` (private source)

**Plain explanation:** A QR-accessible digital menu for a restaurant, designed for mobile browsing.

**Workflow:** Menu/configuration data is bundled into the React application. Customer opens the static site, browses categories, searches/filters dishes, views item details and uses a local cart preview. Cloudflare Pages serves the built static files.

**Technology:** React, TypeScript, Vite, Tailwind tooling, Oxlint, GitHub Actions and Cloudflare Pages.

**Interview point:** Explain why menu content is kept in `src/data/menu.ts` and restaurant-specific settings in `src/config/restaurant.ts`. Describe the build and deployment workflow.

**Limitations:** This version is a static menu. The local selection does not create a server-side order; payment and live owner editing are not included. The Cloudflare account's live Git connection needs dashboard verification.

### Biryani Spot Digital Menu — `Biryani-Spot-Digital-Menu`

**Plain explanation:** A bilingual digital menu with 113 dishes in 13 categories, prepared for QR-based customer access.

**Workflow:** React renders menu records from a single canonical data file. Customers search, browse categories, filter by food type, review size-based prices and prepare a WhatsApp enquiry. PWA metadata and a service worker support installation and repeat/offline app-shell access.

**Technology:** React, TypeScript, Vite, Tailwind tooling, lucide-react, PWA manifest/service worker, Oxlint, GitHub Actions and Cloudflare Worker deployment configuration.

**Interview point:** Explain the canonical menu data, why specials reference existing menu items, and what the service worker caches.

**Limitations:** No order-confirmation API, payment processing or owner admin panel. WhatsApp opens a message for the customer to review/send; it does not confirm an order.

### Vemparajugari Vantillu — `Vemparaju-gari-vantillu`

**Plain explanation:** One bilingual menu website for two offerings under one brand: restaurant food and traditional pickles.

**Workflow:** Visitor opens the home page, selects Restaurant or Pickles, browses categories, changes Telugu/English display, searches items and opens item details. Language preference is stored locally. PWA metadata and a service worker provide app-shell caching after a successful visit.

**Technology:** React, JavaScript, Vite, CSS, browser local storage, web manifest and service worker.

**Interview point:** Explain how the menu data is separated from UI components and how language choice changes the rendered labels.

**Limitations:** No online order/payment backend. Contact and location details remain placeholders until owner confirmation; do not invent the business address.

### 7 Senses Digital Menu — `7-senses-multi-cusine-restaurant`

**Plain explanation:** A static English/Telugu restaurant menu with separate home, menu, signature-dish and review pages.

**Workflow:** Menu content comes from `menu-data.js`; search and filters operate in the browser; signature dishes are derived from menu markers; language and theme preference are kept in local storage.

**Technology:** HTML, CSS and JavaScript.

**Interview point:** Explain how one menu data source feeds both the main menu and signature-dish view, reducing duplicated records.

**Limitations:** No ordering, payment, POS, admin backend or live Google review API. The official review link stays inactive until confirmed. Final real-device visual QA should be performed.

### Chocodew — The Bakeshop — `Chocodew-premium` (private source)

**Plain explanation:** A premium bilingual digital menu where customers select menu options, save favourites and prepare a list to show a waiter.

**Workflow:** React renders typed menu data; customers search, browse categories, choose size/price variants, save favourites and open a waiter-ready order list. Browser storage supports local persistence.

**Technology:** React, TypeScript, Vite, CSS, lucide-react and Cloudflare Pages-compatible static hosting.

**Interview point:** Explain the menu data model and local order-list workflow. Be ready to discuss maintainability: the entry page loads many auxiliary CSS and JavaScript files alongside React, so consolidating styles and moving behavior into typed React hooks/components is a sensible future refactor.

**Limitations:** The list is not a server-side order; no payment/automatic submission. Favourite data is not cloud-synchronised.

### Venkateswara Book Store Corner — inherited WordPress project

**Plain explanation:** An existing online bookstore website taken over for maintenance and planned updates.

**Technology inherited:** WordPress, WooCommerce, PHP, Razorpay and Hostinger.

**Interview point:** Be accurate about the role. This is continuation/maintenance work, not an original website built from scratch. Explain the existing configuration review and only claim changes that have actually been delivered.

## 3. Software systems

### CyberRakshak — `CyberRakshak`

**Plain explanation:** A cyber-safety education and incident-guidance platform for ordinary users.

**Workflow:** React UI sends requests to an Express API. Authentication middleware protects relevant routes. Controllers coordinate analysis/report workflows; services implement safety logic and optional configured AI-provider interactions; Mongoose stores account/report-related records. Users can learn, take quizzes, inspect suspicious content and submit scam reports.

**Technology:** React, Vite, Node.js, Express, MongoDB/Mongoose, JWT-based auth, server-side AI provider integration, tests, Docker and GitHub Actions.

**Interview point:** Trace one route through frontend → Express route → controller → service/model → response. Explain why API keys remain server-side and why the scanner uses cautious language.

**Limitations:** URL scanning is heuristic and does not query a live reputation provider. Social triage does not prove a live official source check. Reports do not automatically notify authorities/banks. AI guidance is not authoritative. Production deployment/live Mongo persistence need independent verification.

### TripMate — `Tripmate-ai`

**Plain explanation:** A travel-planning prototype that combines itinerary planning, nearby-place discovery, a Local Guide and estimated budgets.

**Workflow:** React handles the interface. Selected location/map/weather operations use open-data providers. The Python FastAPI service connects to local Ollama for supported trip/guide assistance. Guest trips stay in browser storage; cloud sync requires configured Supabase Auth, migrations and row-level security.

**Technology:** React, JavaScript, Vite, Zod, Python, FastAPI, Ollama, Supabase, OpenStreetMap/Overpass, OSRM, Valhalla configuration, Open-Meteo, Docker and GitHub Actions.

**Interview point:** Explain data provenance: live/sourced, saved, estimated, demo and unavailable values should not be mixed. Show how the app avoids inventing fares and bookings.

**Limitations:** No connected commercial booking, seat/room/vehicle inventory or fare provider is integrated. External booking links are handoffs, not booking confirmations. Supabase persistence depends on user-side setup. Public map/weather services can be incomplete or rate limited.

### HostelHub HRMS — `HRMS`

**Plain explanation:** A hostel management application for students and staff, with an ML-assisted maintenance insights module.

**Workflow:** Flutter UI calls a Node/Express API. The API authenticates users, enforces roles and stores hostel data in MongoDB. For authorised maintenance insights, the Node API forwards selected ticket information to a Python FastAPI service. The model uses TF-IDF features and Multinomial Naive Bayes to suggest category/priority.

**Technology:** Flutter/Dart, Node.js, Express, MongoDB, Python, FastAPI, scikit-learn, TF-IDF, Multinomial Naive Bayes, Render, GitHub Pages and GitHub Actions.

**Interview point:** Explain why the Node API owns authentication/database access and the ML service is separate. Discuss precision/recall/F1 and the confusion matrix.

**Limitations:** The included 60-row dataset is synthetic educational data. Metrics do not establish production accuracy. Treat model output as a suggestion for staff review.

### Pharmacy Inventory Management — `PIM`

**Plain explanation:** An inventory prototype for tracking medicine batches, suppliers, stock changes, low-stock levels and expiry dates.

**Workflow:** Admin performs first-time setup, adds suppliers and medicine batches, then staff record stock movements. Dashboard/report views derive low-stock and expiry warnings from stored data.

**Technology:** HTML, CSS, browser JavaScript, Node.js, Express, MongoDB Atlas, Mongoose, bcryptjs, JWT, Helmet, rate limiting and Render configuration.

**Interview point:** Explain why medicine batches are separate records and why a stock movement log is more traceable than silently changing a quantity.

**Limitations:** Educational prototype—not dispensing, prescription, billing or regulatory-compliance software. Current `npm test` is a syntax check, not a behavioral API test suite. The large `app.js` file is a future modularisation candidate.

### Smart Reminder — `smart-reminder`

**Plain explanation:** A React frontend prototype for personal reminders, preferences, mood/context panels and voice-input UI.

**Workflow:** React components render onboarding and dashboard experiences; local storage remembers selected preferences; a browser voice hook uses speech recognition where supported. API helpers point toward a future backend contract.

**Technology:** React 18, Create React App, JavaScript, Tailwind, Axios/Fetch, browser storage and Web Speech API hook.

**Interview point:** Explain component separation and the difference between React state and local storage.

**Limitations:** Backend/database are not present in this repository. Localhost API calls are not portable. No verified cloud sync or production background notification service. The assistant-mode toggle alone is not a working assistant backend.

## 4. Developer tools and learning repositories

### FSD LabHub — `fsd-labhub`

**Plain explanation:** An npm CLI that generates starter folders and editable source files for 18 Full Stack Development lab experiments.

**Workflow:** User selects all/category/single experiment → CLI reads the catalogue → copies the selected template files → optionally installs selected JavaScript project dependencies. MongoDB shell exercises are generated as query files.

**Technology:** Node.js, JavaScript, npm packaging, Express/React/Vite templates, MongoDB query files, automated tests and GitHub Actions.

**Interview point:** Explain scaffolding, the catalogue-to-template mapping, path handling and why a shared npm install is used for multiple generated JavaScript projects.

**Limitations:** Latest repo changes and public npm release version are not automatically the same; verify the published npm version before saying that all recent template changes are available to package users.

### CN Lab Programs Exam — `CN-Lab-Programs-Exam`

**Plain explanation:** A dependency-free Node.js terminal menu for Computer Networks practical exams.

**Workflow:** User selects Java/Python and an experiment; CLI displays aim, algorithm and source; if runnable, it checks the runtime and launches it. Java compile artifacts are put in a temporary directory. Wireshark/Nmap practicals show a procedure because they require external tools.

**Technology:** Node.js built-in modules, JavaScript, JSON catalogue, Python/Java runtimes and npm.

**Interview point:** Explain how the experiment catalogue maps menu choices to source files and how child processes run the selected language.

**Limitations:** It does not install Java, Python, Wireshark or Nmap. Tool-based networking tasks need an authorised lab environment. Only scan systems with explicit permission.

### CN Lab Programs — `CN-lab-programs`

**Plain explanation:** A set of Computer Networks lab implementations in Java and Python.

**Coverage:** Framing, checksum, Hamming code, CRC, ARQ protocols, leaky bucket, routing, Wireshark, Nmap, NS-2 and TCP socket/chat exercises.

**Interview point:** Choose one algorithm, explain the input, algorithm state, output and assumptions. Do not claim the collection is a complete network protocol stack.

### FSD2 Lab Syllabus — `FSD2-LAB-SYLLABUS`

**Plain explanation:** An exam-oriented set of runnable lab examples for Express, React and MongoDB.

**Coverage:** 12 experiment folders, handbook, file path index, run guide and supporting materials.

**Interview point:** Explain an Express request path, a React props/state example and one MongoDB CRUD/index operation. It is a learning repository, not a single production application.

### Pattern-First DSA Course — `Leetcode-problems-of-different-patterns`

**Plain explanation:** A structured DSA study course organised by reusable problem-solving patterns, with Java/Python tracks, test cases and visualisation notes.

**Workflow:** Study a pattern → recognise its clues → trace the invariant → implement in Java/Python → run edge cases → analyse time and space complexity.

**Interview point:** Demonstrate one or two patterns you understand deeply. Explain the invariant and trace an example; do not claim mastery of every catalogue topic just because it is listed.

### ADSA Lab Cycle — `ADSAALabcycle`

**Plain explanation:** A Java algorithms practice collection covering AVL trees, max/min heaps, merge sort, quick sort and N-Queens.

**Workflow:** Compile the Java files and run each standalone console program. The programs demonstrate tree balancing/traversal, heap insertion/removal, sorting and backtracking.

**Technology:** Java and JDK command-line tools.

**Interview point:** Use this repository to explain data structures and algorithms with a small input. Show the AVL rotations, heap property, sorting complexity or N-Queens backtracking.

### GitHub Skills exercise — `skills-introduction-to-github`

**Plain explanation:** A guided GitHub learning exercise that teaches branching, commits, pull requests and merging through GitHub's own workflow.

**Interview point:** Treat this as evidence of GitHub workflow practice, not as a standalone software product built from scratch.

### Smart Reminder placeholder — `FSD-smart-reminder-App`

**Plain explanation:** A placeholder repository that redirects visitors to the actual frontend source repository, `smart-reminder`.

**Interview point:** Do not present it as a separate implemented product; it has no application source on its default branch.

## 5. Repositories with overlapping names or deployment variants

### SRI HASH Jewellers: Worker vs Pages variants

The account contains two separately named repositories:
- `sri-hash-jewellers`: current Worker + Workers Static Assets configuration.
- `sri-hash-jewelleries`: Pages + Pages Functions configuration.

Their Wrangler configurations use the same configured D1 database ID. That creates a real deployment/migration risk: do not apply migrations, reset a database or deploy both variants casually. Decide which hosting architecture is active and verify Cloudflare bindings before further production work. The second repository now has a status note explaining the distinction.

### Smart Reminder: placeholder vs source

`FSD-smart-reminder-App` contains only a pointer README. The working frontend repository is `smart-reminder`. Keep the portfolio link pointed to the source repo.

## 6. How to choose projects for interviews

Choose projects that match the role and be ready to demonstrate the code:

| Interview focus | Strong project to discuss | What to prepare |
| --- | --- | --- |
| React / frontend | Biryani Spot, Suprabhath, Chocodew | Components, state, menu data, responsive design, browser storage |
| Backend / API | CyberRakshak, SRI HASH Jewellers, PIM | Routes, validation, auth, persistence, error handling |
| Cloud / deployment | SRI HASH Jewellers, Biryani Spot, HRMS | Cloudflare/Render workflow, secrets, environment variables, CI |
| Databases | PIM, HRMS, SRI HASH | Schema/collections, migrations, roles, audit trail, safe data handling |
| AI / ML product functionality | TripMate, CyberRakshak, HRMS | Provider boundary, evaluation limits, uncertainty, security |
| DSA / fundamentals | ADSAALabcycle, Pattern-First DSA | Complexity, invariants, recursion, edge cases |
| Developer tooling | FSD LabHub, CN Lab Programs Exam | CLI design, catalogues, templates, child processes, testing |

## 7. A 60-second self-introduction template

> “I am a computer science student interested in building practical software. I have worked on responsive business websites and digital menus, full-stack applications, developer tools and academic programming projects. My main hands-on areas include JavaScript, React, TypeScript, Node.js, Express, Python, Java, MongoDB and cloud deployment workflows. I focus on understanding the problem, structuring the code, testing important behavior and documenting limitations. One project I can explain in detail is [choose one], where I implemented [specific feature] using [technology] and verified it through [actual test/build/demo].”

Replace the bracketed parts with a project you have actually tested. Do not memorise claims you cannot demonstrate.

## 8. Rules for presenting the portfolio honestly

- Never call a static menu a complete order/payment platform.
- Never call a heuristic scanner a guaranteed fraud detector.
- Never present a small synthetic ML dataset as production validation.
- Never present an unfinished frontend prototype as full-stack.
- Never describe an inherited WordPress site as a from-scratch build.
- Do not expose private client source, credentials, personal data or unapproved screenshots.
- Separate product features that use AI/ML from claims about how the source code was produced.
- State what you built, what you tested, what remains incomplete and what you would improve.

## 9. Personal preparation checklist

For each project you plan to discuss:
1. Run it locally or open a verified deployment.
2. Pick one important feature and trace it from UI to data/API.
3. Explain the purpose of each major folder.
4. Know the key dependencies and configuration variables.
5. Run the documented tests/build.
6. Prepare one bug you fixed or one technical trade-off.
7. State two limitations and one practical next improvement.
