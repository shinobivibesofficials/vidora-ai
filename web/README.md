# VIDORA AI — VS Code Workspace

## Run in VS Code (Fastest)
1. Extract this folder and open `VidoraAI_VSCode` in **VS Code**.
2. Install the **Live Server** extension (`ritwickdey.LiveServer`).
3. Open `index.html` and click **Go Live** in the bottom-right status bar.

## Install on Android (No Android Studio Needed)
- Deploy this folder to any free static host (GitHub Pages, Netlify, or Vercel), open the URL in **Chrome on Android**, and tap **Menu > Install app** (or **Add to Home Screen**) to run it full-screen with your custom VIDORA AI icon.

## Optional: Build an APK from VS Code Terminal (Capacitor)
If you want a standalone `.apk` using VS Code + Node.js + Android SDK:
```bash
npm init -y
npm install @capacitor/core @capacitor/cli @capacitor/android
npx cap init "VIDORA AI" com.vidora.ai --web-dir .
npx cap add android
npx cap sync
```
