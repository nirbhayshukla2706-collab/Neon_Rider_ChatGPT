# Neon Rider 3D

## Run locally
Requires Node.js 20 or newer.

```bash
npm install
npm run dev
```

## Build
```bash
npm run build
npm run preview
```

## Deploy to GitHub Pages
This project is configured to use relative asset paths, so it works both at a
GitHub Pages project URL (`https://USERNAME.github.io/REPOSITORY/`) and at a
custom domain.

1. Push the contents of this folder to the root of your GitHub repository.
2. In GitHub, open **Settings -> Pages**.
3. Under **Build and deployment**, choose **GitHub Actions**.
4. Commit the workflow at `.github/workflows/deploy.yml` (included here).
5. Open the **Actions** tab and wait for the Pages workflow to finish.
6. Open the Pages URL shown in **Settings -> Pages**.

The game uses Firebase for account and leaderboard features. Configure the
Firebase project's authorized domains to include `USERNAME.github.io` (and
your custom domain, if used). Firestore rules must also allow the intended
client operations. The game itself can load without portal-specific SDKs;
ad integrations only work when the hosting portal provides its SDK.

Do not publish private credentials. Firebase web config values are client-side
configuration, but database security must be enforced with Firebase rules.
