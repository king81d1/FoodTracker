# FormTrack

FormTrack is a Kivy-based nutrition and fitness tracking application.

## Prepared source release

The prepared source release is **FormTrack Kivy v1.6.0**. It has been validated locally:
- ZIP archive integrity check passed.
- Python source compilation passed.
- Automated test suite: 94 tests passed.

The source archive still needs to be added to the repository root as:

`FormTrack_Kivy_v1.6.0.zip`

## Android APK build

The GitHub Actions workflow is available at `.github/workflows/android-apk.yml`. It extracts the source archive, installs Buildozer and Android build dependencies, builds a debug APK, and publishes the APK as a downloadable workflow artifact.

The workflow will run when the source archive is pushed, or when manually dispatched from the Actions tab.

## Known limitations

- Android Arabic OCR is not currently supported by the configured ML Kit text-recognition dependency.
- Reminder behavior has not yet been validated on a physical Android device.
- The full ZIP backup containing media is not encrypted.
