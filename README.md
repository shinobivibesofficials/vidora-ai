# VIDORA AI

**Bring Every Frame Back to Life.** — A Liquid Glass AI-style video enhancement web app & Android wrapper.

## Repository Structure
- `web/` — Self-contained WebGL + MediaRecorder PWA (`index.html`, `manifest.json`, icons).
- `android/` — Kotlin + WebView Android Studio project with custom launcher icons and `MediaStore` export.
- `.github/workflows/` — Automated **GitHub Pages** deployment and **Android APK** cloud build.

## How to Publish on GitHub
1. Create a new repository on [github.com](https://github.com/new) (e.g. `vidora-ai`).
2. Upload all files from this folder (or push with `git init && git add . && git commit -m "Initial commit" && git push`).
3. **Live Web App:** Go to **Settings > Pages > Source** and choose **GitHub Actions** to get your live HTTPS link.
4. **Android APK (Cloud Build):** Go to the **Actions** tab, open the latest **Build VIDORA AI Android APK** run, and download `vidora-ai-debug-apk`.
