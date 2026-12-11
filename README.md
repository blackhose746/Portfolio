# Musa Shuja's portfolio

This is my Q4 ICT portfolio for the Institute of Space Technology. It uses HTML and CSS and can be opened directly from `index.html`.

## GitHub Pages

1. Put the contents of this folder at the root of your portfolio repository, including the `assets` folder.
2. If you are updating a version that used `script.js`, remove that file from the repository.
3. In **Settings → Pages**, select **Deploy from a branch**, then `main` and `/ (root)`.
4. Open the published URL to check the page and certificate. Include the repository link, the live URL, and a screenshot of the live page in the assignment PDF.

## How it works

- The theme icon controls a checkbox. The CSS selector `:root:has(#light-mode:checked)` changes the color variables when the checkbox is checked. Dark mode is the default, and the site does not save a theme preference.
- The navigation uses section links. On narrow screens, the links fit into a compact grid.
- The Arduino workshop shows the certificate alongside its details. On small screens, the certificate appears below the details. **View certificate** opens the full-size original in a new tab.
