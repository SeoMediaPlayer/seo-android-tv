# Connect Seó to Plex

Plex Media Server organizes your personal media. Seó is an independent Android TV client that browses and plays the libraries that your Plex account or Plex Home profile can access. It needs a Plex account and access to a Plex Media Server. If someone already shares a server with you, accept their library invitation and start with **Link the TV** below.

## Link the TV

1. Open **Seó** from your TV’s **Apps** list and choose **Sign in with Plex**.
2. On your phone or computer, go to [plex.tv/link](https://plex.tv/link). Sign in to the Plex account that has access to your library. Enter the temporary code shown on the TV and approve the link.
3. Return to Seó. If you see **Available Plex servers**, select the server you want. Open a library from the left menu to start browsing.

<!-- Screenshot placement: assets/screenshots/plex-sign-in.png. Caption: Choose Sign in with Plex on the TV. Enter the temporary code only on Plex’s official site. -->

<!-- Screenshot placement: assets/screenshots/plex-server-selection.png. Caption: Choose your server from Available Plex servers if this screen appears. -->

Keep the pairing code private. If you’re already signed in and need to link a different account, open **Settings → Plex Server → Manage Plex connection**. [Plex sign-in help](https://support.plex.tv/articles/203395277-connect-app-to-your-plex-account/)

## Set up a library

1. Install [Plex Media Server](https://www.plex.tv/media-server-downloads/) on a supported computer or NAS that can access your media files.
2. Start the server and open the Plex web app. Sign in to Plex and complete the server setup wizard.
3. Add a library for each type of content you want to browse. Choose the appropriate Movies, TV Shows or Music library type and select its folders. Wait for the scan.
4. Play a known item in the Plex web app with the account you want to use on the TV. This helps confirm the server, library and account are ready before linking Seó.

See [Plex’s server setup guide](https://support.plex.tv/articles/200264746-quick-start-step-by-step-guides/) and [Plex library access](https://support.plex.tv/articles/201105738-creating-and-managing-server-shares/).

## Manage the connection

[Plex Server settings with personal connection details hidden (earlier Seó screenshot)](../assets/screenshots/full-plex-settings.png)

- If the connected account or server is wrong, check **Settings → Plex Server**. **Switch Plex server** may appear when Seó has more than one known server. Otherwise choose from **Available Plex servers** when the list is shown.
- If discovery fails, confirm the TV can reach the server, verify the account has access in Plex Web, then use **Retry server discovery** or **Reconnect to Plex** where shown.
- If the server admin gives you a reachable address, expand **Advanced · Manual server override**, enter **Server address (optional)** and **Port**, then choose **Test manual server**. Plex commonly uses port 32400, but use the value from your administrator. Keep server security settings enabled.
- To replace the linked Plex account, open **Manage Plex connection**, select **Sign out of Plex**, then use **Sign in with Plex**. If pairing fails, use **Retry Plex sign-in** and obtain a fresh code.

## Plex Pass and remote access

Seó is free. Plex sets its own rules for account access, remote playback, and server features. Plex’s remote-playback requirements list an active Plex Pass on the server admin or viewer’s account or an active Remote Watch Pass on the viewer’s account for affected remote personal video playback. Plex also lists separate Plex Pass requirements for generating intro markers on the server and for using its intro-skipping feature. Seó uses markers supplied by the server. [Plex intro requirements](https://support.plex.tv/articles/skip-content/). Verify the current rules for your account before relying on remote streaming. [Plex remote playback requirements](https://support.plex.tv/articles/requirements-for-remote-playback-of-personal-media/) · [Plex remote access setup](https://support.plex.tv/articles/200289506-remote-access/).

Continue with [Plex Home profiles](plex-home.md) or [troubleshooting](troubleshooting.md).

## Sign in with a phone

Scan the QR code on the pairing screen to open the displayed Plex address. Enter the code from your TV and follow the prompts on your phone.
