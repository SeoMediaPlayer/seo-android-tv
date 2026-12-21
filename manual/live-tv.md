# Personal Live TV

Seó turns media from your Plex libraries into scheduled channels. When you tune in, you join the program already in progress. Personal channels keep their schedules as you browse and can continue from one program to the next. Your active Plex server and profile determine what Seó can play.

## Create and organize channels

1. Open **Settings → Live TV → Manage Channels** with the remote. Choose **Create Channel**, pick an available Plex source, and name the channel.
2. From supported movie, series or collection details, open **Channels** to **Create New Channel**, **Add to Existing Channel** or manage an existing membership.
3. Standard collections, Smart Collections, individual movies, TV series and episodes can serve as sources. A channel can combine movies and episodes. For server-defined Smart Collections, enable **Automatic Smart Collection channels** in **Guide Options** if you want Seó to discover and keep those channels synchronized.
4. Select a channel in **Manage Channels** to edit its name, source or schedule settings, set its group or favorite status, or remove it. **Merge Channels** combines eligible channel sources. Deleting a personal channel removes its channel configuration and leaves the media in Plex.

Use **Edit Sources** to add, reorder or remove sources. **Visible in Guide** hides a channel from browsing, while **Enabled** controls whether it can run. **Preview Programming** shows the scheduled lineup. **Programming Schedule** controls mixed-content order, movie and episode ordering, episode blocks, specials, repeat protection and watched-content filtering where available. Automatic channels can be suppressed and restored.

The lineup and channel surfing follow alphabetical channel names. Seó uses available artwork for channels and programs. Where the channel editor offers a custom logo, use an authorized HTTPS image URL without query parameters.

| Manage Channels | Choose a Plex source |
| --- | --- |
| ![Red Manage Channels with an empty filtered list](../assets/screenshots/v1.2.0/red-channel-management.png) | ![Red source picker with Movies, TV Shows, Episodes and Collections](../assets/screenshots/v1.2.0/red-create-channel.png) |

## On Now, On Later and Live Guide

| On Now | On Later |
| --- | --- |
| ![Red On Now program cards](../assets/screenshots/v1.2.0/red-on-now-current.png) | ![Red On Later program cards and scheduled start times](../assets/screenshots/v1.2.0/red-on-later-current.png) |

| Cinematic | Compact |
| --- | --- |
| ![Green Cinematic Live Guide with program artwork and the banner](../assets/screenshots/v1.2.0/green-cinematic-guide.png) | ![Green Compact Live Guide with the information banner off](../assets/screenshots/v1.2.0/green-compact-guide.png) |

![Red Recent Channels panel with Random Channel and Close controls](../assets/screenshots/v1.2.0/red-recent-channels.png)

- **On Now** browses programs that are airing. **On Later** browses upcoming programming. Highlight a title for available artwork, timing and descriptions.
- **Live Guide** arranges channels and programs along a timeline. Select an airing program to tune, or open an upcoming program for its details and reminder options. Use groups and favorites to narrow the view.
- **Compact** gives priority to the schedule grid. **Cinematic** gives more space to program artwork. The optional guide information banner and video preview can help you decide what to watch.
- **Recent Channels** opens a row of recently watched channels that are still available to tune. Select one to return to it.

## Fullscreen tuning with the remote

| Identification banner | Quick Channel Guide |
| --- | --- |
| ![Current and next program in the Red tuning banner](../assets/screenshots/v1.2.0/red-live-identification-at-tune.png) | ![Quick Channel Guide over live video in Red](../assets/screenshots/v1.2.0/red-live-quick-guide-current.png) |

| Compact playback controls | Mini Guide |
| --- | --- |
| ![Compact Red Live TV controls over full-screen video](../assets/screenshots/v1.2.0/red-compact-playback-controls.png) | ![Red Mini Guide with current program and channel actions](../assets/screenshots/v1.2.0/red-live-mini-guide.png) |

With **Enhanced channel surfing** on and playback controls hidden:

