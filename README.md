# Portfolio

Personal portfolio and CV for Ogbonnaya Precious Okore.

- `index.html`: the website (a single static page with no build step)
- `Ogbonnaya_Precious_Okore_CV.pdf`: the one-page CV, linked from the site
- `cv/cv.html`: the source of the CV. Edit this, then regenerate the PDF.

## Publish on GitHub Pages

The site will be served at `https://ogbx.github.io`, the address printed on the CV.

1. On GitHub, create a new public repository named exactly `OGBx.github.io`.
2. From this folder, run:

   ```bash
   git init
   git add .
   git commit -m "Add portfolio"
   git branch -M main
   git remote add origin https://github.com/OGBx/OGBx.github.io.git
   git push -u origin main
   ```

3. In the repository, open **Settings → Pages**. Set **Source** to "Deploy from a branch", choose `main` and `/ (root)`, and save.
4. Open https://ogbx.github.io after a minute or two.

## Regenerate the CV PDF after editing `cv/cv.html`

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --no-pdf-header-footer --print-to-pdf=Ogbonnaya_Precious_Okore_CV.pdf "file://$PWD/cv/cv.html"
```

Make sure the result is still one page.
