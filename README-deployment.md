# GitHub Pages Deployment

These commands publish the marketing, Privacy Policy, and Support pages to a new public GitHub repository under the `springdatauk` organization.

Replace nothing unless you intentionally choose a different repository name.

```sh
cd /Users/cwilson/Projects/springData/cozyDeckFishing/web
git init
git add index.html privacy.html support.html README-deployment.md
git commit -m "Add Reel and Lure support pages"
gh repo create springdatauk/reel-and-lure --public --source=. --remote=origin --push
```

If the repository already exists, use:

```sh
cd /Users/cwilson/Projects/springData/cozyDeckFishing/web
git init
git remote add origin git@github.com:springdatauk/reel-and-lure.git
git add index.html privacy.html support.html README-deployment.md
git commit -m "Add Reel and Lure support pages"
git branch -M main
git push -u origin main
```

GitHub UI steps:

1. Open the `springdatauk/reel-and-lure` repository on GitHub.
2. Go to Settings.
3. Go to Pages.
4. Under Build and deployment, set Source to "Deploy from a branch".
5. Set Branch to `main` and folder to `/ (root)`.
6. Click Save.
7. Wait for Pages to publish.
8. Use these URLs in App Store Connect:

```text
https://springdatauk.github.io/reel-and-lure/
https://springdatauk.github.io/reel-and-lure/privacy.html
https://springdatauk.github.io/reel-and-lure/support.html
```
