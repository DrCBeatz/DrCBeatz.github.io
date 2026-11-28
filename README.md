# Bryne Carruthers — portfolio

Static portfolio for https://www.drcbeatz.com, hosted from this GitHub Pages repository.

## Preview locally

No build step is needed. From the repository directory, run:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open http://127.0.0.1:8000 in Safari. Save an edit and refresh the page to see it.
Stop the server with Control-C. You can also open `index.html` directly in Safari.

## Main files

- `index.html`: homepage and selected projects.
- `portfolio.html`: complete project listing and category filters.
- `assets/css/portfolio-updates.css`: small overrides for the existing theme.
- `assets/images/`: project screenshots and profile images.
- `Bryne_Carruthers_Backend_Python_Resume.pdf`: current public resume.
- `Bryne_Carruthers_Senior_Backend_Python_Resume.pdf`: same resume under the older filename, retained for existing links.

## Editing and review

Work on a feature branch and review `git diff` before committing. Keep screenshots
inside `assets/images/` and use relative paths so the site also works locally.
If updating the resume, replace both PDF filenames with the same new document.

Check the homepage, portfolio filters, screenshot links and resume link before
publishing. Local edits and local commits do not publish the website. Review the
repository's GitHub Pages deployment settings before pushing or merging changes.
