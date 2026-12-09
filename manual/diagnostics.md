# Diagnostics

Open **Settings → Diagnostics** to check playback monitoring, network status, local storage and the most recent collector acknowledgment. Logging is on by default. Logs stay on the device unless you export them or use a separately configured authorized collector. The rolling retention limit is **24 hours or 25 MB**, whichever limit is reached first.

![Green Diagnostics settings showing playback monitoring and rolling retention, with local values covered](../assets/screenshots/v1.2.0/green-diagnostics.png)

1. Leave **Diagnostic logging** on while reproducing the problem.
2. During playback, open **Stats for Geeks** and use **Mark a Playback Problem** for a playback snapshot. If playback has already stopped, you can mark the most recent session from **Settings → Diagnostics**.
3. Use **View Diagnostic Summary** to find the most recent playback session. **Export Diagnostic Logs** saves a JSON Lines file through the Android document picker when one is available.
4. Review any information you plan to share. Provide a short relevant excerpt privately if requested. Keep full logs, server addresses, session details and account information out of public issues.

Playback events can include the movie or episode, the Live TV channel and program, Plex media and part identifiers, codec and audio track details, and requested and actual positions. Recovery events record the attempted delivery method and Plex’s decision when available. Use the playback session identifier to connect these events.

**Clear Diagnostic Logs** asks for confirmation and clears the diagnostic records on the device. Use it after exporting anything you need to retain. [Stats for Geeks](playback-information.md) · [Troubleshooting](troubleshooting.md) · [Support](../SUPPORT.md)
