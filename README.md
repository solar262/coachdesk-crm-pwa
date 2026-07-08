# CoachDesk CRM — PWA-ready Microsoft Store source

This package is the CoachDesk CRM web app made PWA-ready for Microsoft Store packaging.

## What was added
- `manifest.webmanifest`
- `service-worker.js`
- PWA icons in `/icons/`
- Manifest/service-worker links in `index.html`
- URL shortcuts for dashboard, people and tasks

## Deploy
Upload this folder to Vercel as before. After deployment, test the live URL in Microsoft Edge.

## Microsoft Store package step
Microsoft Partner Center does not accept this source ZIP as the Packages upload. Use the live Vercel URL in PWABuilder or Microsoft PWA packaging tools to generate the `.msix` / `.msixupload` file, then upload that generated file in Partner Center > Packages.

## Reviewer note
No account is required for review. Open the app and the reviewer receives 7 days of full CRM access from first launch. The app includes CRM screens for people, pipeline, tasks, notes and follow-ups. Payment is only required after the trial ends.

## Payment
The lifetime unlock button opens an email request to solardynamics592@gmail.com. Use email requests first. Add Stripe, Lemon Squeezy, Paddle, or app-store payments after traction.
