# jiehanL.github.io

Personal academic website: https://jiehanL.github.io

## File structure

```
personal_website/
├── index.html            # About / home page
├── publications.html     # Research: peer-reviewed, working papers, WIP
├── teaching.html         # Teaching record
├── README.md             # This file
└── assets/
    ├── css/style.css
    ├── img/profile.jpg   # ← drop your profile photo here
    └── pdf/
        ├── cv.tex        # LaTeX source of the CV
        └── cv.pdf        # compiled CV (the "cv" nav link opens this)
```

The design is loosely inspired by [al-folio](https://github.com/alshedivat/al-folio):
clean serif/sans typography. It uses **plain HTML + CSS** (no Jekyll), so it deploys to
GitHub Pages with zero build configuration.

Dark mode is supported automatically via `prefers-color-scheme`.

## How to update the website

The site is in the GitHub repository `jiehanL/jiehanL.github.io`. GitHub Pages publishes
the `main` branch automatically. Each push to `main` updates the live site.

1. Open Terminal and go to the folder.

   ```bash
   cd ~/Desktop/Stanford/personal_website
   ```

2. Get the latest version from GitHub.

   ```bash
   git pull
   ```

3. Edit the files.

   | To change                     | Edit                                    |
   | ----------------------------- | --------------------------------------- |
   | Bio, links, news              | `index.html`                            |
   | Publications, working papers  | `publications.html`                     |
   | Teaching                      | `teaching.html`                         |
   | CV                            | `assets/pdf/cv.tex`, then compile       |
   | Colors, fonts, layout         | `assets/css/style.css`                  |

4. If you changed `cv.tex`, compile it again. Run `pdflatex` two times, then delete the
   temporary files.

   ```bash
   cd assets/pdf
   pdflatex cv.tex && pdflatex cv.tex
   rm -f cv.aux cv.log cv.out
   cd ../..
   ```

5. Open `index.html` in a browser and examine the changes.

6. Examine what changed.

   ```bash
   git status
   git diff
   ```

7. Stage the changes. `git add -u` stages all changed files that Git already tracks.
   For a new file, give its name.

   ```bash
   git add -u
   git add path/to/new_file      # only for new files
   ```

8. Commit with a short message.

   ```bash
   git commit -m "Update publications and CV"
   ```

9. Push to GitHub.

   ```bash
   git push origin main
   ```

10. Wait 1 to 2 minutes. Then open https://jiehanL.github.io and do a hard refresh
    (Cmd+Shift+R).

### If the site does not update

- Open the **Actions** tab of the repository on GitHub. Make sure that the
  "pages build and deployment" run is complete and has no errors.
- If `git push` is rejected, run `git pull --rebase` and push again.
- The browser can keep an old `cv.pdf`. Do a hard refresh or open the site in a private window.
