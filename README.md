# Multiplication Speedway (5–9) — GitHub Pages

Racing-themed practice of all 25 ordered multiplication facts involving factors 5–9, including automatic advance after correct responses.

This is a complete standalone copy of the existing classroom game. All original game files, graphics, text, answer validation, and interactive logic are preserved byte-for-byte. Only the README and .nojekyll have been added for deployment.

## Try it locally

1. Extract the ZIP. Keep all extracted files and folders together.
2. Open `index.html` in a current Chrome browser, not from inside the ZIP.
3. Play the game. No ChatGPT account, external backend, package installation, API key, build process, or internet connection is required for the extracted game.

## Publish on GitHub Pages

1. Sign in to [GitHub](https://github.com/). Only the teacher needs an account to publish the game.
2. At [github.com/new](https://github.com/new), create a **Public** repository. Suggested name: `multiplication-speedway`. Initialize it with a README to create the default branch.
3. Open the repository's Code tab. Choose **Add file → Upload files**. Open the extracted project folder and drag all of its contents into the upload area, including `index.html`, the other game files, any asset folders, and the README. Do not upload the ZIP itself or put the entire extracted folder inside another folder in the repository. If your file manager hides `.nojekyll`, add it via **Add file → Create new file**, naming it exactly `.nojekyll`.
4. Select **Commit changes** to commit the files to `main`.
5. Open the repository's **Settings → Pages**.
6. Under **Build and deployment**, select **Deploy from a branch** as the source.
7. Select **main** as the branch and **/(root)** as the folder; save.
8. Wait until GitHub finishes publishing, and click the displayed **Visit site** link. The usual address will look like:

   `https://YOUR-USERNAME.github.io/multiplication-speedway/`

   Replace YOUR-USERNAME with your own GitHub username, or use the exact link displayed by GitHub.
9. Open that link in an incognito window, preferably also on a student Chromebook, and test the game before sharing it.

Official help: [Configuring a publishing source for GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Add to Canvas

In the appropriate Canvas module or assignment, add the published GitHub Pages URL, preferably opening in a new tab, and publish the module or assignment. Students do not need GitHub or ChatGPT accounts to access a public site.

If a school web filter blocks the `github.io` address, ask school IT whether the domain is allowed. The extracted offline project is another option if permitted by school policy.

## Included game files

- `game.js`
- `index.html`
- `style.css`

- `README.md` — these instructions
- `.nojekyll` — publish as a static site

## Compatibility and privacy

The original browser-local HTML, CSS, and JavaScript use relative asset paths and no external dependencies. The games are intended for modern Chrome, including Chromebooks. Their student interactions are processed in the browser and not collected by a server. A public repository exposes the game source (and answer data), so use this for practice and review rather than secure testing. Verify the deployment on a student Chromebook before assigning it.
