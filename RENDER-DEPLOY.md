# Deploy Fluxora on Render

## Local upgrade (Windows PowerShell)
Stop the old Node server. Back up your existing `.env` and `data` directory while the server is stopped (include SQLite WAL/SHM files if present). Extract this ZIP to a new folder, copy your existing `.env` and `data` into it, then run `npm ci`, `npm run typecheck`, and `npm run dev` using Node 22 or newer. Keep the existing tunnel running if testing locally. Open the dashboard, toggle both themes, search/filter invoices, edit a draft, and check the connector page. Rotate any exposed connector token there and reconnect Claude. Run `$env:MCP_URL="YOUR_PRIVATE_MCP_URL"; npm run test:mcp` (this creates/modifies test invoices).

## Permanent deployment
1. Create a private GitHub repository and push the extracted project root (the folder containing package.json and render.yaml). Never commit `.env`, data, or tokens. Example:
   ```powershell
   git init
   git add .
   git commit -m "Fluxora dashboard redesign"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/fluxora.git
   git push -u origin main
   ```
2. Sign in at https://dashboard.render.com/ and choose New > Blueprint. Connect the repository and review the proposed service and persistent disk before approving charges. The included render.yaml requests a paid Starter web service and 1 GB disk mounted at `/data`. Free services do not support persistent disks; do not use ephemeral storage for the final submission.
3. Deploy. Render generates session and cron secrets and supplies RENDER_EXTERNAL_URL. The app uses this as APP_URL unless you explicitly set APP_URL to your public HTTPS URL. Confirm DATABASE_PATH=/data/chaseit.db. The default production configuration disables the public demo seed; sign up for your own account. If a demo account is needed, set SEED_TEST_ACCOUNT=true and a strong private SEED_PASSWORD before first boot; share credentials privately with reviewers only.
4. Open your Render URL + `/healthz` and confirm `{"ok":true}`. Open the root URL, sign up/log in, and create an invoice. Redeploy once and verify it persists.
5. Open Connect to Claude, copy the new Render MCP URL, replace the old Cloudflare connector in Claude, and test creation, update, listing, reminders and paid status. Do not publish test invoices to real clients.
6. Optional email: configure RESEND_API_KEY and verified EMAIL_FROM in Render. Without them, reminders are logged only. Scheduler runs hourly while the service is running. Existing logged reminders are not automatically replayed.
7. For later UI changes, commit and push to the same repository. Render can auto-deploy while retaining the disk and domain. No Cloudflare tunnel is required.

## Data and verification limits
This archive contains source, not your local SQLite database. A new Render service starts with an empty database; recreate demo invoices there. If existing invoices must be migrated, use a consistent SQLite backup and an authorized transfer to the mounted disk while the app is stopped. Do not upload the database to GitHub. Dependency versions and lockfile are retained from the working original; the previously reported Zod advisory still needs review (`npm audit`). The build/runtime and remote MCP tests must be run on your machine or Render because dependency installation was unavailable in the preparation environment.
