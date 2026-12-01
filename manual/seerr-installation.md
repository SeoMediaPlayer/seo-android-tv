# Install Seerr

Seerr is a separate, optional web application for managing requests for a media library. It can check which titles Plex already has and let users ask for movies or television. Seó talks to Seerr to view and submit requests. Seerr administrators can configure Radarr for movies and Sonarr for television to process approved requests. Only connect services and media sources you are authorized to use. Seó can browse and play your Plex libraries without Seerr. [Seerr documentation](https://docs.seerr.dev/).

## Choose a supported installation

Seerr recommends Docker. Its official docs also cover advanced build-from-source, Kubernetes and Nixpkgs installations. The third-party installation section describes community-maintained approaches. If you already have a working Seerr server, skip to [Seó configuration](seerr-configuration.md). [Official installation choices](https://docs.seerr.dev/getting-started/).

For Docker, install Docker and Compose on a supported host. On Windows, follow Seerr’s Docker Desktop instructions, which require the WSL 2 backend and use a named volume for persistent data. On Linux or macOS, follow the upstream path and directory ownership guidance if you prefer a bind mount. [Docker installation by operating system](https://docs.seerr.dev/getting-started/docker/).

Here is a minimal Compose example using a persistent named volume. Start from the full upstream example if you need its health check or platform-specific settings. Keep the host port reachable only on the trusted network or through a correctly configured private HTTPS proxy.

```yaml
services:
  seerr:
    image: ghcr.io/seerr-team/seerr:latest
    init: true
    ports:
      - "127.0.0.1:5055:5055"
    volumes:
      - seerr-data:/app/config
    restart: unless-stopped
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL

volumes:
  seerr-data:
```

1. Save the configuration as `compose.yaml`. Run `docker compose up -d` from its directory.
2. This example binds the port to the host loopback interface. Open the web UI on the host for first-run setup. For TV access, configure trusted HTTPS through a private reverse proxy, or deliberately bind to the host’s private LAN address and restrict the firewall to trusted clients. Port 5055 is the default.
3. Choose Plex as the media server and sign in to the Plex account with the access required to configure it. Select or enter the Plex server in Seerr. In **Settings → Media Server**, sync libraries and select the libraries you want Seerr to scan.
4. In Seerr, import existing Plex users or create local users if appropriate. Give each person only the request permissions they need, and review approval and quota settings.
5. If fulfillment is required, add an authorized Radarr and/or Sonarr instance in **Settings → Services**. Test the connection in Seerr and choose the applicable default server, quality profile and root folder. A separate 4K setup may require separate defaults. Keep the automation API keys in Seerr.
6. Verify that a permitted user can sign in to Seerr in a web browser on the same network as the TV. Check that library availability is visible before connecting Seó.

[Seerr media server settings](https://docs.seerr.dev/using-seerr/settings/mediaserver/) · [Adding users](https://docs.seerr.dev/using-seerr/users/adding-users/) · [Seerr automation service setup](https://docs.seerr.dev/using-seerr/settings/services/).

## Keep the server private

Use HTTPS with a certificate trusted by Android TV whenever possible. The Seerr team documents a subdomain for supported reverse-proxy deployments. If the proxy shares a host with Seerr and the setup permits it, bind the upstream port to localhost or use a private container network so only the proxy can reach it. For direct LAN access, scope firewall rules to trusted clients and avoid router port forwarding. Prefer managed private access for remote users. Plain HTTP exposes passwords, account tokens or session data to others who can observe the connection. Seó’s LAN HTTP option is for a trusted local network with a private IPv4 address. [Seerr reverse proxy guidance](https://docs.seerr.dev/extending-seerr/reverse-proxy/) · [Configure Seerr in Seó](seerr-configuration.md).
