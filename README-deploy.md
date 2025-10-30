
# Quick Deploy Guides

## Render
1. Create a new Web Service -> Connect GitHub repo.
2. Build Command: `npm run build`
3. Start Command: `npm start`
4. Set environment variables `EMAIL_USER` and `EMAIL_PASS` in the Render dashboard.
5. Deploy.

## Railway
1. Import repo on Railway.
2. Service: Node (root).
3. Set env vars `EMAIL_USER` and `EMAIL_PASS`.
4. Deploy.

## Vercel (frontend) + Railway/Render (backend)
- Deploy `client/` to Vercel (it will detect Vite).
- Deploy `server/` to Railway or Render and set env vars.
- Update Vercel environment variable `VITE_API_BASE` to point to your server URL (e.g., https://your-server.onrender.com).

