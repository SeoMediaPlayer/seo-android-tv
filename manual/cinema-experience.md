# Cinema Experience

Open **Settings → Cinema Experience**, or choose **Cinema Trailers** from [Player Experience](player-experience.md). Cinema runs before eligible movie and TV episode playback. Live TV tunes directly to the channel.

![Green Cinema Experience settings with library trailer sources and optional Intros pre-roll](../assets/screenshots/v1.2.0/green-cinema-experience.png)

| Setting | Options and default |
| --- | --- |
| **Play Trailers Before Movies** | On or Off. Off by default. |
| **Play Trailers Before TV Shows** | On or Off. Off by default and independent of the movie setting. |
| **Number of Trailers** | 1 to 5, default 2. This is the requested maximum. |
| **Trailer Source** | **Plex library trailers** (default), **Recently released**, or **Unwatched**. |
| **Play Cinema Pre-roll from Intros** | On or Off. Off by default. |
| **Play Trailers When Resuming** | On or Off. Off by default. This also controls whether the pre-roll sequence runs on resume. |

## Trailer sources and pre-roll

Seó looks for playable trailer extras attached to movies visible to your Plex user. **Recently released** limits that search to movies in the recently released library shelf. **Unwatched** limits it to unwatched library movies. The pool depends on the loaded library, extras, permissions and whether Plex can serve those extras. Hosted upcoming theatrical trailers and Plex's server-side Cinema Trailers selection are outside this release's supported sources.

For pre-roll, make a Plex movie library named **Intros** available to the active user and enable the pre-roll setting. When Seó finds a playable item there, it can play one clip after trailers and before the selected feature. You can enable pre-roll by itself. An empty, unavailable or incompatible source can result in fewer clips or direct playback of the feature.

## Skip to the feature

Press **OK** to show playback controls, then select **Skip Current** to advance one clip or **Skip All** to go directly to the selected title. **Back** during the clip sequence also takes you to the main feature after any open panel has closed. Missing extras and failed clips are skipped. Trailer playback is separate from the selected title's watched-state reporting and resume position.
