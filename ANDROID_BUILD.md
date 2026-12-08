# OpenJarvis Android app

This is an initial native Kotlin WebView shell around the existing React frontend. The Python OpenJarvis API remains a separate service; it is not embedded in the APK.

## Build

The Android Release APK workflow builds the React frontend, packages it into the Android app, builds the Gradle `release` variant, signs the APK for installation testing, verifies its signature, and uploads the APK as a workflow artifact.

## Connect an API server

On first launch, enter the HTTPS URL of an OpenJarvis API server. The app stores that URL locally and writes it to the frontend's `openjarvis-settings.apiUrl` setting.

The API server must be publicly reachable over HTTPS and must allow the Android WebView origin `https://appassets.androidplatform.net` in its CORS configuration. Do not put provider API keys in the APK or commit them to this repository.

## Signing note

If `ANDROID_KEYSTORE_PASSWORD` is not configured, CI generates a temporary signing key so the release APK can be installed and tested. That temporary key is not suitable for publishing future upgrades over an existing installation. Configure a persistent keystore and matching password secrets before distributing stable releases.
