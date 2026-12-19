# Publishing Triumph with GitHub Pages

These instructions assume this is your first GitHub repository.

## 1. Create an account

Visit <https://github.com> and create an account. Complete GitHub’s email verification before continuing.

## 2. Create the repository

1. Sign in to GitHub.
2. Select the **+** menu near the upper-right corner.
3. Select **New repository**.
4. Enter `triumph-math-game` as the repository name.
5. Enter `A mathematical strategy game based on Sperner’s Lemma` as the description.
6. Choose **Public**.
7. Leave the options for adding a README, `.gitignore`, and license unchecked because this folder already contains the needed files.
8. Select **Create repository**.

## 3. Upload the publication files

1. On the empty repository page, select **uploading an existing file**.
2. Open the `triumph-github` folder on your Mac.
3. Drag every item from inside the folder into GitHub’s upload area. Upload the contents, not the enclosing folder.
4. Confirm that `index.html`, `README.md`, and the image files appear in the upload list.
5. Enter `Publish Triumph 1.0.1` in the commit message box.
6. Select **Commit changes**.

The `.nojekyll` file is hidden in Finder by default. Press **Command–Shift–Period** in Finder to show hidden files before dragging the folder contents. If it is omitted, the game will probably still work, but including it makes GitHub serve this static site directly.

## 4. Enable GitHub Pages

1. Open the repository’s **Settings** tab.
2. Select **Pages** in the left sidebar.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and the `/ (root)` folder.
5. Select **Save**.

GitHub will display the public address when deployment completes. It should resemble:

`https://YOUR-GITHUB-USERNAME.github.io/triumph-math-game/`

Publication may take several minutes. Return to **Settings → Pages** to find the address.

## 5. Test before sharing

Open the GitHub Pages address on:

- Safari on iPhone and iPad
- Safari and Chrome on Mac
- Both portrait and landscape orientations

Test all four boards, both player modes, color selection, restarting, and the Rules & mathematics window.

## 6. Add a custom `.org` domain later

The free GitHub Pages address can be used indefinitely. A custom domain can be connected after the game works at that address.

When the domain has been purchased:

1. Return to **Settings → Pages**.
2. Enter the domain under **Custom domain**.
3. Follow GitHub’s displayed DNS instructions at the domain registrar.
4. After GitHub confirms the domain, enable **Enforce HTTPS**.

DNS changes can take time to propagate. Keep the GitHub Pages address available while the custom domain is being configured.

