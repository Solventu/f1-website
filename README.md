# F1 Hub

A multi-page Formula 1 website built with plain HTML, JavaScript and [Tailwind CSS](https://tailwindcss.com) (loaded from a CDN). Visitors create an account, then browse season standings, race results and a gallery of Formula 1 world champions.

There is no build step and no server: everything runs in the browser. Login is handled by **Firebase Authentication**, and race data comes from the free **Jolpica F1 API**.

## Features

- **Accounts:** register and sign in with email and password.
- **Championship standings:** driver standings for any season from 1950 to the current year.
- **Race results:** pick a season and a race to see the finishing order, each driver's team and gap, and a button that loads the driver's qualifying times (Q1, Q2, Q3). The results refresh every 30 seconds while a race is selected.
- **Champions:** a table of 29 Formula 1 world champions with photo, number of titles and years won. Clicking a row opens a profile page with a short biography.
- **About page** and a responsive layout that works on phones.

## Pages

All site files are in the [`f1/`](f1/) folder.

| Page | Purpose | Script |
|---|---|---|
| `index.html` | Create account (the first page visitors see) | `register.js`, `login.js` |
| `login.html` | Sign in | `login.js` |
| `homepage.html` | Championship standings by season | `homepage.js` |
| `races.html` | Race results and qualifying by season | `races.js` |
| `drivers.html` | Table of world champions | `drivers.js` |
| `driver.html` | Profile of one champion (`driver.html?id=Lewis-Hamilton`) | `drivers.js` |
| `about.html` | About the project | none |

Other files: `images/drivers/` (champion photos) and `homepage.css` (a small stylesheet that no page links to at the moment).

## Data sources

| Data | Source |
|---|---|
| Standings, race results, qualifying | [Jolpica F1 API](https://api.jolpi.ca/ergast/f1/) (a community-run, Ergast-compatible API). No API key needed |
| Champions, titles, biographies | Written by hand in `f1/drivers.js` |
| Login | Firebase Authentication |

## Run it locally

You only need a web server that serves static files. Opening the HTML files directly from disk can break the Firebase login, because the scripts are loaded as modules.

```bash
git clone https://github.com/Solventu/f1-website.git
cd f1-website/f1
python3 -m http.server 8000
```

Then open <http://localhost:8000/>. You need an internet connection, because Tailwind, Firebase and the race data are loaded from the web.

## Deploy

The workflow in [`.github/workflows/static.yml`](.github/workflows/static.yml) deploys the repository to **GitHub Pages** on every push to `main`. To use it, enable Pages in the repository settings and select **GitHub Actions** as the source. The whole repository root is published, so the site lives under the `/f1/` path.

## Firebase setup

The Firebase web configuration is stored in `f1/index.html`, `f1/login.js` and `f1/register.js`. These values identify the Firebase project and are meant to be public, but they do not protect anything by themselves. Protection comes from your Firebase project settings (enabled sign-in methods, authorized domains, and any security rules).

To use your own Firebase project:

1. Create a project in the [Firebase console](https://console.firebase.google.com) and add a web app.
2. Enable **Authentication > Sign-in method > Email/Password**.
3. Add the domain where the site is hosted (for example `localhost` and your GitHub Pages domain) to the authorized domains.
4. Replace the `firebaseConfig` object in `index.html`, `login.js` and `register.js` with your own.

## Known issues

These are things I noticed while documenting the project, not yet fixed:

- `homepage.html`, `drivers.html` and `driver.html` contain an inline Firebase block with placeholder values (`YOUR_API_KEY` and similar) that redirects visitors to `login.html` when no user is signed in. Replace the placeholders with the real configuration (or remove the block) so the sign-in check works.
- Logout buttons in `homepage.js`, `drivers.js` and `driver.js` send the visitor to `register.html`, which does not exist. The registration page is `index.html`.
- The Google and Facebook buttons on the registration page are not connected to any code yet.
- `driver.js` is not loaded by any page. The profile page `driver.html` uses the champions list in `drivers.js` instead.
- `races.html` and `about.html` do not check whether the visitor is signed in.
- Race data depends on the Jolpica API being available.

## Credits

- Race data: [Jolpica F1](https://github.com/jolpica/jolpica-f1), based on the Ergast data format.
- Styling: Tailwind CSS. Authentication: Firebase.
- Photos of drivers are used for educational purposes only. If you own one of them and want it removed, please open an issue.
- Created by Erik.
