# RoyalRoad RSS Builder

A static, single-file web app that builds a combined RoyalRoad RSS feed from a list of fictions. Successor to the `extract.py` script — now runnable in the browser and hostable on GitHub Pages.

## What it does

- **Add a novel** — paste a full or short fiction link (`https://www.royalroad.com/fiction/156215/...`). It pulls the numeric ID and fetches the novel's title from RoyalRoad's RSS feed.
- **Import an existing feed** — paste a syndication URL (`.../fiction/syndication/92144,106438,...`); every ID is extracted and each title is fetched.
- **Generated RSS feed** — a live `.../fiction/syndication/{ids}` link you can copy or open. Subscribe to it in any RSS reader.
- **Edit / re-fetch / remove** — click a title to rename it, `↻` to re-fetch, `✕` to remove.
- **Clear all data** — wipes the list and localStorage.
- Everything persists in your browser via **localStorage**.

## The CORS proxy

GitHub Pages is static, and RoyalRoad blocks cross-origin browser requests (CORS). To read titles, the app routes the RSS request through a public CORS proxy (default: `allorigins.win`). If fetches start failing, the proxy is probably down — open **"Title fetch failing? Change the CORS proxy"** at the bottom and pick another. Titles can always be edited by hand, so a dead proxy never blocks you (you'll just get a fallback title from the URL slug).

## Hosting on GitHub Pages

1. Create a new GitHub repository and push these files (`index.html`, `README.md`).
2. In the repo: **Settings → Pages**.
3. Under **Build and deployment**, set **Source = Deploy from a branch**, **Branch = main**, folder **/ (root)**, then **Save**.
4. After a minute the site is live at `https://<your-username>.github.io/<repo-name>/`.

## Running locally

Just open `index.html` in a browser — no build step, no server needed.
