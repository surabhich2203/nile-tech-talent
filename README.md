# Nile Tech & Talent Solutions
React 18 + Vite responsive recruitment website. Requires Node.js 18+ (Node 22 recommended).

## Run locally

```sh
npm install
npm run dev
```

Open the URL printed by Vite (normally http://localhost:5173).

## Production build

```sh
npm run build
npm run preview
```

Deploy the generated `dist/` directory to a static hosting provider.

## Customize
- `src/data.js`: services, industries and navigation.
- `src/App.jsx`: home page sections and image URLs.
- `src/styles.css`: colors, spacing and responsive layout.
- `src/components/Header.jsx`: logo and navigation.
- `src/components/Enquiry.jsx`: employer, candidate and contact forms.

## Before launch
The company copy, logo and service categories are provisional. Verify them and add real contact details, a privacy policy, and actual vacancies. Images are externally hosted Unsplash photos; replace with approved local assets for production. Forms export local JSON drafts only; no backend, email delivery or resume upload is implemented. The resume file name alone is included in the draft. Add secure server-side validation, storage, consent and retention controls before accepting personal information. This is a source project, not a deployed site.
