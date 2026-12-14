# Monalisha Pokharel — Portfolio

Personal portfolio site: full stack developer in Lalitpur, Nepal.
Live at **https://monalishapokharel.github.io**

Plain HTML and CSS: no build step and nothing to install.

## Files
- `index.html`: the whole site
- `Monalisha-Pokharel-CV.pdf`: the file behind the "Download CV" button
- `photo.jpg` (optional): add your photo, then swap it in where `index.html` says "To show your photo"

## Publish on GitHub Pages
1. On GitHub, create a **public** repository named exactly `monalishapokharel.github.io`.
2. Push this folder to it (see the commands below).
3. Go to the repo's **Settings → Pages** and check that Source is "Deploy from a branch", branch `main`, folder `/ (root)`.
4. After a minute or two the site is live at https://monalishapokharel.github.io

```
git remote add origin https://github.com/monalishapokharel/monalishapokharel.github.io.git
git push -u origin main
```

To update it later: edit `index.html`, then `git add -A && git commit -m "Update" && git push`.
