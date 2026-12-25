# Booring — Make routines work for you.

Adaptive, life-first routine tracker and management app built by [Priyanshu Raj](https://priyanshu-ink.github.io/).

- **Web / PWA:** Installable offline-first Progressive Web App
- **Android APK:** Ready for Capacitor 6 automated builds via GitHub Actions

## Replace Your Custom Logo
Swap `www/icon.svg` with your own SVG logo (square `512x512` recommended). The GitHub Actions workflow automatically generates Android launcher PNG icons for every mipmap density.

## Quick Setup (GitHub Web / Mobile)
1. Upload `package.json`, `capacitor.config.json`, `README.md`, and the `www/` folder to a new GitHub repository (`main` branch).
2. **Important:** Mobile browsers skip hidden `.github/` folders during uploads. Create these two files directly in GitHub's web editor (**Add file → Create new file**):
   - `.github/workflows/deploy-web.yml` (copy contents from this zip)
   - `.github/workflows/build-apk.yml` (copy contents from this zip)
3. Enable **Settings → Pages → Source: GitHub Actions** for the live Web PWA URL.
4. Go to the **Actions** tab → open **Build Booring Android APK** → download `Booring-Android-Debug-APK` after the green check.
