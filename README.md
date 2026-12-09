# Hiding Place Full Gospel Church

Static website mockup built with plain HTML, CSS, and JavaScript. It has no framework, package manager, build step, or server-side database. Keep `index.html` at the repository root for GitHub Pages.

## Project layout

```text
index.html
README.md
assets/
  css/styles.css
  js/app.js
  images/background.jpg
  images/logo.jpg
```

## GitHub and church Wi-Fi

GitHub Pages makes the site public on the internet. For Wi-Fi-only access, serve this folder from the church PC over the local network. The website files work offline, but Google Maps and email apps need internet.

## Demo accounts

- Admin: `admin` / `1234` — manage announcements, plans, members, and Sunday messages.
- Pastor: `pastor` / `1234` — manage appointments, schedule, marriage and dedication registers, members, and Sunday messages.

## Members and email reminders

Member records and Sunday attendance are managed in the **Members** tab for signed-in admin and pastor accounts. Add the members, choose a Sunday, start the attendance list, then check only the members who attended. Unchecked members are recorded absent for that Sunday. The site calculates absent dates and streaks from saved Sunday attendance; Sundays without a started attendance list do not count. Choose the alert threshold from 2 to 10. Event announcements with a gathering date appear in the calendar, and two-day reminders appear in the member panel.

Email buttons open prefilled drafts in the device’s email app; the static site cannot send or schedule email by itself. Automatic delivery needs a server and email service.

## Sunday messages

Upload `.pptx` files up to 2 MB. The site extracts slide text for a simple in-page preview and keeps the original presentation downloadable. It does not reproduce PowerPoint formatting, animations, audio, or video.

## Local storage limits

Announcements, plans, appointments, ceremony records, members, and presentations stay in browser storage on the current device. They do not sync between the church PC and phones. Demo sign-ins are for preview only and are not secure authentication. Marriage contracts and dedication certificates are printable draft templates; review their wording and details before use.
