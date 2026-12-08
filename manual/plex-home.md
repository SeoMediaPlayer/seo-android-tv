# Plex Home profiles

Plex Home lets people in a household use different profiles on the same TV. Plex decides what content each profile can see. To use a managed profile, first link Seó with a full Plex account that belongs to the Home. A managed profile is selected after the TV is linked. [Plex Home overview](https://support.plex.tv/articles/203815766-what-is-plex-home/) · [Managed accounts](https://support.plex.tv/articles/203948776-managed-users/).

## Switch profiles

[Plex Home profile picker with names and avatars hidden (earlier Seó screenshot)](../assets/screenshots/full-plex-profiles.png)

1. Open **Settings → Plex Server → Change Plex user** when the choice is available.
2. On **Who's Watching?**, choose a profile using the remote.
3. If **Enter PIN for …** appears, enter the profile’s four digits and select **Unlock**. Keep the PIN private. This uses the profile’s Plex Home PIN, which is distinct from the TV pairing code.
4. Confirm that the chosen profile has the expected libraries. If Plex does not authorize the profile for the selected server, check its library access with the server administrator.

## Choose a startup preference

In **Settings → Plex Server → Startup User**, choose one of these options.

- **Automatically sign in as last user** is the default. Seó tries to reuse the last active profile when its remembered session is available and still accepted.
- **Ask who's watching at startup** opens the profile selection screen on startup.

Use the Plex web app to add profiles, change library permissions, or change a profile PIN. If the session expires, Seó may need the profile chosen again or a fresh Plex account link. Fast user switching may require internet access to Plex even when your server is on your home network. [Reset or change a Plex PIN](https://support.plex.tv/articles/204245033-i-forgot-my-plex-account-pin-how-can-i-reset-it-how-can-i-change-my-pin/).

If you use Seerr, check the active TV profile and the Seerr account shown in **Discover and Seerr** before making a request. [Configure Seerr in Seó](seerr-configuration.md).
