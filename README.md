# Saurabh Kumar Tiwari — Data Analytics Portfolio

## Run locally
1. Install Node.js (LTS).
2. Open this folder in VS Code / terminal.
3. Run `npm install`.
4. Run `npm run dev` and open the local URL printed by Vite.
5. To create a production build, run `npm run build`.

## Included profile assets
- `public/profile.webp` — replace with your own approved portrait (keep the same filename, or update `src/App.tsx`).
- `public/resume.pdf` — replace with your latest resume PDF (keep the same filename).

## Personal links and contact
Profile URLs, email, phone and Credly certificate links are configured in `src/App.tsx`. Update them there if they change. The contact form currently opens the visitor's email application; it does not submit to a server.

## Certificates
The two certificate cards link to the supplied Credly public badge URLs. The labels follow the certificate names listed in the supplied resume; check each public badge page to ensure the issuer/title match before publishing.

## Design notes
The site includes a subtle animated ambient gradient, rotating orbital accents around the portrait, and a pulsing availability indicator. Animations respect `prefers-reduced-motion` for accessibility. Dashboard figures are illustrative demo data, not claimed business results.

## Deploy to Vercel
1. Push this project to a GitHub repository.
2. Import the repository in Vercel.
3. Framework preset: Vite; Build command: `npm run build`; Output directory: `dist`.
4. Deploy.
