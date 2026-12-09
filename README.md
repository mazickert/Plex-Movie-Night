# Movie Night Wheel

Spin a wheel to pick tonight's movie from your own Plex library.

It's a single static page. There is no backend and no database: each visitor signs in with their own Plex account, and the page talks directly from their browser to plex.tv and to their own Plex server. Sign-in tokens stay in that browser's local storage.

## Publish on GitHub Pages

1. Create a new public repository on GitHub (for example `movie-night-wheel`).
2. Upload `index.html` and this `README.md` to the root of the repository (**Add file → Upload files**), then commit.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose branch `main` and folder `/ (root)`, and save.
5. After a minute or two the site is live at `https://YOUR-USERNAME.github.io/movie-night-wheel/`.

To update the app later, upload a new `index.html` to the repository and commit. Pages republishes automatically.

## What visitors need

- A Plex account and a Plex Media Server with a movie library.
- In Plex, **Settings → Network → Secure connections** set to **Preferred**. The page is served over https, so browsers only allow https connections to the server.
- If the browser asks to allow access to devices on the local network, choose **Allow**.

## Troubleshooting

- **"Couldn't reach your server":** some routers block Plex's `plex.direct` addresses (DNS rebinding protection). Allow that name in the router, or turn on **Remote Access** in Plex.
- **Sign-in window never completes:** the page polls plex.tv for up to 10 minutes. Start again with **Sign in with Plex**.
- **Remove access:** use **Sign out** in the app, then revoke the device under **Authorized Devices** in the Plex account settings.

## Privacy

The page has no analytics and stores nothing on any server. It loads two fonts from Google Fonts; remove the `fonts.googleapis.com` links near the top of `index.html` if you'd rather avoid that request.
