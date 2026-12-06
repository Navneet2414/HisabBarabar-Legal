---
layout: default
title: Free Deployment Guide - HisabBarabar
permalink: /free-deployment/
---

# Free deployment guide

This setup is suitable for a hobby or test deployment. Free-tier limits and
provider terms can change; check the linked official pages before deploying.
Do not use a free, sleeping backend for a production service that needs
reliable availability or handling of sensitive financial records.

## 1. Publish the legal pages with GitHub Pages

1. Keep the `HisabBarabarApp` source repository private. Use the separate
   public `HisabBarabar-Legal` repository for only the documents intended for
   publication; do not copy app source, backend files, or secrets into it.
2. In `HisabBarabar-Legal`, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `navneet-privacy` branch and `/docs` folder, then save.
5. Wait for the Pages deployment in the **Actions** tab. The site should be
   available at `https://Navneet2414.github.io/HisabBarabar-Legal/`.
6. Use the site's Privacy Policy and Terms links in app store listings and
   other public materials.

Official guide: [Creating a GitHub Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site).

## 2. Create a free MongoDB database

1. Create a MongoDB Atlas account and a **Free cluster**.
2. Create a database user with a strong unique password and only the database
   permissions the app needs.
3. Add the backend host to Atlas **Network Access** and copy the MongoDB
   connection string. Replace its username/password and database name, then
   store it only as a backend environment variable named `MONGO_URI`.
4. Do not put the database connection string in the mobile app or a public
   GitHub file.

Atlas free-cluster limits are documented at
[MongoDB Atlas Free Cluster limits](https://www.mongodb.com/docs/atlas/reference/free-shared-limitations/).
Network access must be configured for your chosen host. If a free host forces
you to allow broad inbound IP ranges, treat that as a test-only compromise:
use a unique, least-privilege database user and never put sensitive real
financial records in the test deployment.

## 3. Deploy the backend to Render

The backend is a separate repository:
[HisabBarabarBackend](https://github.com/Navneet2414/HisabBarabarBackend).

1. Create a Render account and choose **New → Web Service**.
2. Connect the backend repository. Leave **Root Directory** blank because
   `package.json` is at the repository root.
3. Set **Build Command** to `npm ci` and **Start Command** to `npm start`.
4. Choose the **Free** instance plan and deploy.
5. Add these environment variables in Render's service settings:

   | Variable | Value |
   | --- | --- |
   | `MONGO_URI` | MongoDB Atlas connection string |
   | `KHATA_TOKEN_SECRET` | A long, random secret generated locally |
   | `IMAGEKIT_PUBLIC_KEY` | ImageKit public key |
   | `IMAGEKIT_PRIVATE_KEY` | ImageKit private key |
   | `IMAGEKIT_URL_ENDPOINT` | ImageKit URL endpoint |
   | `RESEND_API_KEY` | Resend API key, or configure the SMTP variables below |
   | `EMAIL_FROM` | Sender address verified with your email provider |

   To use SMTP instead of Resend, configure `SMTP_HOST`, `SMTP_PORT`,
   `SMTP_EMAIL`, and `SMTP_PASSWORD`. Set `EMAIL_FROM` to a sender address
   accepted by that provider. `PORT` is supplied by Render; do not hardcode it.

   Generate the token secret locally with Node.js:

   ```powershell
   node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
   ```

   Set the resulting value in Render's dashboard only. The backend otherwise
   generates a local `.token_secret`; Render's filesystem is ephemeral, so
   relying on that file can invalidate all sessions after a restart.

6. Configure a real email provider before allowing signups. Without SMTP or
   Resend, this backend uses a development fallback that may return and log
   verification codes.
7. After deployment, check `https://<YOUR-SERVICE>.onrender.com/api/health`.
   The backend stores records in MongoDB and images in ImageKit; do not use the
   Render filesystem for permanent user data.

Render's free web services sleep after 15 minutes without traffic and can take
about a minute to start again. Free instances have monthly usage limits and
ephemeral filesystems; Render warns they are not for production. See
[Render free services](https://render.com/docs/free) and
[Deploy a Node Express app](https://render.com/docs/deploy-node-express-app).

## 4. Point the Android build at the deployed API

The `HisabBarabarApp` `eas.json` preview profile currently points to a Catalyst
development URL. Replace the `EXPO_PUBLIC_API_URL` value in that profile with
your deployed HTTPS backend URL, for example
`https://<YOUR-SERVICE>.onrender.com`. The URL is embedded in the app at build
time, so changing it requires a new build.

From the app repository root, build an installable APK with Expo:

```powershell
npx eas-cli@latest login
npx eas-cli@latest build --platform android --profile preview
```

Expo's Free plan currently includes a limited number of cloud builds (the
pricing page lists 15 Android and 15 iOS builds); check
[Expo pricing](https://expo.dev/pricing) before starting builds. See also
[Expo APK builds](https://docs.expo.dev/build-reference/apk/).

When the APK is ready, publish it as an asset on a
[GitHub Release](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases)
or share the Expo build link. Direct APK installation may require Android
users to allow installation from that source. Google Play distribution is a
separate process and is not fully free.

## Before launch

- Replace the operator and governing-law placeholders in the legal documents.
- Verify the Privacy Policy against the production provider configuration.
- The current app persists an offline-fallback password in local AsyncStorage.
  This storage is not encrypted by the app; address this security issue before
  inviting real users or publishing broadly.
- Use HTTPS, configure email delivery, and test account signup, login, image
  uploads, expenses, and notification delivery against the deployed API.
- Free hosting may sleep, have quotas, and provide no production backup or
  availability guarantees. Maintain independent database backups before
  storing important records.

