# Skillgrid — website and update info

Public site of **Skillgrid — RPG Planner** (GitHub Pages). It holds no program source code.

- `version.json` — read by Skillgrid once a day to show "a new version is available".
  Fields: `latest` (x.y.z), `released`, `notes.en` / `notes.ru` (short plain text), `links.download` / `links.notes` /
  `links.telegram` (https only). Update it with every release, AFTER the download files are online.
- `index.html` — placeholder page until the real website is made.
- `privacy.html` — privacy policy (generated from `PRIVACY.txt` in the app repo; keep them the same). Linked from the app and the store listings.
- Downloads are attached to GitHub Releases of this repository.
