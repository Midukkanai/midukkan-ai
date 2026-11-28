# MIDUKKAN AI — Public Beta starter (v2)

This is a public-facing web chat starter with a server-side OpenAI integration.

## Run locally
1. Install Node.js 20+.
2. Copy `.env.example` to `.env`.
3. Add your OpenAI API key to `.env` (never put it in `public/index.html`).
4. Run `npm install`.
5. Run `npm start`.
6. Open `http://localhost:3000`.

## Important before public launch
- This is a starter, not a deployed public service.
- API usage is billed according to your provider/account; a free hosting tier does not make AI API calls free.
- Add user authentication, per-user quotas, abuse monitoring, privacy notice, terms, and a content-safety process before opening to everyone.
- Configure hosting with HTTPS and set spending limits/alerts in the AI provider dashboard.
- The included IP-based rate limit is a basic safeguard, not production-grade abuse prevention.
- Never commit `.env` or expose API keys in frontend code.
- Image generation, voice, file uploads, and user accounts are not included yet.

## Deployment
Deploy the Node app to a host that supports persistent Node.js processes and environment variables. Point the domain to that host and enable HTTPS. Static-only hosting cannot run this backend.
