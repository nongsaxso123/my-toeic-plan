# Schedule Plan

https://nongsaxso123.github.io/my-toeic-plan/

My personal planner for the last stretch of university: TOEIC study, the internship application, and the term deadlines, from December 2026 to my co-op in May 2027.

It started as a TOEIC day-by-day checklist. The first plan was too strict: when I missed a day, the unfinished work piled up and I stopped opening it. This version is built around that problem.

## What it does

* **Today first.** The page opens on today's tasks only, not the whole calendar.
* **A minimum and a bonus.** Every study day has a 30 minute minimum that counts as done, and an optional bonus. Missed days do not carry over, so there is never a backlog.
* **Weekly mini test score.** Each week's practice test score is logged, so I see my real level early instead of finding out near the exam.
* **Progress at a glance.** Days done, current week, and countdowns to registration, the new term and the internship.
* **Notes per day.** A short note box for what got in the way, so the plan can be adjusted.
* **Works on every device.** Sign in with Google and ticks, notes and scores sync between phone and laptop. Without signing in, it still works and saves in the browser.

## Stack

* HTML, CSS and plain JavaScript in one file. No framework and no build step for the page itself.
* Firebase Authentication (Google sign-in).
* Cloud Firestore for the data, with offline persistence so ticks made without internet are sent later.
* Firestore security rules (`firestore.rules`): each user can read and write only `users/{their uid}`.
* GitHub Pages for hosting.
* Light and dark mode from the system setting, layout that works on a phone.

## Data

```
users/{uid}/ticks/{taskId}    { done, at }
users/{uid}/notes/{date}      { text, at }
users/{uid}/study/{date}      { min, bonus, test, note }
users/{uid}/scores/{date}     { score, label }
```

The Firebase web API key in `index.html` is public by design, as with every Firebase web app. Access is controlled by the security rules above, and the key is restricted to this site in Google Cloud.

## How it was built

I wrote the rules of the plan (minimum per day, no carry over, weekly score) and tested it on my own study days. The code was written with Claude Code, and I reviewed and changed it as the plan changed.
