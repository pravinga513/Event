<!-- portfolio
title: College Event Registration | S M Techno Vanza 2K25
category: Web utility
badge: ??? Google Sheets Powered Registration
summary: A lightweight event registration page for S M Techno Vanza 2K25 with a code-gated participation form backed by Google Apps Script and Google Sheets, plus an admin table to view registrations.
tags: HTML, CSS, JavaScript, Google Apps Script, Google Sheets
link: https://pravinga513.github.io/Event/
linktext: Visit live site
-->
# College Event Registration — S M Techno Vanza 2K25

A lightweight, mobile-friendly event registration site built for the **Techno Vanza 2K25 (Project and Model)** event. Participants register through a code-gated form that posts to Google Sheets, and organisers can view the collected registrations from a separate admin page.

[Event Page](https://pravinga513.github.io/Event/) · [Admin Page](https://pravinga513.github.io/Event/admin.html)

## Application Preview

### Event Registration Page

![College Event Registration page for Techno Vanza 2K25 with the event poster and Participate button](assets/screenshots/registration.png)

### Admin Login

![Admin login screen](assets/screenshots/admin-login.png)

## Overview

The repository contains two small static pages that talk to a single Google Apps Script web app:

- `index.html` — shows the event poster, title, date and time, then guides participants through an event-code check into a participation form.
- `admin.html` — password-gated admin view that fetches the registration rows from the Apps Script endpoint and renders a table with a total participant count and dynamic column headers.

There is no custom server or database in the repository; Google Apps Script and its bound Google Sheet handle storage.

## Features

- **Event landing card** — poster image, event title ("Techno vanza 2k25 (Project and Model)"), date and time, with a prominent **Participate** button.
- **Event-code verification** — a modal asks for an event code before revealing the registration form (the check runs client-side in the page script).
- **Participation form** — collects name, class, contact number and email address, then submits the form data with `POST` to the Google Apps Script web app.
- **Success feedback** — an inline confirmation message pop-up appears after submission ("You will receive your certificate shortly!").
- **Admin dashboard** — login form, dynamic table generated from the returned headers and rows, serial numbers and a total participants counter.
- **Google Sheets backend** — Google Apps Script receives form posts and returns rows as JSON (`?action=getData`) for the admin table.
- **Responsive styling** — inline CSS with mobile media query for the admin table and form controls.

## Tech Stack

| Area | Technology |
|---|---|
| Markup & styling | HTML5, inline CSS3 |
| Logic | Vanilla JavaScript (`fetch`, `FormData`) |
| Backend | Google Apps Script web app |
| Data storage | Google Sheets |
| Hosting | GitHub Pages |

## How It Works

```text
Participant (index.html)
        │  event code check (client-side)
        │  POST FormData
        ▼
Google Apps Script web app ──► Google Sheet (registrations)
        ▲
        │  GET ?action=getData (JSON)
Admin (admin.html) ──► builds table & participant count
```

1. A participant opens the event page and clicks **Participate**.
2. After entering the correct event code, the participation form appears.
3. Submitting the form sends `name`, `studentClass`, `contact` and `email` to the Apps Script URL and resets the form.
4. The admin logs in on `admin.html`, which fetches existing rows from the script URL and fills the table.

## Project Structure

```text
Event/
├── index.html                    # Event landing page, verification modal and form
├── admin.html                    # Admin login and registrations table
├── S M TECHNO VANZA 2K25.png     # Event poster
├── assets/
│   └── screenshots/
│       ├── registration.png
│       └── admin-login.png
└── README.md
```

## Run Locally

No build step is required:

```bash
git clone https://github.com/pravinga513/Event.git
cd Event
```

Open `index.html` or `admin.html` in a browser. The pages call the deployed Google Apps Script endpoint, so registrations and admin data require internet access and that script to be available.

### Reusing for another event

1. Create a Google Sheet and a bound Apps Script web app that handles form posts and returns rows for `action=getData`.
2. Replace the Apps Script URL in both `index.html` and `admin.html` with your deployment URL.
3. Update the event poster, title, date, time and form fields, and change the hardcoded event code and admin password in the pages.

> **Security note:** The event code and admin password are checked in client-side JavaScript and are not secure authentication. This is suitable for a simple college event demo; for public or sensitive data, move verification and admin login to the server side. Do not publish real participant data or credentials.

## Author

**Pravin Gaikwad**

- Portfolio: [portfolio.pg513.in](https://portfolio.pg513.in/)
- GitHub: [@pravinga513](https://github.com/pravinga513)
- LinkedIn: [pravinga513](https://www.linkedin.com/in/pravinga513/)

---

*College Event Registration — a Google Sheets-backed registration form and admin table for S M Techno Vanza 2K25.*
