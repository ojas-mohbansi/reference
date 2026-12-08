# Reference

A collection of 70 interactive web projects and visual experiments, served through a self-contained GitHub Pages gallery in [`index.html`](./index.html).

## Gallery Features (`index.html`)

- **Automatic GitHub Trees API Discovery**: When hosted on GitHub Pages (or configured via the **Repo** button), `index.html` queries `https://api.github.com/repos/{owner}/{repo}/git/trees/HEAD?recursive=1` to automatically discover existing and newly added project folders and HTML files without manual manifest updates.
- **Offline Fallback Manifest**: Embeds a complete fallback manifest of all 70 project folders so the gallery works locally or when the GitHub API is unavailable.
- **Inline Live Card Previews**: HTML folder cards render a scaled live `<iframe>` preview directly inside the card, lazy-loaded via `IntersectionObserver` and automatically unloaded when scrolled far offscreen so all 70+ folders stay fast. Non-HTML folder cards display a clean styled placeholder.
- **Direct New-Tab Opening**: Clicking any card opens the folder's HTML page directly in a new tab (`target="_blank"`).
- **Search, Filter, Sort & Density**:
  - Instant search across folder names and file paths (press `/` to focus, `Esc` to clear or blur).
  - Filter tabs for **All**, **With HTML**, **No HTML**, and **Favorites** (with live counts).
  - Sort dropdown (**A–Z**, **Z–A**, **Most Files**, **Favorites First**).
  - Grid density toggle (**Compact**, **Comfortable**, **Large**) persisted in `localStorage`.
  - Dark/Light theme toggle persisted in `localStorage`.
- **Card Actions & Discovery**:
  - **Star / Favorite** button on each card (persisted in `localStorage`).
  - **Copy Prompt** button on cards with `PROMPT.md` to copy the prompt to the clipboard.
  - **Surprise Me** button in the header to open a random HTML prototype in a new tab.

## Enabling GitHub Pages

1. Push this repository to GitHub.
2. Open your repository on GitHub and go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Select your default branch (e.g., `main`) and `/ (root)` folder, then click **Save**.
5. Once published, visit `https://<owner>.github.io/<repo>/`. The gallery will auto-detect `<owner>` and `<repo>` from the URL (or you can override them anytime using the **Repo** button in the header).
