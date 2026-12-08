# Player Experience

Open **Settings → Player Experience**. Use Up and Down to move between settings, then Left and Right to choose a value and OK to save it. The defaults below apply to a fresh installation. An upgrade can retain previous choices.

![Red Player Experience settings with auto play, the countdown and Passout Protection](../assets/screenshots/v1.2.0/red-player-experience.png)

| Setting | Available values | Default and behavior |
| --- | --- | --- |
| **Automatically play the next episode** | On, Off | Off. Applies when Seó can resolve a next episode. |
| **Auto Play Countdown** | Off, 5, 10, 15, 20, 30 or 60 seconds | 10 seconds. Available when auto play is on. Off starts the next episode without a countdown unless Passout Protection pauses the handoff. |
| **Passout Protection** | Disabled, After 1h, 2h, 3h or 4h | Disabled. After inactivity, Seó asks before starting the next episode. It does not interrupt the current episode. |
| **Seek Back Time** | 5, 10, 15, 20, 30 or 60 seconds | 10 seconds per short seek. |
| **Seek Forward Time** | 5, 10, 15, 20, 30, 45 or 60 seconds | 30 seconds per short seek. |
| **Rewind Video on Resume** | Disabled, 1, 2, 3, 4, 5, 10 or 15 seconds | Disabled. When resuming a paused video, rewinds by the selected amount where the playback path supports seeking. |
| **Skip Intros** | Disabled, Manual, Automatic | Manual. Requires a usable Plex intro marker. |
| **Skip Credits** | Disabled, Manual, Automatic | Manual on a new setup. Requires a usable Plex credits marker. Older preferences can affect the initial mode. |

While **Up Next** is displayed, you can start the next episode or cancel. **Cinema Trailers** opens [Cinema Experience](cinema-experience.md).

## Seeking style

For a short jump, use the backward or forward control, or tap Left or Right on the focused timeline. For hold-to-seek, hold a direction on the focused timeline, watch the target preview, then release to seek. Seó 1.2.0 provides this behavior directly in the timeline. There is no separate **Seek Style** selector.

In Manual skip mode, select **Skip Intro** or **Skip Credits** when offered. In Automatic mode, Seó uses eligible markers directly. Media without the relevant markers plays normally. [Plex intro detection](https://support.plex.tv/articles/skip-content/) · [Plex credits detection](https://support.plex.tv/articles/credits-detection/)

See [video playback](video-playback.md) for controls, pause, chapters and track selection.
