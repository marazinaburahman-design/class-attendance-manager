# ClassTrack — Classroom Attendance Manager

A responsive attendance tool built for a professor managing a class of 40 students.

## Features
- Overview dashboard with present, absent, unmarked and attendance-rate summaries
- Daily attendance register with date selection, search, status filters and mark-all-present
- Student directory with add/edit and parent/guardian contact details
- Attendance history and parent follow-up list
- Export daily registers or full history to CSV
- Responsive desktop and mobile layout
- Browser-local persistence using localStorage

## Run locally
Open `index.html` in a browser, or run a static server:

```bash
npx serve .
```

## Data and privacy
This version stores records in the current browser's localStorage. It does not sync between devices or users and does not send automatic SMS/WhatsApp notifications. Use fictional/demo data until you configure an authenticated backend and appropriate privacy controls for real student records. The initial 40 students are sample records and should be replaced with the professor's actual class list.

## Deploy
The project is static and can be deployed directly to Vercel. No build command or environment variables are required.
