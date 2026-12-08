# Configure Seerr in Seó

Seerr is optional. Ask your Seerr administrator for the server address and which sign-in option to use. See [Install Seerr](seerr-installation.md).

## Connect your TV

1. Open **Settings → Discover → Discover and Seerr**.
2. Enter the **Server URL** given to you by the Seerr administrator. For HTTPS, include the scheme, for example `https://seerr.example.com`. Enter the server’s base address without credentials, query parameters or a URL fragment.
3. Choose **Test Connection**. A successful test confirms that Seó reached Seerr without sending credentials. It does not check request privileges.
4. Choose **Connect with Plex profile** to link the selected eligible Plex profile. If Seó displays a fresh pairing code, use [plex.tv/link](https://plex.tv/link) on a phone or computer with the selected Plex account. Return to the TV and verify the **Account** shown in the dialog.
5. For an administrator-provided local Seerr account, choose **Use separate Seerr login**, fill **Seerr email** and **Seerr password**, then choose **Connect with Seerr account**. The provider must allow local sign-in. Switch back with **Use Plex profile**.

[Discover and Seerr entry points in Settings (earlier Seó screenshot)](../assets/screenshots/full-discover-config.png)

Seó verifies the Plex-linked identity before accepting that sign-in. If the Plex profile cannot be verified or has no eligible account, ask the Seerr administrator about an authorized separate local account. Plex Home access and Seerr permissions are separate. [Seerr Plex prerequisites](https://docs.seerr.dev/using-seerr/plex/) · [Seerr sign-in and permission settings](https://docs.seerr.dev/using-seerr/settings/users/).

## Use local HTTP only on a trusted LAN

When HTTPS is unavailable on a trusted private LAN, turn on **Allow local HTTP connections** and acknowledge the warning when prompted before signing in. Use a private numeric IPv4 address and the configured port, in the form `http://<private-IPv4>:5055`. Replace the address placeholder with the value from your server administrator. The option does not accept public HTTP addresses, hostnames over HTTP, IPv6 over HTTP, or invalid TLS certificates. Seó does not follow Seerr redirects, so enter the final HTTPS URL directly. Keep the exception off for HTTPS connections and for networks you do not control.

## Reconnect or change servers

Use **Reconnect** to retry a saved setup, then choose the corresponding account option. Use **Disconnect** and confirm if you need to clear the active profile’s connection or enter a different server URL. Test that the web interface opens on a device using the same network. Check the port, scheme, TLS certificate and firewall if the test fails. If the connection passes but requests are unavailable, ask the administrator to verify the account, the permitted media types, and request quotas.

Continue with [requests](seerr-requests.md) or [troubleshooting](troubleshooting.md).
