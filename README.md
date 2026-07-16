# Rocket Portal

A static, no-authentication university student portal inspired by Microsoft 365 and Clever-style launchpads.  

## GitHub Pages deployment

This repository is ready for GitHub Pages and includes `.github/workflows/pages.yml`.

1. Create a GitHub repository.
2. Upload every file and folder in this project to the repository root.
3. Use `main` as the default branch.
4. Open **Settings > Pages**.
5. Under **Build and deployment**, choose **GitHub Actions** as the source.
6. Push a commit to `main`, then monitor the **Actions** tab.

The site will be available at:

- Project site: `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`
- Account site: `https://YOUR-USERNAME.github.io/` when the repository is named `YOUR-USERNAME.github.io`

## Why it works on project URLs

All local assets use relative paths (`styles.css`, `data.js`, and `app.js`). There are no hard-coded root paths such as `/styles.css`, so the portal works beneath a repository path.

## Files

- `index.html` — entry page
- `404.html` — fallback page
- `styles.css` — Fluent-inspired responsive design system
- `data.js` — mock portal data
- `app.js` — rendering, navigation, search, themes, and local persistence
- `.nojekyll` — disables Jekyll processing
- `.github/workflows/pages.yml` — automatic Pages deployment

## Privacy and limitations

- No authentication or sign-in is included.
- Do not add passwords, private student records, API secrets, or protected education data.
- Preferences and demo changes use `localStorage`; they stay in that browser and do not sync across devices.
- GitHub Pages is static hosting. Server-side features require a separate approved API or service.

## Local testing

Opening `index.html` directly works for most features. For a browser-like local server:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.
