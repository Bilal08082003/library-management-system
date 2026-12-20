# Installation and Deployment Preparation

Local setup is in README. Build the client with `npm run build` (output: `dist`). Start the API with `npm start` from `server`; health endpoint is `/api/health`. Configure `NODE_ENV=production`, `PORT`, Atlas URI ending in `library_management`, private `JWT_SECRET`, `DAILY_FINE_PKR`, exact `CLIENT_ORIGIN`, and client `VITE_API_URL` at the host. Keep secrets in hosting environment settings.

No public deployment or hosting account has been configured. Check current provider pricing/free-tier terms before selecting a host. Serve behind HTTPS.
