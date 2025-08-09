# Xogta Qadiimka (Prop Site)

This folder is **GitHub Pages ready**. It’s a static site with all images embedded directly inside the HTML, so there’s no `assets/` folder to worry about.

## Files
- `index.html` — homepage
- `bardhere-fire.html` — full Bardhere article page
- `README.md` — these instructions

## Quick Publish on GitHub Pages (Web Upload)
1. Create a new public repo on GitHub (e.g., `xogta-qadiimka`).
2. Click **Add file → Upload files** and drag in **`index.html`** and **`bardhere-fire.html`** (and `README.md` if you want it in the repo).
3. Click **Commit changes**.
4. Go to **Settings → Pages**.
5. Under **Source**, choose:
   - **Branch:** `main`
   - **Folder:** `/ (root)`
6. Click **Save**. In ~1–2 minutes your site will be live at:
   `https://YOUR-USERNAME.github.io/REPO-NAME/`

## Publish with Git (Command Line)
```bash
# In Terminal / Command Prompt
cd path/to/Xogta_Qadiimka_GitHub_Ready

git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/xogta-qadiimka.git
git push -u origin main
```

Then enable **GitHub Pages** under **Settings → Pages** using `main` and root (`/`).

## Notes
- All images are embedded (Base64), so everything works offline too.
- If you want a custom domain later, add a `CNAME` file at the repo root with your domain name and update DNS.
- If you create subpages, make sure links are **relative** (e.g., `href="bardhere-fire.html"`), not absolute.
