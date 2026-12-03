# Playlist Reverser for TIDAL

**Live page:** https://pxaxf.github.io/playlist-reverser/

A single web page that reverses the track order of TIDAL playlists. Open a playlist by its link, or log in and tick one or several of your playlists. Playlists you created can be reversed in place; any other playlist is reversed into a new copy in your account.

It runs entirely in your browser and talks only to TIDAL's official API. There is no server, no tracking and no ads. Not made by or affiliated with TIDAL.

## One-time setup

### 1. Publish the page (GitHub)

1. Repository **Settings → General → Danger Zone → Change visibility → Public**. GitHub Pages on a free account only works for public repositories.
2. **Settings → Pages**: Source "Deploy from a branch", branch `main`, folder `/ (root)`, Save.
3. After a minute the page is live at https://pxaxf.github.io/playlist-reverser/

### 2. Create a TIDAL developer app

1. Go to https://developer.tidal.com/dashboard and sign in with your TIDAL account.
2. Create an app.
3. Add this redirect URI exactly: `https://pxaxf.github.io/playlist-reverser/`
4. Turn on the scopes `playlists.read`, `playlists.write` and `collection.read`.
5. Copy the app's **Client ID** (the client secret is not needed).

### 3. Use it

1. Open the page and paste the Client ID once. To skip even that, put it into `const CLIENT_ID = ""` near the top of the script in `index.html`.
2. Either paste a playlist link and click **Continue**, or click **Log in with TIDAL** and pick from all your playlists.
3. Choose **Reverse in place** or **Make reversed copies**, then start.

## What it does

- **All playlists:** lists the playlists you created and the ones saved to your collection (including those inside folders). Tick one or many; **Select all** respects the filter.
- **Links:** accepts `tidal.com/playlist/…`, `tidal.com/browse/playlist/…` and `listen.tidal.com/playlist/…` links.
- **In place:** moves the tracks into reverse order, then reads the playlist back to confirm. If the order does not check out, it repeats the moves one track at a time.
- **Copies:** creates "<name> (reversed)" with the same visibility, adds the tracks in reverse order, and reports tracks TIDAL would not add (usually ones no longer available).
- **Undo:** puts in-place playlists back and deletes the copies made in the last run.
- Rate limits and short outages are retried. Every write carries an idempotency key, so a retried request is never applied twice.

## What it keeps

- Your login is held in memory only and is never written to disk. It ends when you close the tab or click **Log out and clear**.
- During login, a one-time code and a pasted link sit in the tab's session storage for a few seconds and are removed as soon as you return.
- After each run and each undo, the page clears everything it stored. API requests are sent with `no-store`, so the browser does not cache them.
- The only thing that stays is the Client ID setting, unless you hardcode it in the file.

## Limits

- Your liked tracks are not a playlist, and TIDAL's API cannot reorder them.
- Large playlists take a while, because each change is a separate request. Keep the tab open until it says it's finished.
