CBAT TRAINER — FIRST WEB RELEASE
================================

CONTENTS
- index.html: your original CBAT Trainer app, with PWA metadata and service-worker registration added.
- manifest.webmanifest: installable web-app settings.
- sw.js: basic offline app-shell caching.
- icons/: SVG and PNG app icons for browser and iPhone compatibility.

RUN LOCALLY
For a quick preview, open index.html in a browser. For install/offline testing, serve this folder over HTTPS or localhost (service workers do not work from file://).

FREE HOSTING OPTION: GITHUB PAGES
1. Create a GitHub account if you do not already have one.
2. Create a new public repository named cbat-trainer (or another name you prefer).
3. Upload the contents of this folder, keeping the folder structure intact.
4. In repository Settings > Pages, choose Deploy from a branch, select main and /(root), then Save.
5. GitHub will provide a public website URL. Test that URL on your phone.

INSTALL ON IPHONE
Open the hosted site in Safari > Share > Add to Home Screen > Add.

IMPORTANT PRODUCT NOTES
- This first release is a static website/PWA. No App Store developer account is required to host it.
- Scores, XP and progress are stored in the user's browser localStorage. They do not sync between devices and may be lost if browser data is cleared.
- Claude-powered interview feedback and Claude dictation are optional integrations and will not be available on a normal hosted website unless separately rebuilt with a secure backend. The app includes a fallback quick-check experience.
- Do not put API keys or payment secrets in index.html. Any paid/premium access must be enforced server-side; hiding premium buttons in front-end code is not secure.
- This is independent, unofficial practice material, not an RAF product or an official representation of CBAT. Review all question content, accessibility, privacy wording and accuracy before charging users.
