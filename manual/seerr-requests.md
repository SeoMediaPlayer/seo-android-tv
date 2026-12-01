# Request movies and series

With [Seerr configured](seerr-configuration.md) and [Discover set up](discover.md), open a title in **Discover**. Plex library matching and Seerr status are shown separately. A title may exist on the server Seerr scans while your active Plex profile cannot play it. If Seó finds a movie in your accessible library, choose **Play on Seó**. Choose **View Episodes** for a matched series.

## Submit a request

1. Look for **Request Movie** or **Request Series** on the title details page. An **in 4K** action may also appear if the account and server support it. Actions depend on permissions, availability and existing requests.
2. For a series, review the preselected eligible seasons and use the season controls to remove any you do not want.
3. Choose **Submit request** when ready. Seerr may put it in a queue for approval. The request is a message to your configured service. Playback becomes possible after media arrives in a Plex library you can access.

A missing request button can indicate existing media, an in-progress request, no eligible seasons, missing permissions or an unavailable status check. If available, choose **Check Seerr status**. If submission times out or its result is uncertain, check **Requests** or the Seerr web UI before trying again so you can avoid creating a duplicate.

## Review requests

If **Requests** is missing, [check the Seerr connection in Settings](seerr-configuration.md#connect-your-tv) and try opening Discover again.

Open **Discover → Requests** when connected. Use **Refresh** for current status and **Previous page** or **Next page** when those controls appear. Select a request to open its title. If an eligible pending request shows **Cancel request**, choose it and then **Confirm cancellation**. For approval or other administration, use the Seerr web UI with an authorized account.

| Status | Meaning |
|---|---|
| Pending Approval | Waiting for someone with approval rights. |
| Approved | Seerr accepted the request for fulfillment. |
| Requested | The title or season is already in Seerr’s request workflow. |
| Processing | Seerr reports acquisition or processing in progress. |
| Partially available | Seerr reports that some content, such as some seasons, is present. |
| Available | Seerr reports it present. Your Plex profile permissions still determine playback. |
| Declined | The request was declined. |
| Failed | Seerr reports a failed request. Ask the administrator to check the server. |
| Unknown | The server response did not establish a recognized state. Check the web UI. |

[Seerr user and request permissions](https://docs.seerr.dev/using-seerr/settings/users/) · [Seerr service defaults](https://docs.seerr.dev/using-seerr/settings/services/).