| Remote input | Action |
| --- | --- |
| **Up / Down** | Tune to the next or previous eligible channel without leaving fullscreen. |
| **Left** | Recall the previously watched eligible channel, if available. |
| **Right** | Open **Quick Channel Guide** when enabled. Use Up and Down to browse and OK to tune. |
| **OK** | Show the channel identification banner when enabled. Press OK while it is visible for playback controls. With the banner off, OK opens controls directly. |
| **Back** | Close an open overlay or panel first. With overlays closed, Back returns to the guide when enhanced surfing is enabled. **Back to Guide** is also available in the controls. |

The translucent identification banner keeps live video visible behind the channel, current program, episode details and next-program information where available. Use the playback controls for **Audio**, **Subtitles**, **Stats for Geeks** and **Mini Guide**. With Mini Guide disabled, the comparable entry is **Channel Options**. Where available, **Watch from Beginning** restarts the current program and **Return to Live** jumps back to its scheduled position.

When you pause a personal channel, the cinematic pause screen keeps the video frame visible and shows available program artwork, episode or movie information, playback formats and the optional clock. The compact controls retain **Mini Guide** and **Back to Guide**.

Seó respects a reliably marked primary audio track. When its language is unknown and English is available, Seó prefers English. Use **Audio** to choose a different track for the current program. Plex can offer different tracks when a stream is recovered.

## Live TV settings

From the sidebar select **Settings → Live TV**. Use the directional pad to focus **Guide Options**, **Manage Channels** or **Enhanced Tuning**, then press OK. Use Left and Right to move through selectors. Press OK to choose the focused value.

| Screen | Options |
| --- | --- |
| **Guide Options → Appearance** | Compact or Cinematic mode, a 2-, 3-, 4- or 6-hour timeline, and an information banner for the selected mode. |
| **Guide Options → Viewing** | Live Video Preview and Preview Audio, Watch from Beginning, Mini Guide, Plex viewing reports, and optional startup in Live TV with last-channel resume. |
| **Guide Options → Programming** | 1–14 guide days, default movie and episode order, repeat protection, Refresh Guide, and Reset Programming Schedule. Reset restarts personal schedules while keeping channel configurations. |
| **Guide Options → Channel Sources** | Automatic Smart Collection channels, Automatic synchronization, and Check Plex Tuner. This check reports DVR configuration. Plex tuner channel playback is unavailable. |
| **Enhanced Tuning** | Channel identification banner, a 3-, 5-, 7- or 10-second banner duration (default 5), Enhanced channel surfing, Quick Channel Guide and Remember last watched channel. Quick Channel Guide requires enhanced surfing. These switches default to on. |

**Program Reminders** lists reminders you have set in the guide. **Backup and Restore**, also in Guide Options, provides local channel configuration backup tools. Keep backup files private.

| Guide Options | Enhanced Tuning |
| --- | --- |
| ![Red Guide Options with guide modes and preview settings](../assets/screenshots/v1.2.0/red-guide-options.png) | ![Green Enhanced Tuning with banner, surfing and Quick Channel Guide settings](../assets/screenshots/v1.2.0/green-tuning-options.png) |

[Both themes in the screenshot gallery](../SCREENSHOTS.md#personal-live-tv)

## Authorized streams and XMLTV

Use **Manage Channels → Add Live Stream** to enter a stream you are authorized to use or choose **Import M3U Playlist**. Supply an optional XMLTV feed and channel ID to map guide listings. Test imported streams in **Manage Channels** before expecting them to appear in the guide. Playback depends on the source, format and device. Seó does not include a bundled internet-channel catalog or TV subscription.

If a personal channel is missing, check the active Plex profile, channel availability and source, then try **Refresh Guide**. See [troubleshooting](troubleshooting.md) and [video playback](video-playback.md).

## Choosing an episode order

- Choose **Original Air Date** to weave episodes from different series and dated movies into one timeline. A program that aired between two parts stays between them.
- Choose **Shuffle Series (Sequential Episodes)** to vary which show comes up while keeping each show's episodes in order. Sequential schedules keep matching (1) and (2) episodes together.
- Balanced channels vary the order of movies and episode blocks. Multi-series rotations give shorter shows more turns.
- Rebuilding a guide can start an ordered channel farther into its lineup. Subsequent programs follow the channel's order.

Air-date ordering depends on Plex metadata. Undated items follow dated ones. When airtimes are unavailable, same-day episodes use season and series information to break ties. This can differ from the broadcast order.
