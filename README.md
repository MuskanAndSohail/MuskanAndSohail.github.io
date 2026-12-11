# Muskan Weds Sohail

Static wedding invitation website.

## Publish with GitHub Pages

1. Create a GitHub repository named `YOUR-USERNAME.github.io`, replacing `YOUR-USERNAME` with your GitHub username.
2. Upload the contents of this project to the repository root. Make sure `index.html` is at the top level, alongside the `css`, `js`, and `assets` folders.
3. In the repository, open **Settings → Pages** and set the source to **GitHub Actions**.
4. Push or upload the files to the `main` or `master` branch. The workflow in `.github/workflows/pages.yml` will publish the site.
5. Visit `https://YOUR-USERNAME.github.io/` after the workflow finishes.

You do not need to put your username into the HTML, CSS, or JavaScript. Replace `YOUR-USERNAME` only in the repository name and the URL above. If your default branch has a different name, add it to the workflow's push branches.

The page itself is static, but some fonts, styles, images, video, audio, and the map are loaded from external services. Those services must remain available for those parts of the site to display.

## Preview locally

From the project folder, run:

```powershell
python server.py 8080
```

Then open `http://localhost:8080`.
