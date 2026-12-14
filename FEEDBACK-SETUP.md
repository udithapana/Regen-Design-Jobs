# Design Jobs: internal feedback (Sales and Engineering rate the design work)

## How it works
- **New team: Engineering.** Engineering members sign in with the Engineering key. They can:
  - raise design requests, the same way Sales do;
  - edit only the requests they raised themselves;
  - rate the drawings.
- **Job saved as Completed.** The person who requested the job gets the "Design ready" notification, which now ends with "please rate the design work". In the app they see a **⭐ Rate now** card.
- **Hand over to Engineering.**
  - Who can do it: the Design Head, the assigned designer, or the requester, using the button inside a completed job.
  - The Engineering team gets a notification and a **🔧 Rate the drawings** card.
  - Engineering can also rate any completed job without waiting for a handover. One Engineering rating is kept per job.
- **Ratings.** Each rating scores 5 points from 1 to 5: quality of drawings, accuracy, on-time delivery, communication and overall satisfaction. A comment is optional. A rater can change their own rating later.
- **Reminder.** If a rating is still missing after 2 working days, one reminder notification goes out, between 8 am and 7 pm.
- **Where results show:**
  - the new **★ Feedback** tab
  - the stars on completed job cards
  - each job's "Feedback on the design work" section
  - each designer's tab in the Design Head's panel
  - the PDF report (new section) and the CSV report (new columns)
- **Who sees what:**
  - The Design Head and Management see all ratings.
  - Designers see the ratings of their own jobs.
  - Sales and Engineering see the ratings they gave or still need to give.

## Deploy
1. **Apps Script**
   1. Replace all of `Code.gs` and Save.
   2. Run **`showSettings`** and copy the **ENGINEERING key** from the log. It also appears in the app under 👥 Team → Team keys.
   3. Go to **Deploy → Manage deployments → ✏ → Version: New version → Deploy**.
   4. Check by opening the /exec link. It should show `"version":"2026-12-14 internal feedback"`.
   - No new Google permission is needed. A "Feedback" tab is added to the Google Sheet by itself when the first job is completed.
2. **GitHub (Regen-Design-Jobs):** upload `index.html` and `sw.js`. If you uploaded `feedback.html` from the earlier client-feedback zip, delete it.
3. **In the app:** go to 👥 Team, add the Engineering members (Team: Engineering), and send them the Engineering key privately.

This update also includes the new deadline rules (v2).

© Regen Renewables (Pvt) Ltd. Confidential, for internal use only.
