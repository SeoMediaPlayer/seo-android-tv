# Troubleshooting

| Problem | What to check |
|---|---|
| APK refuses to install | Confirm you selected the signed APK, checked its hash and allowed the specific installer app. Check for version or signer mismatch during updates. |
| ADB says unauthorized | Confirm the identity prompt on the TV. Verify that the correct device is selected with `adb devices`. |
| Plex code expired | Start a new pairing attempt in Seó and enter its new code at Plex. Keep the code private. |
| Server missing | Confirm the same account can open the server in Plex Web. Check share permissions, current profile, network reachability and the server's state. |
| Missing library or watched history | Check the active Plex Home profile and confirm that the server grants that profile access. |
| Video buffers or falls back | Compare another title and open Stats for Geeks. Check Plex server load, the reported method, and any recovery trigger. If playback still fails, mark the session from Diagnostics so the attempted methods and media details can be correlated. |
| Live TV channel unavailable | Check the active Plex profile and authorized source, then try Refresh Guide. See [Live TV](live-tv.md). |
| Cinema plays fewer trailers than requested | Check for playable Trailer extras in the selected library pool. See [Cinema Experience](cinema-experience.md). |
| Music format fails | Check the selected Music Audio preference and whether original-stream-only playback prevents conversion on this device. |
| Discover is empty | Confirm Discover catalog access, network reachability and valid TMDB API Read Access Token. |
| Seerr does not connect | Confirm its web interface is reachable from the TV network, check the URL and certificate, and use the intended account or profile. |
| Requests unavailable | Confirm the Seerr account has permission and the title is eligible. Check existing Requests before sending again. |

For step-by-step details, use the [Plex guide](plex-setup.md), [Seerr configuration](seerr-configuration.md) and [playback guide](video-playback.md). For intermittent playback problems, mark the session and follow [Diagnostics](diagnostics.md) before filing a report. If a problem persists, open a report using the [support instructions](../SUPPORT.md).
