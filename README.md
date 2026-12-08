# Reference

A collection of 70 interactive web projects and visual experiments, served through a self-contained GitHub Pages gallery in [`index.html`](./index.html).

## Gallery Features (`index.html`)

- **Automatic GitHub Trees API Discovery**: When hosted on GitHub Pages (or configured via the **Repo** button), `index.html` queries `https://api.github.com/repos/{owner}/{repo}/git/trees/HEAD?recursive=1` to automatically discover existing and newly added project folders and HTML files without manual manifest updates.
- **Offline Fallback Manifest**: Embeds a complete fallback manifest of all 70 project folders so the gallery works locally or when the GitHub API is unavailable.
- **Static Info Cards**: Displays each folder's name, HTML/No-HTML badge, total file count, and key files without heavy card-level iframes.
- **Search, Filter & Theme Toggle**:
  - Instant search across folder names and file paths (press `/` to focus).
  - Filter tabs for **All**, **With HTML**, and **No HTML** with live folder counts.
  - Dark/Light theme toggle persisted in `localStorage`.
- **In-Page Preview Modal**:
  - **HTML folders**: Loads the project in an embedded `<iframe>` with an **Open in New Tab** button and a file selector when multiple HTML files exist.
  - **Non-HTML folders**: Displays the folder's file list and fetches `PROMPT.md` or `README.md` if present.

## Enabling GitHub Pages

1. Push this repository to GitHub.
2. Open your repository on GitHub and go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Select your default branch (e.g., `main`) and `/ (root)` folder, then click **Save**.
5. Once published, visit `https://<owner>.github.io/<repo>/`. The gallery will auto-detect `<owner>` and `<repo>` from the URL (or you can override them anytime using the **Repo** button in the header).
