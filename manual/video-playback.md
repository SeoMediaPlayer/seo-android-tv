# Video playback

Open a [movie](movies.md) or [episode](television.md) and choose **Play**. Choose **Resume** to continue from the progress Plex has saved for the active user. With **Ask before resuming** enabled, Seó can prompt before starting from a saved position. Select **Start Over** where offered to begin at the start.

## Use the controls

![Compact video controls during Red Live TV playback](../assets/screenshots/v1.2.0/red-compact-playback-controls.png)

- Press **OK** while the controls are hidden to show them. Use the directional pad to move through the overlay. The on-screen **Play** and **Pause** controls are available, and supported remotes can also use media keys.
- Use the backward or forward control to jump by the configured interval (10 seconds back and 30 seconds forward by default). When seek is available, focus the timeline and press left or right to seek, or hold a direction for a preview and release to seek to that position.
- Choose **Audio** to switch among available audio tracks. Choose **Subtitles** to pick a track or turn subtitles **Off**. Track availability depends on the file and playback path.
- Choose **Chapters** when the video exposes chapter markers. Select a chapter to jump there.
- Select **Stats for Geeks** to see [playback information](playback-information.md). Use **Exit** to return to browsing.

## Cinematic pause

Pause a supported movie, episode or personal Live TV program to keep the actual video frame behind available title artwork and metadata. The compact overlay shows progress and time. The available format information can include resolution, HDR, audio and subtitles. Use the directional pad to move from the timeline to play, seek, audio, subtitles, chapters and Stats for Geeks. The clock appears during a genuine pause when enabled in [Appearance](settings.md#appearance-and-clock).

## Skip intros or credits

Open [Player Experience](player-experience.md) for Disabled, Manual and Automatic modes. An applicable Plex marker is required. When the title enters a marked segment in Manual mode, select **Skip Intro** or **Skip Credits**.

## Understand how Plex sends the video

- **Direct Play** sends compatible media to Seó in its original container.
- **Direct Stream** has Plex repackage compatible tracks in a different container. Video may be copied while another track is converted. Check the separate video and audio lines if Plex reports conversions.
- **Transcoding** converts part of the stream to a format Plex and the player can use. Server capacity and selected tracks can affect whether it succeeds.

## Automatic playback recovery

Seó starts with Direct Play when available. An eligible container or decoding error can trigger a compatible Plex remux. If the remux is unavailable or hits another eligible failure, Seó can ask Plex to transcode. Seó resumes from the requested position when it can, including the scheduled position on a personal Live TV channel. Audio and subtitles depend on the tracks Plex makes available. Conversion can change HDR and audio formats.

Check **Plex playback method** and **Requested path** in [Stats for Geeks](playback-information.md) to distinguish the method Plex reports from the app's request. If the supported attempts are exhausted, Seó shows the playback error. Compatibility also depends on the file, network, hardware and server configuration. [Plex streaming methods](https://support.plex.tv/articles/200250387-streaming-media-direct-play-and-direct-stream/)
