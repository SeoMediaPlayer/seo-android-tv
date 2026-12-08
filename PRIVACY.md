# Seó — Privacy Policy

**Effective date:** December 1, 2026

## 1. Overview

Seó is an independent Android TV application that allows users to browse and play media from Plex Media Servers they are authorized to access.

Seó is free and contains no advertising.

The Seó developer does not operate a centralized user-account platform, advertising network, analytics service or automatic crash-reporting service.

Seó communicates with the servers and third-party services necessary to provide its features.

## 2. Information stored on your device

Seó may store the following information locally:

- Application settings and preferences.
- Playback and display preferences.
- Server connection information.
- Plex account and profile session information.
- Optional TMDB API credentials.
- Optional Seerr session information.
- Cached artwork and metadata.
- Personal Live TV channel definitions, schedules, favorites, and optional user-supplied M3U stream or XMLTV guide addresses.
- Information necessary to maintain application functionality.
- Local diagnostic records about application activity, network status and playback. See [Diagnostics](manual/diagnostics.md) for controls and export.

Plex credentials, TMDB credentials and saved Seerr session information use encrypted local storage backed by Android Keystore.

Credential storage is excluded from Seó's Android backup rules. Other eligible application settings may be backed up according to your device and account configuration.

## 3. Information communicated to connected services

| Service | Purpose and information |
|---|---|
| Plex | Device authorization, account authentication, profile selection, library access and media playback. |
| Plex Media Server | Media and artwork requests, playback progress, watched status and other library-related operations. |
| TMDB, when configured | User-supplied API credentials, title searches, metadata identifiers, artwork and related catalog requests. |
| Seerr, when configured | Authentication, title searches, availability information and media requests authorized by the user. |
| User-configured Live TV sources | Playlist, program guide, logo, and stream requests sent to the sources you configure. Stream or guide URLs can include credentials supplied by you; Seó does not send your Plex credentials to those sources. |
| External trailer applications | Information necessary to open the selected trailer in a compatible external application. |

These services operate independently of Seó and may collect or retain information according to their own privacy policies and configurations.

- [Plex privacy information](https://www.plex.tv/about/privacy-legal/)
- [TMDB privacy policy](https://www.themoviedb.org/privacy-policy/)
- [Seerr documentation](https://docs.seerr.dev/)

## 4. Advertising, tracking and analytics

Seó does not contain advertising or developer-operated behavioral analytics.

The Seó developer does not sell personal information or use application data for targeted advertising.

Connected services may have separate data collection practices outside the control of Seó.

## 5. Network security

Users should connect to trusted servers and use HTTPS where available.

Seó provides an optional local HTTP connection setting for compatible Seerr installations on trusted private networks.

HTTP connections are not encrypted. Enabling this option may expose credentials, session information or requests to parties capable of observing the network connection.

Users should leave this option disabled unless it is necessary and appropriate for their network.

## 6. Data retention and deletion

Locally stored information may remain on your device until it is removed through application controls, cache management, Android storage controls or uninstallation.

Diagnostic records roll off after 24 hours or at the 25 MB storage limit. You can disable logging, clear the local records or choose to export them. Exported copies are managed separately.

Users can:

- Sign out of Plex.
- Disconnect Seerr.
- Remove their optional TMDB credentials.
- Revoke service credentials through the issuing service.
- Clear Seó's local application storage.
- Uninstall Seó.

Removing locally stored information does not automatically delete information held by Plex, TMDB, Seerr or other connected services.

Contact the relevant service or server administrator to manage information retained by that service.

## 7. Downloads and technical support

Seó is distributed through its official GitHub repository.

GitHub provides download hosting, documentation and issue-reporting functionality. GitHub's own privacy policy and terms apply when using those services.

[GitHub privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)

If you voluntarily submit a support request, the developer may receive the information you choose to provide and use it to investigate and respond to your request.

Public GitHub issues may be visible to other people. Do not include passwords, authentication tokens, API keys, Plex pairing codes, private server addresses or other sensitive information in public reports.

Security-sensitive information should be submitted through the procedures described in [Security](SECURITY.md).

## 8. Household profiles

Seó supports Plex Home profiles where available.

Profile permissions, content restrictions and account management are controlled by Plex and the relevant server administrator.

Seó does not operate a separate account-registration service.

## 9. Changes to this privacy policy

This policy may be updated when Seó's functionality, connected services or data-handling practices change.

The current version will be available in the official Seó GitHub repository, with an updated effective date where applicable.

## 10. Contact

For privacy questions or requests concerning information voluntarily supplied to the developer, contact the publisher, Seó, at [seo.mediaplayer@gmail.com](mailto:seo.mediaplayer@gmail.com).

Official repository:

<https://github.com/SeoMediaPlayer/seo-android-tv>
