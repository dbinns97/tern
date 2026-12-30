# Tern To Do (website)

**Open the app:** https://dbinns97.github.io/tern/

Tern To Do is a Microsoft To Do-style task app. This repo holds only the published website, which GitHub Pages serves. Sign in with your Tern account to see the same lists and tasks as the Android and Linux apps. Changes show up within seconds, and they sync with Microsoft To Do too.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole website in one file, built from the source |
| `icon.svg` | App icon |
| `_redirects` | Only used if the site is hosted on Netlify |

## Updating the site

1. Build the website from the source repo (`web/` folder: `npm install`, then `npx vite build`).
2. Upload the new `dist/index.html` here, replacing `index.html`.
3. Wait for the "pages build and deployment" run under the **Actions** tab to finish, usually a minute or two. Upload only once: a new upload cancels the run that's waiting.
4. Press Ctrl+Shift+R on the site. The sync dot's tooltip shows the version, for example "Tern web 1.9".

The source for the website, the Android app, the desktop app and the Microsoft To Do sync is in the private `tern-todo` repo.
