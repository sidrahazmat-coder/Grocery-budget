UAE Grocery Budget — installable web app (PWA)

Files
  index.html            the app
  manifest.webmanifest  app name, icon and colours (lets phones install it)
  sw.js                 makes it work offline
  icons/                app icons

Put it online free with GitHub Pages
  1. Sign in at github.com and create a new public repository, e.g. "grocery-budget".
  2. Click "uploading an existing file" and drag in everything from this folder
     (index.html, manifest.webmanifest, sw.js and the icons folder). Commit.
  3. Repository Settings > Pages > Source: "Deploy from a branch", Branch: main, folder / (root). Save.
  4. After a minute your app is live at https://YOUR-USERNAME.github.io/grocery-budget/

Install on your phone
  iPhone: open the link in Safari > Share > Add to Home Screen.
  Android: open the link in Chrome > tap Install (or menu > Install app).

Updating later
  Upload the changed files to the same repository. When you change files,
  also bump CACHE = 'grocery-budget-v1' to v2, v3... in sw.js so phones pick up the update.

Notes
  Your list, budgets and price edits are saved on each device only (not synced).
  Prices are estimates unless they come from the Ministry of Economy platform; edit them in the price table.
