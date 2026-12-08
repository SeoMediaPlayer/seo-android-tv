# Discover

Discover browses movie and television metadata from The Movie Database (TMDB). It can match a catalog title to media accessible to your current Plex profile. Seerr is an optional integration for requesting titles from a server you are authorized to use.

## Set up catalog access

You can skip this step if you only want to use your Plex library.

1. Sign in to your TMDB account and follow its application API instructions. Copy the **API Read Access Token** from the API settings for your account. [TMDB application authentication](https://developer.themoviedb.org/v4/docs/authentication-application)
2. In Seó, open **Settings** → **Discover** → **Discover catalog access**.
3. Paste the token using a paired remote keyboard or type it on the TV. Select **Save** and wait for Seó to check it. Keep the token out of screenshots and support reports.
4. Return to **Discover** in the left rail. To remove or replace the token later, return to **Discover catalog access**.

[Discover and Seerr entry points in Settings (earlier Seó screenshot)](../assets/screenshots/full-discover-config.png)

[Discover before catalog access is configured (earlier Seó screenshot)](../assets/screenshots/full-discover-unconfigured.png)

## Browse titles

- **Recommended** lets you choose feeds across movies and television. **Movies** and **TV Shows** limit browsing to the selected media type.
- Select a feed such as **Trending Movies**, **Trending TV Shows**, **Popular Movies**, or **Popular TV Shows**. Other choices include upcoming, top-rated, and theatrical **Now Playing** feeds, depending on the tab.
- Select **Genres** to choose a genre. **Change genre** lets you adjust or clear the filter.
- Open a tile to see the available synopsis, cast, related titles, or trailer. A Discover trailer opens an external app when one can handle its link.
- **Available in your library** means Seó found a verified match accessible to your Plex profile. **Play on Seó** plays an available movie. **View Episodes** opens a matching series. **No verified match in your library** means Seó could not match the catalog entry to an accessible library item.

## Search your library and the catalog

Open **Search** in the rail. Choose **My Library** for Plex, **Discover** for TMDB, or **All** for both groups. Search the Discover results by movie or television category. Your current Plex permissions determine what appears in library results.

In Green, use **Featured Genres** or **Pick a Mood** where available to browse by category. Catalog entries and request actions depend on your connected services and permissions.

## Request a title

After connecting Seerr, open a title card to see its request options and availability. Seerr account permissions and server settings determine which actions appear, including any 4K option. The **Requests** tab appears when the connection is available. Follow the [Seerr configuration](seerr-configuration.md) and [request guide](seerr-requests.md).
