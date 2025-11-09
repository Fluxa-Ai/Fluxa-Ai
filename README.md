# Fluxa-AI — Live Website
Static site for your AI automation course with live Stripe checkout links.

## Pages
- `index.html` — Sales landing page
- `pricing.html` — Packages with live Stripe buttons
- `course.html` — Curriculum
- `success.html` — Post-checkout thank-you (optional)

## Deploy
- GitHub repo → Netlify: Import from Git, no build command, publish dir `/`.

## Stripe Redirect
Optional: in Stripe Payment Links, set Success URL to your deployed `success.html` page.
