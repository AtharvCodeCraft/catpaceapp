# CAT Pace — Personal CAT Preparation Tracker

A lightweight, local-first CAT preparation planner. It is a responsive website/PWA that can be installed on an Android phone from Chrome when hosted over HTTPS (or localhost).

## Run locally
1. Extract the ZIP.
2. Open a terminal in this folder.
3. Run: `python -m http.server 8000`
4. On your computer open `http://localhost:8000`.
5. To use it on your phone on the same Wi-Fi, find your computer's local IP and open `http://YOUR-IP:8000` in Chrome. Some PWA install/offline features require HTTPS; use a secure host such as GitHub Pages or Netlify for installation.

## How to use
- Create a sprint (default recommendation: 3 weeks).
- In each week, assign at least one VARC, one DILR and one QA topic. Add more if desired.
- Tick checkboxes when completed. Home dashboard and analytics update automatically.
- Log study minutes, questions attempted, correct answers and notes.
- Use Topic Questions for included sample questions and explanations.
- Save mock scores and use the revision tabs.
- Export a JSON backup regularly. Data is stored in this browser on this device.

## Important limitations
- This starter version does not scrape the internet or embed third-party copyrighted question banks. It includes a small sample bank and links to public practice resources.
- To generate fresh AI questions at scale, add a small backend (for example Node/Express) that calls an AI provider. Keep the API key on the server, never in frontend JavaScript. Ask for original CAT-style questions, answer keys and step-by-step explanations.
- The syllabus is a detailed preparation checklist, not an official exhaustive IIM syllabus. CAT emphasis and question patterns can change.

## Suggested next upgrades
1. Secure backend proxy for AI question generation.
2. Real mock engine with section timers, CAT navigation palette, negative marking and score analysis.
3. Weekly revision packs automatically generated from that week's three subjects.
4. Calendar reminders and charts.
