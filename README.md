# DarkSwitch GitHub Pages

This folder is the published GitHub Pages site.

- `index.html` — the privacy policy (served at the site root).
- `home/` — the product page, with screenshots in `home/assets/`.
- `.nojekyll` — tells GitHub Pages not to run Jekyll on these files.

Published URLs:

- Privacy policy: `https://jared0565.github.io/darkswitch-privacy/`
- Product page: `https://jared0565.github.io/darkswitch-privacy/home/`

## Contact

The page points to this repository's issue tracker as its contact method. If you prefer an
email address, edit `index.html` and replace the issue-tracker link with your email.

The Chrome Web Store asks for a privacy policy that is live and consistent with your data
disclosures.

## Publish with the GitHub website (no git needed)

1. Create a new **public** repository on GitHub, for example `darkswitch-privacy`.
2. Click **Add file → Upload files**, drag in `index.html` and `.nojekyll`, and commit.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
5. Choose branch **main** and folder **/ (root)**, then **Save**.
6. Wait a minute or two. GitHub shows the URL, shaped like:
   `https://<your-username>.github.io/darkswitch-privacy/`
7. Open that URL to confirm the policy loads, then paste it into the Chrome Web Store
   **Privacy** tab's **Privacy policy URL** field.

## Publish with git

```bash
cd store/github-pages
git init
git add .
git commit -m "Add DarkSwitch privacy policy"
git branch -M main
git remote add origin https://github.com/<your-username>/darkswitch-privacy.git
git push -u origin main
```

Then enable Pages as in steps 3–7 above.

## Notes

- A root URL (`https://<your-username>.github.io/`) needs the repository to be named
  `<your-username>.github.io`; otherwise the policy lives at
  `https://<your-username>.github.io/<repo-name>/`.
- `.nojekyll` is an empty marker file. Keep it; it avoids Jekyll trying to process the page.
- The page follows the visitor's light/dark preference automatically.
- If you later change what the extension stores or sends, update `index.html` and bump the
  "Last updated" date so it stays consistent with the Web Store disclosures.
