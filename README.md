# Artwork Proof Checker

Checks PDF artwork against approved copy and print specs, shows the effective DPI of every placed image, and saves a Word report with a Done box for each item.

## Put it on GitHub Pages
1. Create a new repository on github.com (on a free account it must be public for Pages).
2. Choose **Add file > Upload files**, add `index.html` and `README.md`, then **Commit changes**.
3. Open **Settings > Pages**. Under **Build and deployment**, pick **Deploy from a branch**, branch **main**, folder **/ (root)**, and **Save**.
4. After a minute or two the site is at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

## Privacy
- PDFs and approved copy are processed in your browser and are not uploaded.
- Spelling and grammar are checked only if you tick the LanguageTool box. The artwork text is then sent to https://languagetool.org. The free service has usage limits and offers no availability guarantee. See https://languagetool.org/legal/privacy
- Libraries and fonts load from public CDNs, so an internet connection is needed.
- Do not commit client artwork to a public repository.

## Limits of the GitHub version
- LanguageTool checks English only (no Afrikaans). At most about 64,000 characters are checked per run.
- Outlined or flattened text cannot be read, so spelling and copy on it must be checked by eye.
- Total ink is measured on vector and text colours, not inside images.
