# cPanel Deployment

This app is a Node.js + Express + Vite application. It cannot run on plain static or PHP-only hosting. Your cPanel account needs the Node.js app feature, which is usually exposed as `Setup Node.js App` or `Application Manager`.

## 1. Prepare the files locally

Run:

```bash
npm install
npm run build
```

You have two valid upload options.

### Option A: upload the full project source

Upload the full project except `node_modules/` and `.git/`. This is the simplest option if you want cPanel to run `npm install` and `npm run build`.

### Option B: upload only the production bundle

If you already ran the build locally, upload these items to your cPanel application directory:

- `dist/`
- `package.json`
- `package-lock.json`
- `app.js`
- `app_wrapper.cjs`

With this option, you do not need to run `npm run build` again on cPanel unless you upload source files too.

## 2. Create the Node app in cPanel

In cPanel:

1. Open `Setup Node.js App`.
2. Create a new application.
3. Choose a Node.js version that supports modern ESM and `fetch` natively. Node 20 is the safest target for this project.
4. Set the application root to the folder you uploaded.
5. Set the application URL to your domain or subdomain.
6. Set the application startup file to `app.js`.
7. If your host throws `ERR_REQUIRE_ESM` on startup, switch the startup file to `app_wrapper.cjs` if their Node.js app panel allows a custom startup file.

## 3. Install dependencies and build

In the cPanel terminal, or through the Node app interface if it exposes an NPM install button, run:

```bash
npm install
```

If you uploaded the full project source, also run:

```bash
npm run build
```

## 4. Configure environment variables

Add these environment variables in the Node.js app settings:

- `APP_BASE_URL`
- `DATABASE_URL`
- `SESSION_SECRET`
- `GOOGLE_CLIENT_ID`
- `GOOGLE_CLIENT_SECRET`
- `ADMIN_PASSWORD`
- `STRIPE_SECRET_KEY`
- `STRIPE_PUBLISHABLE_KEY`

Use `.env.example` as the template.

## 5. Restart the application

After saving env vars, restart the Node app from cPanel.

If cPanel is using Passenger and doesn’t automatically pick up code changes, create `tmp/restart.txt` inside the app root after a deploy.

## Notes

- The app expects a PostgreSQL `DATABASE_URL`. It will not run against cPanel MySQL without a separate database rewrite.
- Uploads are stored on disk in `runtime_uploads/`, so keep that folder writable.
- Google OAuth must include your production callback URL:
  `https://your-domain.com/api/auth/google/callback`
- Stripe redirect URLs are generated from `APP_BASE_URL`, so that value must match your live domain exactly.
- cPanel commonly expects the startup file to be named `app.js`.
- Some CloudLinux Passenger setups cannot start ESM entry files directly. If you see `ERR_REQUIRE_ESM`, use `app_wrapper.cjs` as the startup file.
- If your cPanel account does not include Node.js app support, this app will not run there without moving to a VPS or a host that supports Passenger/Node apps.
