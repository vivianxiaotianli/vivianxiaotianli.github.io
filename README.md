# Vivian Xiaotian Li — personal website

Plain HTML/CSS. No build step, no Jekyll (`.nojekyll` turns Jekyll off).

## Publish it (about 10 minutes, all in the browser)

1. **Create a free organization** while signed in as `CuriousCander`: click your avatar (top right), then **Your organizations → New organization → Free**.
   - Organization name: `vivianxiaotianli`. This becomes your address: `vivianxiaotianli.github.io`. (GitHub names can't contain spaces. If it's taken, use `vivian-xiaotian-li`.)
   - After it's created, go to **Settings → Display name** and enter `Vivian Xiaotian Li`.
2. In the new organization, click **New repository**.
   - Repository name: exactly `vivianxiaotianli.github.io`
   - Visibility: **Public**. Free GitHub Pages requires a public repository.
3. In the empty repo, click **uploading an existing file**. Drag in the **contents** of this folder (`index.html`, the other `.html` pages, `assets/`, `.nojekyll`), not the folder itself. Then click **Commit changes**.
   - `.nojekyll` is hidden on Windows. If it doesn't upload, it's fine to skip it.
4. Go to **Settings → Pages**. Under **Build and deployment**, set Source to *Deploy from a branch* and Branch to `main` / `(root)`, then click **Save**.
5. After 1–2 minutes the site is live at `https://vivianxiaotianli.github.io`.

## Before or after publishing: fill these in

| Where | What |
|---|---|
| `index.html`, `publications.html` | Replace `YOUR-LINKEDIN` and `YOUR-ID` (Google Scholar) with your real links, or delete those lines |
| `assets/img/profile.jpg` | Upload a square headshot with **exactly** this name. Until then, a "VL" box shows instead |
| `index.html` → News | EDUCON 2026 shows only the year. Add the month if you want |

## Editing later

In the GitHub web page, open a file, click the ✏️ pencil icon, make your edit, then click **Commit changes**. The site updates in about a minute.

- **News item:** copy one `<tr>...</tr>` row in `index.html` and put the newest row at the top.
- **Publication:** copy one `<div class="pub">...</div>` block in `publications.html`.
- **Writing post:** follow the commented template in `writing.html`, then delete the "Posts coming soon" line.
- **Accent color:** change `--accent` at the top of `assets/css/style.css`.
