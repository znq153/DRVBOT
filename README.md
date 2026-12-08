# WallSpectrum Auto (server-side fetch, scan, demo trade)

## Setup
1. Deriv: revoke the old token, create a new one (and an App ID).
2. Firebase: new project, Realtime Database. Keep the rules locked and use a database secret in the URLs.
3. GitHub: new PRIVATE repo, push these files.
4. Render: new Web Service, build `npm install`, start `npm start`.
5. Cron job: GET `https://YOUR-APP.onrender.com/ping` every 5 minutes.

## Render environment variables
- `ADMIN_KEY` long random string; the UI asks for it when you change settings or amount
- `DERIV_APP_ID`, `API_TOKEN` Deriv credentials (demo account is the only one used)
- `AUTO_TRADE` `true` to place trades; leave unset for the first test
- `STAKE` (default 1), `MAX_LOSS` daily limit (default 10)
- `SETTINGS_FB_URL` `https://YOUR-DB.firebaseio.com/settings.json?auth=SECRET`
- `TRADE_FB_URL` `https://YOUR-DB.firebaseio.com/trade.json?auth=SECRET`
- `DEV_SECRET` 16+ characters, for the patch tool at `/dev`
- `GH_TOKEN`, `GH_REPO` (owner/repo), `GH_BRANCH` so patches survive redeploys

`engine.js` is a copy of the UI's scan logic: change both together.
