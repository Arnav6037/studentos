# StudentOS — zero-cost web MVP

A static, installable Progressive Web App (PWA) starter designed to be hosted free on GitHub Pages.

## Features
- Responsive desktop and mobile interface
- Task creation, completion and deletion
- Daily study block planner
- Focus timer with completed-session count
- Notes with local create/delete
- Guided study checklist (local template, **not live AI**)
- Browser local storage and basic offline shell caching
- Privacy notice draft

## Run locally
Open `index.html` in a browser for basic testing. For service worker/offline install features, serve it over localhost:
- With Python installed: `python -m http.server 8000`
- Open `http://localhost:8000`

## Publish free with GitHub Pages
1. Create/sign in to a GitHub account.
2. Create a **public** repository named `studentos` (or another name).
3. Upload all files in this folder to the repository root.
4. Open repository **Settings → Pages**.
5. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. Wait for the Pages deployment. GitHub will show the exact public URL in Settings → Pages.
7. Open that URL on Android Chrome. Use browser menu → **Add to Home screen** / **Install app** if offered.

GitHub's free plan generally supports Pages for public repositories. Confirm current GitHub terms and account eligibility. Do not upload API keys or private user data to the repository.

## Before public launch
- Replace the support-email placeholder in `privacy.html`.
- Add a real operator/contact identity and publish accurate privacy/terms.
- Test on several Android browsers and desktop sizes.
- Check accessibility, keyboard navigation and data deletion behavior.
- Confirm the name and logo are available to use; StudentOS may conflict with existing marks.
- Ask real target users outside your class groups to test it; do not buy reviews or fake installs.
- This MVP does not have cloud backup, account sync, live AI, payments or guaranteed revenue.
- GitHub Pages hosts a website/PWA, not an Android Play Store APK. Play Store release is a separate later process with current developer-account requirements and fees.

## Monetisation approach
Do not add subscriptions until you have evidence of repeated use and a valuable paid feature. This version has no payments or ads. Do not put an AI API secret in client-side JavaScript. A live AI tutor requires a secure backend and may create ongoing costs.
