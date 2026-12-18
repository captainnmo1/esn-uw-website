# ESN UW Warsaw · website and event system

The website and event system of **ESN UW Warsaw**, the Erasmus Student Network section at the University of Warsaw. It is used every week by the team of student volunteers and by international students coming to Warsaw.

🌐 **Live site:** [uw.esn.pl](https://uw.esn.pl)

Built by **Mohib Usman** for ESN UW Warsaw, 2026.

![Home page](docs/screenshots/website-home.png)

---

## What it does

**For international students (the public website)**
- Upcoming and past events, with a calendar view. Tap an event to see the full picture and description.
- Book a free spot or buy a ticket. Tickets arrive by email with a QR code. There's a waiting list when an event is full.
- **Uwusia**, a chat helper that answers questions from the FAQ and from answers written by the team. Students can write in their own language and she answers in it.
- News, partners, office hours, the team, FAQ and a photo gallery with event albums.
- Accessibility options: automatic translation into the visitor's language, bigger text, high contrast and fewer animations.
- Legal documents (terms, privacy notice under GDPR, cookies, event rules, refunds) in English and Polish.

**For the team (a private staff portal, not included in this repository)**
- A door scanner that checks QR tickets, flags tickets used twice, and **keeps working without internet**.
- Bookings, walk-in sales, payments at the office, and emails to everyone booked for an event.
- After-event reports with photos, plus reports for finance, events, board meetings, website visits and projects, all downloadable as PDF and Excel.
- The whole website can be edited without code: texts, links, team, FAQ, news and partners.
- Role-based access (coordinators, HR, PR, finance, board, volunteers), a full activity log, and approval steps for account changes.

<p>
  <img src="docs/screenshots/portal-scan.png" width="230" alt="Door scanner">
  <img src="docs/screenshots/portal-menu.png" width="230" alt="Staff menu">
  <img src="docs/screenshots/portal-reports.png" width="230" alt="Reports">
</p>

*Staff portal screenshots use made-up data.*

---

## How it's built

| Part | Technology |
|---|---|
| Website | Plain HTML, CSS and JavaScript, no framework. Hosted on **Cloudflare Pages** |
| Back end | **Google Apps Script** (one web app) |
| Data | **Google Sheets** (separate files for website content and for bookings) |
| Emails | Gmail through Apps Script, with tickets and QR codes |
| Offline | A service worker and saved ticket lists, so check-in works without internet |

Why this setup: it costs nothing to run, the volunteers already know Google Sheets, and nothing has to be installed or maintained when the board changes every year.

---

## Security and privacy

- **No secrets in the code.** Keys and passwords live only in the back end's private settings.
- **Strict security headers** (Content Security Policy with no inline scripts, HSTS, no framing, a tight permissions policy).
- **Logins:** scrambled PINs, limits on wrong tries per device and per account, automatic pauses and alerts on mass attempts, and email codes for the most powerful accounts. Volunteers only ever get the door scanner.
- **Bot protection** on the booking and contact forms (a small proof-of-work puzzle, with Cloudflare Turnstile available).
- **Personal data stays private:** only public content is sent to the website. Bookings and messages never leave the private sheets, and old personal data is removed automatically.
- **No tracking cookies.** Visitor statistics are simple totals with no personal data.

---

## Speed

Measured on the live site:
- Something on screen in about **0.9 s**, fully loaded in about **1.2 s**.
- Opening an event or switching pages feels instant (under 0.1 s).
- The staff portal shows saved data immediately and refreshes it quietly in the background.

---

## What's in this repository

```
website/
  index.html        the public website (one page, all sections)
  ticket.html       the page that shows a participant's ticket
  documents/        legal documents in English and Polish
  fonts/, img/      fonts and images
  _headers          security headers for Cloudflare Pages
  robots.txt, sitemap.xml
docs/screenshots/   screenshots used in this README
```

The staff portal, the back end and all data are kept private for security reasons. The starter content in `index.html` uses made-up names.

---

## Rights

© 2026 Mohib Usman and ESN UW Warsaw. All rights reserved. The code is shared here so people can see the work. It may only be reused with permission from ESN UW Warsaw or from Mohib Usman.

The ESN name and logo belong to Erasmus Student Network AISBL.
