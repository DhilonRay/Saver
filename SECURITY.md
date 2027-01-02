# Security Policy

## Reporting a Vulnerability

If you find a security issue or exposed credential in this repository, please report it privately to **[roydhilon@gmail.com](mailto:roydhilon@gmail.com)** with `[Security Report] Saver` in the subject line.

## Secret Handling

Never commit `google-services.json`, `GoogleService-Info.plist`, `firebase_options.dart`, `key.properties`, `*.jks`/`*.keystore`, `.env*`, or Google Maps API keys. Supply `MAPS_API_KEY` via `android/local.properties` or environment variables, and restrict API keys to your Android package name + SHA-1 fingerprint in Google Cloud Console.
