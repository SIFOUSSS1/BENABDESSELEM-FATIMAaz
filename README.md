# FATIMA ZOHRA BEAUTY STORE — V10.0 (Enzonic Generic Node.js Server)

This ZIP is prepared for **Enzonic's Generic Node.js server**, not Enzonic Deploy Functions.
It runs as one long-lived Express process and uses the server's writable project storage for the JSON database and uploaded product images.

## Important: free-plan uptime

Enzonic's free Generic Node.js plan is free without a payment card, but it requires a **Keep online/check-in at least once every 7 days**. It is therefore not guaranteed unattended 24/7. Enzonic lists Always On as a paid add-on. Do not mistake this for Enzonic Deploy Functions: Functions are not a suitable drop-in replacement for this app's writable JSON database and image uploads.

Official plan and setup information:
- https://www.enzonic.com/g/nodejs-generic
- https://enzonic.com/nodejs

## Deploy steps

1. Create an account at Enzonic and open the control panel.
2. Create a **Node.js Generic Server** using the free plan (subject to capacity). Do not choose Functions / Enzonic Deploy.
3. Select Node.js **22**.
4. Upload this ZIP using the panel's file manager or SFTP, then extract it into the server's project/root directory. `package.json` and `server.js` must be in that root.
5. Set the install command to `npm install`.
6. Set the start command to `npm start`.
7. Add the environment variables listed below in the panel.
8. Start the server and inspect the console. The app listens on `SERVER_PORT`, then `PORT`, then local fallback `3000`, and binds to `0.0.0.0`.
9. Open the assigned server URL followed by `/health`. It should return `{"ok":true,"service":"fatima-zohra-beauty-store"}`.
10. Open `/` for the shop and `/admin.html` for the admin panel.
11. Use the panel's **Keep online** control at least once every 7 days on the free Generic Node.js plan.

## Required environment variables

Set these in Enzonic's environment/settings panel. Do not upload real secrets in the ZIP.

- `NODE_ENV=production`
- `ADMIN_USERNAME` — choose a private admin username.
- `ADMIN_PASSWORD` — choose a unique strong password; do not use the example value.
- `SESSION_SECRET` — at least 32 random characters.

Optional:
- `STORE_PHONE=0797992393` — public store contact phone.
- `STORE_DATA_DIR` — set only if Enzonic explicitly gives you a persistent writable data mount path. Otherwise leave unset.
- `STORE_UPLOADS_DIR` — set only if Enzonic explicitly gives you a persistent writable uploads mount path. Otherwise leave unset.

The panel-provided `SERVER_PORT` or `PORT` should be used automatically. Do not hard-code a port from another server.

## Data and uploaded images

- JSON database: `data/store.json`
- Product images uploaded through Admin: `data/uploads/`
- The server checks that both folders are writable before starting.
- Back up `data/` regularly using Enzonic's file manager/SFTP or backup feature.
- When updating the application, do not delete or replace the existing `data/store.json` or `data/uploads/` folder. Upload the new application files while preserving those data files.
- Do not use a deployment mode whose filesystem is read-only or reset between invocations.

## Admin access

Open `https://YOUR-ENZONIC-SERVER-ADDRESS/admin.html` and sign in using the `ADMIN_USERNAME` and `ADMIN_PASSWORD` environment values.

## Local testing

1. Install Node.js 22.
2. Run `npm install`.
3. Copy `.env.example` to `.env` and set private values.
4. Run `npm start`.
5. Open `http://localhost:3000` and `http://localhost:3000/admin.html`.

## V10.0 Enzonic compatibility changes

- Reads Enzonic's `SERVER_PORT` as well as the common `PORT` variable.
- Binds the HTTP server to `0.0.0.0`.
- Pins the runtime to Node.js 22 (`.nvmrc` and `package.json`).
- Keeps JSON data and uploaded product images in writable server storage and checks write access at startup.
- Uses signed cookie sessions; production startup requires unique admin credentials and a 32+ character session secret.
- Handles `SIGTERM` and `SIGINT` for cleaner panel restarts.
- Includes explicit free-plan check-in and backup guidance.
