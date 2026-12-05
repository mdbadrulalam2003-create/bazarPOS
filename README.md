# BazarPOS

BazarPOS is an offline-first grocery point-of-sale application. POS data remains in the device's SQLite database; the hosted API provides account/shop services and relays incremental operations between authorized shop devices. A user's Microsoft account is used only for that user's private OneDrive backup.

## Requirements

- Node.js 20 or newer and npm
- MongoDB Atlas (a replica set is required for transactional shop and sync writes)
- Microsoft Entra application credentials to enable OneDrive

## Local development

1. Install dependencies with `npm install`.
2. Copy `.env.example` to `.env` and configure the required server secrets and MongoDB URI. Generate independent secrets with:

   ```powershell
   node -e "console.log('JWT_ACCESS_SECRET=' + require('node:crypto').randomBytes(48).toString('base64url')); console.log('ONEDRIVE_TOKEN_ENCRYPTION_KEY=' + require('node:crypto').randomBytes(32).toString('base64'))"
   ```

3. Configure MongoDB and Microsoft Entra as described in [the deployment guide](./docs/ARCHITECTURE_AND_DEPLOYMENT.md).
4. Start the API with `npm run dev:api` and the Vite app in another terminal with `npm run dev`.

The API listens on port 3001 by default. Vite proxies `/api` requests to it. Do not put database, JWT-signing, or Microsoft client secrets in `VITE_*` variables.

## Verification

```powershell
npm run lint
npm test
npm run build
```

These commands cover TypeScript, unit/migration tests, and the web production build. They do not replace integration tests against a configured Atlas database or Microsoft tenant.

## Platform and migration status

- Web/PWA and the React POS use the existing local SQLite engine and migration history.
- Electron OAuth uses the system browser and the `bazarpos://` return protocol; native packaging and runtime behavior still require platform testing.
- The repository has a Capacitor configuration, but Android native dependencies, OAuth deep-link handling, and APK builds are not yet verified.
- Automated Supabase account/cloud-data migration is not provided. Existing local SQLite data is retained; preserve any legacy Supabase data until a separately tested migration plan is available. The Supabase SDK has been removed from the application.
- Payment processing is not implemented. Subscription status is administrative only.
- Password-reset email delivery is unavailable until an email provider and verified reset flow are configured.

See [Architecture and deployment](./docs/ARCHITECTURE_AND_DEPLOYMENT.md) for security boundaries, environment variables, setup, and known limitations.
