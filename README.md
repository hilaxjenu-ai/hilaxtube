# HilaxTube — GitHub Pages Deployment Bundle

Built 100% from your `HilaxTube-Blogger-Theme-v4_4-download.xml` UI, styles, and scripts, with play-time direct stream URL resolution wired into the custom player.

## Files Included
- `index.html` — Full HilaxTube web UI extracted from your XML.
- `HilaxTube-Blogger-Theme-v4_4-download.xml` — Updated Blogger theme XML with play-time stream extraction helper.
- `.github/workflows/deploy.yml` — GitHub Actions workflow for GitHub Pages deployment.

## How to Deploy on GitHub
1. Create a new GitHub repository and upload all files from this bundle (`index.html`, `HilaxTube-Blogger-Theme-v4_4-download.xml`, and `.github/workflows/deploy.yml`).
2. In your GitHub repository go to **Settings → Pages**.
3. Under **Build and deployment → Source**, select **GitHub Actions** (or **Deploy from a branch** → `main` / `/ (root)`).
4. Push to `main` (or run the workflow manually under **Actions**) and open your published `*.github.io` URL.
