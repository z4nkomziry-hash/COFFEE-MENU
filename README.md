# COFFEE MENU — Café Digital Menu

This repository is being prepared from the supplied Coffee_shop_menu-main project.

The source project is a Next.js 16 digital café menu with a public customer menu and a protected admin workspace. Its documented capabilities include menu categories/items, availability, appearance, publishing, Google OAuth authentication, and Google Drive-backed draft/public menu storage.

## Security

- Never commit `.env.local`, OAuth client secrets, API keys, service-account files, or downloaded credentials.
- Configure production secrets only in Vercel → Project Settings → Environment Variables.
- The repository ignore rules exclude all `.env*` files except this safe `.env.example` template.
- If credentials from a local environment file have been shared, rotate them in Google Cloud and generate a new `AUTH_SECRET` before production deployment.

## Deploy to Vercel

1. Import this GitHub repository into Vercel.
2. Select the Next.js framework preset.
3. Set the production environment variables using the names in `.env.example`.
4. Set `NEXT_PUBLIC_APP_URL` and `AUTH_URL` to the final HTTPS deployment URL.
5. Add the Google OAuth callback URL: `https://YOUR-DOMAIN/api/auth/callback/google`.
6. Deploy after the application source and lockfile have been uploaded.

## Important

This commit contains the safe repository setup files only. The full application source, package lockfile, and public assets still need to be uploaded from the supplied archive before Vercel can build the app.