# Anastasiia Yurchuk — Portfolio

Static website (one `index.html` + `img/` folder). No build step needed.

## Publish on GitHub Pages

1. Create a new repository on GitHub, e.g. `portfolio` (Public).
2. Click **Add file → Upload files** and drag in everything from this folder
   (`index.html`, `img/`, `.nojekyll`, `README.md`). Commit.
3. Go to **Settings → Pages**. Under *Build and deployment* choose
   **Deploy from a branch**, branch **main**, folder **/ (root)**. Save.
4. After about a minute your site is live at
   `https://<your-username>.github.io/portfolio/`

Tip: name the repository `<your-username>.github.io` to get the shorter
address `https://<your-username>.github.io/`.

## Custom domain (optional)

In **Settings → Pages → Custom domain** enter your domain (e.g. `anastasiiayurchuk.com`),
then add the DNS records GitHub shows you at your domain provider.

## Editing

All text is in `index.html`. Images live in `img/`; replace a file with one of the
same name to swap a picture.
