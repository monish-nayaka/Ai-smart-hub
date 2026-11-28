# AI Smart Hub — first version

A responsive, single-page website with six browser-based starter tools:
- AI Notes Maker
- Text Summarizer
- Email Writer
- Quiz Generator
- Business Idea Generator
- Social Caption Writer

## Important
This is a working front-end prototype. The tools use local templates and basic text processing in the browser; they do **not** connect to a live AI model yet. Do not describe them as powered by a live AI service until you add a secure backend and connect an AI API. Never place a secret API key in `index.html` or other public frontend code.

## Run locally
1. Extract the ZIP.
2. Open `index.html` in a modern browser.
3. No installation or build step is required.

## Publish free with GitHub Pages
1. Create/sign in to a GitHub account.
2. Create a new **public** repository, for example `ai-smart-hub`.
3. Upload `index.html` to the repository's top level (and this README if you like).
4. Open the repository's **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch **main** and folder **/(root)**, then Save.
7. Wait for GitHub Pages to publish. Your site URL will look like:
   `https://YOUR-USERNAME.github.io/ai-smart-hub/`

GitHub may take a few minutes to publish. The exact menu labels can change.

## Next upgrade: real AI
To make outputs genuinely AI-generated, build a small server-side API endpoint (for example with a provider's supported serverless hosting), store the API key as a server-side environment secret, and call that endpoint from the website. Add rate limits, usage limits, privacy information, and abuse protection before making it public. Check the AI provider's current pricing and age/account requirements before using an API.

## Before launch
- Replace `hello@example.com` in the Contact link with an email address you control, or remove the link.
- Add your own privacy policy and terms if you collect personal data, use analytics, accounts, payments or third-party AI APIs.
- Test on mobile and desktop.
