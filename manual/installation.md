# Install Seó on Android TV

You’ll need an Android TV device, such as an NVIDIA Shield, and a computer or phone to download the file. To watch your library after installation, you’ll need a Plex account with access to a Plex Media Server. [Device compatibility](compatibility.md)

## Download the installer

[**Download Seo-AndroidTV-1.1.0.apk**](https://github.com/SeoMediaPlayer/seo-android-tv/releases/download/v1.1.0/Seo-AndroidTV-1.1.0.apk) · [Download SHA-256 checksum](https://github.com/SeoMediaPlayer/seo-android-tv/releases/download/v1.1.0/Seo-AndroidTV-1.1.0.apk.sha256) · [Browse all releases](https://github.com/SeoMediaPlayer/seo-android-tv/releases)

Choose **Seo-AndroidTV-1.1.0.apk**. An APK is the file you open on your TV to install Seó. The `.sha256` file is for checking the download.

## Copy the APK to your TV and install it

1. Copy **Seo-AndroidTV-1.1.0.apk** to a USB drive your TV can read, or send it to the TV using a trusted file-transfer app.
2. On your TV, open the APK with a file manager. If Android asks, allow **Install unknown apps** for that file manager and open the APK again. The permission may be under **Apps → Special app access → Install unknown apps** or **Security & Restrictions**, depending on the device.
3. Select **Install** for a new installation or **Update** for an existing compatible installation, then select **Open**. You can find **Seó** in your TV’s **Apps** list the next time you want to launch it.
4. If you no longer need the installer permission, you can turn it off. Then [sign in with Plex](plex-setup.md#link-the-tv).

<!-- Screenshot placement: assets/screenshots/first-launch.png. Caption: Open Seó from your TV’s Apps list, then choose Sign in with Plex. -->

## Verify the APK

On a computer, keep the APK and its checksum file together. Open the checksum file in a text editor. From the folder containing the APK, run the command for your computer and compare the printed SHA-256 with the long value in the checksum file.

| Computer | Command |
|---|---|
| Windows PowerShell | `Get-FileHash -Algorithm SHA256 ".\Seo-AndroidTV-1.1.0.apk"` |
| macOS | `shasum -a 256 "./Seo-AndroidTV-1.1.0.apk"` |
| Linux | `sha256sum "./Seo-AndroidTV-1.1.0.apk"` |

If the values differ, download the APK again from GitHub before installing. For a signer check, use [Android SDK Build Tools](https://developer.android.com/tools/apksigner) to run `apksigner verify --print-certs "Seo-AndroidTV-1.1.0.apk"` and compare the certificate SHA-256 on the [download page](../DOWNLOAD.md).

Already have Seó? [Update Seó](updating.md). Need help? [Troubleshooting](troubleshooting.md) · [Support](../SUPPORT.md)
