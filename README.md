# Hiding Place Full Gospel Church

Static website mockup built with plain HTML, CSS, and JavaScript. It has no framework, package manager, build step, or database. Keep `index.html` at the repository root for GitHub Pages.

## Clean project layout

```text
index.html
README.md
assets/
  css/styles.css
  js/app.js
  images/background.jpg
  images/logo.jpg
```

## Put it on GitHub

Upload this folder to a GitHub repository. To publish it with GitHub Pages, open the repository’s **Settings → Pages**, select **Deploy from a branch**, choose the main branch and the root folder, then save. GitHub Pages is public on the internet; it does not keep the site restricted to the church Wi-Fi.

## Use it on the church Wi-Fi

The HTML site itself works without internet. For another device on the church Wi-Fi to open it, serve this folder from the church PC over the local network. For example, if Python is already installed on that PC, run `py -m http.server 8000 --bind 0.0.0.0` in this folder, then visit `http://<church-PC-local-IP>:8000` from a device on the same Wi-Fi. Python is only a way to serve files; it is not part of the website.

The welcome page shows an embedded Google Maps search and keeps the separate **Open in Google Maps** directions button. Both need internet. The search uses the church name because an exact street address was not provided; confirm the map result before publishing. Google’s official Maps Embed API requires a Google Cloud API key; no key was supplied for this mockup.

## Demo accounts

- Admin: `admin` / `1234` — manage announcements and plans.
- Pastor: `pastor` / `1234` — review requests and schedule, open printable appointment templates, and maintain marriage and baptism registers with printable draft records.

## Mockup storage

Announcements, plans, appointments, marriage records, and baptism records are kept in browser storage on the current device. They do not sync between the church PC and phones. Appointment requests and ceremony registers are visible only in the pastor dashboard. Marriage contracts and baptism certificates are printable church draft templates; review their wording and details before use. The demo sign-ins are for preview only and are not secure authentication. Shared records and secure accounts can be planned for a later local-network version.
