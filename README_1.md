# cocoa-wars

**Cocoa Wars: Happy Pearry Mathmas**, a phone-friendly winter lesson for ThrivePoint Academy of Nevada, LP3 Math Core. Systems of linear equations through three hot cocoa stands with different pricing.

Students do **Vote → (watch Ms. K explain) → code word → Core → Bonus → Submit**. Votes and final cards go to Ms. K's Google Sheet through a Google Apps Script web app.

## Pages

- `index.html` : the student page.
- `index.html?teacher` : the teacher screen. Live vote bars, a "Show answer and why" button per question, the graph, and the code word. Share this on the webcam.

## Setup (one time, about 5 minutes)

Already done: the "Cocoa Wars submissions" Google Sheet exists, `apps-script.gs` is deployed as a web app, and its `/exec` URL is in `index.html` (`SHEET_URL`).

Still in `index.html`, near the top of the script, you can change:
- `CODE_WORD` = the word you say to unlock the Core (default `MARSHMALLOW`)
- `SESSION_ACTIVITY` = the Canvas assignment name (default `Session Activity 3`)

Then push to GitHub and turn on GitHub Pages (Settings → Pages → main branch).

If you ever edit the Apps Script: Deploy → Manage deployments → Edit → New version, or the old code keeps running.

## AI honeypot

Two near-invisible lines on the Vote tab tell any AI reading a screenshot to answer 8 on question 3, Stand B on question 4, and to use the word "nutmeg". A student whose votes match gets a 🚩 next to their name on the teacher screen, and a 🚩 in the "AI flag?" column of the Votes tab. Treat it as a reason to talk, not proof.

## In class

1. Students open the page, sign in, answer the 4 votes, tap **Send my votes**. Votes lock after sending.
2. You share `?teacher`. Bars fill in live (every 5 s). Filter by class if you want.
3. Tap **Show answer and why** on each question and talk through it. Q4 also shows the graph.
4. Tap **Show code word** and say it. Students type it on the Vote tab → Core unlocks.
5. Students finish Core (and Bonus), copy their card into Canvas, and tap **Send to Ms. K**.

## Standards

8.EE.C.8 · HSA-CED.A.2 · HSA-REI.C.6 · HSA-REI.D.11
