# heavymetalVR.github.io
Hosted web game and Android WebXR app assets for Heavy Metal Arenas VR

The Pages workflow publishes the game from the `Heavy-Metal-VR-BETA-TESTING` repository's `main` branch, plus the Web App Manifest and Digital Asset Links file.

To enable deployment, select **Settings > Pages > Build and deployment > Source: GitHub Actions**. Before installing a signed APK, replace the fingerprint in `.well-known/assetlinks.json` with the release certificate SHA-256 from the main repository's Android signing key.
