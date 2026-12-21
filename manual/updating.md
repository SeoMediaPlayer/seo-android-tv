# Update Seó

1. Find your installed version in **Settings → About**.
2. Open [the latest GitHub release](https://github.com/SeoMediaPlayer/seo-android-tv/releases/latest) and choose the newer release. Click its file ending in `.apk`. Use the accompanying `.sha256` file to check the download.
3. Verify the checksum and signer fingerprint using the instructions in [Install Seó](installation.md#verify-the-apk).
4. Open the APK over the existing installation and accept the **Update** prompt. With ADB, use `adb -s DEVICE_SERIAL install -r "DOWNLOADED_APK_FILENAME"`.
5. Open the app and verify the displayed version and expected data.

Replace `DOWNLOADED_APK_FILENAME` with the newer APK’s filename. Android compares package identity, signer and version code for an in-place update. If the signer differs, a version is rejected or the expected upgrade prompt is missing, stop and check the release page. Uninstalling can remove local settings and sign-in state. Use the matching upgrade path or report the discrepancy through [support](../SUPPORT.md).

## Updating to 1.4.0

Use the [signed APK](../DOWNLOAD.md) to update in place. If Android reports a signature conflict, stop and check the installer before changing the existing app.
