# BUNDLE-site-fixes-dec25 (Dec 25, 2026)

Two files. Upload both to the root of the GitHub repo, replacing `index.html`.

| File | What it does |
|---|---|
| `index.html` | (1) Home hero says **27** chapters so far, not 21 (both hero copies). (2) When Volume II is showing, a "Jump to a unit" row appears with Units X, XI and XIV. Volume I's row is unchanged. |
| `404.html` | New. A dark "page not found" page with links to the home page and the chapter list. Replaces GitHub's white default. |

Based on the live `index.html` as of Dec 25, 2026 (byte-identical before editing).
No wording was changed beyond the number 21 to 27.

Checked in a browser against a local copy: Volume I view unchanged (9 unit tiles), Volume II view shows 3 tiles that jump to Units X, XI and XIV, and the 404 page renders.

After upload, verify: https://whobelonged.com/#volume-ii (tiles under "Volume II"), and https://whobelonged.com/nonexistent.html (dark page).
