# QE Portal

## Run with offline voice navigation

Voice recognition uses a Vosk model on this computer. The browser's online speech-recognition service is not used.

1. Install Node.js if it is not already installed.
2. In the project folder, run `npm install` once.
3. Start the local server with `npm start`.
4. Open `http://127.0.0.1:4173` in Edge or Chrome. Do not open `index.html` directly from File Explorer; voice commands require the local server.
5. Select **Voice**, allow microphone access, and wait for the greeting and “Listening offline” status before speaking a section or demo name. Select **Stop voice** to end listening.

The model is approximately 41 MB compressed and may take a little while to initialize the first time. Keep the local server running while using the page. Section commands include home, KnowNow, assets, demos, COEs, innovation, and contacts. Demo-card titles such as “Data Generation DB” also work.

## Deploy to GitHub Pages

The GitHub Actions workflow publishes the portal, its assets, the Vosk browser library, and the compressed speech model. The model archive is about 41 MB and is included in the Git repository for deployment.

1. Commit and push the project to the `main` branch on GitHub.
2. In the repository, open **Settings → Pages** and set the build and deployment source to **GitHub Actions**.
3. Open the **Actions** tab and wait for **Deploy website to GitHub Pages** to complete.
4. Open the Pages URL shown in the deployment workflow.

GitHub Pages is public for this setup. Anyone with the URL can use the site, and visitors must grant microphone permission. Voice recognition runs in their browser using the downloaded Vosk model.