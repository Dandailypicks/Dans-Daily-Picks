# Dan's Daily Picks Creator Dashboard

Private Node.js dashboard for AI-assisted pick drafting and publishing.

Render settings: Node runtime, root directory creator-dashboard, build command npm install, start command npm start, health check /healthz.

Required environment variables: ADMIN_PASSWORD, SESSION_SECRET, GITHUB_TOKEN (fine-grained token with Contents read/write access to Dandailypicks/Dans-Daily-Picks), OPENAI_API_KEY. Optional: GITHUB_REPO, GITHUB_BRANCH, OPENAI_MODEL.

The public GitHub Pages site remains unchanged. Publishing appends a reviewed pick to the existing dan-picks.json. Never commit secrets.
