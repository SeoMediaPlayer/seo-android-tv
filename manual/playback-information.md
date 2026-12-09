# Stats for Geeks

During video playback, open the controls and select **Stats for Geeks**. The panel combines player measurements, display information and Plex session data. Fields can be absent when the player or server has no value to report.

## Video

![Stats for Geeks in Red during Live TV playback](../assets/screenshots/v1.2.0/red-stats-for-geeks.png)

| Field | Meaning |
|---|---|
| Resolution and codec | Frame width and height and the video format the player reports. |
| Source fps and display Hz | Reported video frames per second and the current screen refresh rate. |
| Track bitrate | The reported bitrate for the video track in megabits per second. Network throughput is a separate measurement. |
| Source HDR and display HDR | The HDR label reported for the video and the HDR formats the display declares. Use the TV to confirm its actual picture mode. |
| Decoder | The video decoder name reported for this session. |
| Frames | Video buffers rendered or dropped by the decoder. |
| Video conversion | A description of the video conversion when the Plex session reports one. |

## Audio

| Field | Meaning |
|---|---|
| Codec and channels | The selected track's audio format and channel layout where known. |
| Sample rate | Audio samples per second, in hertz, as reported for the track. |
| Track number and language | The selected audio track's position among the currently selectable tracks and its language if available. |
| Audio conversion and audio decoder | Conversion reported by Plex and the local decoder name when available. |
| Sink policy | **Device automatic** or **Decode to PCM**, as selected for Seó's video audio output. |
| Available outputs | Output types Android reports, such as HDMI, built-in speaker or Bluetooth. More than one can be listed. |

## Playback and subtitles

| Field | Meaning |
|---|---|
| Position and duration | The current time and known total running time. |
| Buffered ahead | Playable time already buffered after the current position. |
| State and speed | Playing, Paused, Buffering, Ended or Idle, and the speed reported by the player. |
| Container | The media container type when available. |
| Plex playback method | Plex's report of **Direct Play**, **Direct Stream**, or **Transcoding**. **Unavailable** means the session data could not provide it. |
| Requested path | Which path Seó requested, such as the original part, server remux or server transcode. |
| Recovery trigger | A reason for attempting playback recovery, when available. A remux may copy the original video while Plex converts an audio track. Check the video and audio details separately. |
| Rebuffer events | Count and completed duration of observed interruptions after playback starts. |
| Display mode | Physical width and height of the current display mode. |
| HDMI encoded output | The panel explicitly shows that the player has no encoded HDMI output reading. Consult receiver or TV diagnostics to verify delivered output. |
| Subtitles | The selected subtitle track's diagnostic label, or **Off**. |

When asking for help, describe the available metrics and whether the problem occurs with a single title or multiple titles. Review and redact personal titles, account details, addresses and credentials before sharing a screenshot. See [troubleshooting](troubleshooting.md).
