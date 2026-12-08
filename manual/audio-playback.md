# Audio playback

Seó can play music from your Plex library and audio tracks from Plex videos. The controls and audio preferences for those two paths are separate.

## Video sound and subtitles

Open the playback overlay and choose **Audio**. Where the stream exposes them, tracks can show a language, codec, channel count or track label. Choose **Subtitles** to select an available subtitle track or **Off** to turn them off. An audio or subtitle track can require a different delivery path on some files or devices.

In **Settings** → **Audio & Subtitles**, choose your preferred languages. In **Settings → Player Experience**, **Video audio output** defaults to **Device automatic**. **Decode to PCM** requests local PCM output for video. The formats the device can decode or send to other equipment depend on the hardware and Android audio configuration.

## Music quality and fallback

[Music playback information in Seó’s Now Playing screen (earlier Seó screenshot)](../assets/screenshots/full-music-now-playing.png)

See the [Music guide](music.md) for playback and queue controls. Under **Settings** → **Music Audio**, Seó offers these controls.

| Control | Effect |
|---|---|
| **Audiophile Mode** | Defaults to **Allow codec fallback**, which lets Seó try a Plex MP3 conversion on eligible failures. **Original stream only** keeps playback on the original-stream policy. A track may fail if that stream is unavailable or unsupported. |
| **Normalize Plex transcodes** | Requests normalization for Plex-converted music when fallback is allowed. It defaults to off and is unavailable under the original-stream policy. |
| **Continue playing similar music when the queue ends** | Allows Seó to continue with similar music available from Plex. It defaults to off. |
| **Transitions** | Shows that the player prepares the next track for gapless playback where supported. Crossfade is off. |

**Now Playing** gives the available **Source** and **Player input** descriptions and can indicate **Direct Play** or **Server transcode · MP3**. A compatible FLAC stream can play directly. Sample rate, codec, and bit depth displayed in the player describe the file or decoder input. Android and your equipment determine the final delivery path. Use your receiver or TV's diagnostics to verify output format when it matters.
