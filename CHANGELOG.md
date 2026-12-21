# Release history

## Seó 1.4.0

## New Features

Scan the QR code on your TV to open Plex sign-in on your phone. You can still type the address and enter the code manually. Choose separate starting pages and title styles for movie and TV libraries.

## Live TV Improvements

- Choose **Original Air Date** to weave episodes from different series and dated movies into one timeline. A program that aired between two parts stays between them.
- Choose **Shuffle Series (Sequential Episodes)** to vary which show comes up while keeping each show's episodes in order. Sequential schedules keep matching (1) and (2) episodes together.
- Balanced channels vary the order of movies and episode blocks. Multi-series rotations give shorter shows more turns.
- Rebuilding a guide can start an ordered channel farther into its lineup. Subsequent programs follow the channel's order.

## Visual Improvements

Turn on the library hero banner for a larger view of the highlighted title. Revised backdrop framing leaves more room above faces. Updated section headings, poster badges and playback rows make it easier to spot the selected item.

## Audio and Playback Improvements

Use **Skip to Movie** or **Skip to Episode** to leave the remaining trailers and start the title. Set movie and TV theme volumes independently. Movie themes use revised buffering. During playback, the player can retry stalled audio and switch to PCM when needed.

## Bug Fixes

Actor pages rank credits by their relevance to the performer. Plex connection controls are easier to reach from Settings. Guide updates rebuild affected programming when a channel's inputs change.

## Performance and Stability

Playback recovery checks whether buffered audio is advancing before intervening. Guide generation uses repeat protection when a small pool would otherwise replay titles too quickly.

## Installation and Upgrade Information

Download **Seo-AndroidTV-1.4.0.apk** and compare its SHA-256 hash with the accompanying checksum. On Android TV 6.0 or newer, open the APK and choose **Update** if Seó is installed. Keep the existing app and its data in place.

## Known Issues

Air-date ordering depends on Plex metadata. Undated items follow dated ones. When airtimes are unavailable, same-day episodes use season and series information to break ties. This can differ from the broadcast order.

[Release and downloads](https://github.com/SeoMediaPlayer/seo-android-tv/releases/tag/v1.4.0)

## Seó 1.3.0

- Added bounded Plex playback recovery for eligible compatibility errors. Seó tries to remux first and can fall back to conversion when supported.
- Refined the Live TV channel banner and extended the cinematic pause screen to personal Live TV in both themes.
- Improved automatic Live TV audio language selection and added more detail to playback diagnostics and recovery reporting.

[Seó 1.3.0 release notes and downloads](https://github.com/SeoMediaPlayer/seo-android-tv/releases/tag/v1.3.0)

## Seó 1.2.0

- Seamless fullscreen Live TV channel switching, with channel identification, surfing, last-channel recall and Quick Channel Guide.
- Application clock with browsing and pause visibility and 12- or 24-hour time.
- Cinematic pause screen with title information and compact video controls.
- Player Experience settings for auto play, countdown, Passout Protection, seeking, rewind-on-resume, and intro and credits markers.
- Cinema Experience with playable Plex library trailers and optional pre-roll from an Intros library.
- Local diagnostics and refreshed startup wording.

[Seó 1.2.0 release notes and downloads](https://github.com/SeoMediaPlayer/seo-android-tv/releases/tag/v1.2.0)

## Seó 1.1.0

- Original Red and optional Emerald Noir Green interfaces with persistent theme selection.
- Personal Live TV channels from Plex collections, with On Now, On Later, guide preview, favorites, and reminders.
- Green cinematic details, landscape shelves, episode browsing, and improved collection artwork.
- Refined Discover browsing and optional Seerr requests.
- Visible settings choices and accumulated playback refinements.

## Seó 1.0.0

First release for Android TV. Browse and play Plex movies, series and music, switch Plex Home profiles, and explore vertical Collections. Discover can use TMDB, and optional Seerr integration adds request browsing and submission. Playback includes track selection and Stats for Geeks where information is available.

[Download and verification](DOWNLOAD.md) · [GitHub Releases](https://github.com/SeoMediaPlayer/seo-android-tv/releases) · [Compatibility](manual/compatibility.md)
