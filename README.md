# Schedule Plan

Live site: https://nongsaxso123.github.io/my-toeic-plan/

## Purpose

Schedule Plan is a personal planning web application covering my final university term, TOEIC preparation and internship application, from December 2026 to the start of my co-op placement in May 2027.

It replaces an earlier day-by-day TOEIC checklist. That checklist assumed every planned day would be completed, so each missed day added to a growing backlog of unfinished work. This version is designed to tolerate missed days while still showing measurable progress.

## Approach

* **Daily focus.** The page opens on the current day's tasks rather than the full calendar.
* **Minimum and optional work.** Each study day defines a small required task and an optional extension. Unfinished work does not carry over to later days.
* **Regular measurement.** Practice test scores are recorded each week, so the current level is known early rather than close to the exam.
* **Visible progress.** Completed days, the current week, and countdowns to key dates are shown at the top of the page.
* **Daily notes.** A short note can be recorded for each day to explain what affected the plan, so it can be adjusted.
* **Synchronisation across devices.** After signing in with Google, progress is stored in the cloud and shared between devices. Without signing in, the page still works and stores progress in the browser.

## Technology

| Area | Technology |
|---|---|
| Front end | HTML, CSS and JavaScript in a single file, without a framework or build step |
| Authentication | Firebase Authentication with Google sign-in |
| Database | Cloud Firestore, with offline persistence |
| Access control | Firestore security rules (`firestore.rules`) |
| Hosting | GitHub Pages |

The interface supports light and dark themes and is responsive on mobile devices.

## Data model

```
users/{uid}/ticks/{taskId}    { done, at }
users/{uid}/notes/{date}      { text, at }
users/{uid}/study/{date}      { min, bonus, test, note }
users/{uid}/scores/{date}     { score, label }
```

## Security

The Firebase web API key in `index.html` is public by design, as in every Firebase web application. Access to data is enforced by the Firestore security rules, which allow each signed-in user to read and write only their own documents under `users/{uid}`. The key is also restricted in Google Cloud to requests from this site.

## Development

I defined the planning rules and tested the application during my own study. The code was written with Claude Code, and I reviewed and revised it as the plan evolved.
