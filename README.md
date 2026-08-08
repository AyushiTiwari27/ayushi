# BioGuardian AI — Starter Repo

This repo contains a small, demoable MVP for BioGuardian AI — a campus symptom triage and resource connector built for HackWithUp.

Files
- index.html — Single-page static triage demo (open in a browser).
- seed.json — Seed campus resources used by the demo.

Quick local run
1. Clone the repo or download the files.
2. Open `index.html` in your browser (double-click or use right-click -> Open with -> Browser).
3. The app loads resources from `seed.json` and runs entirely client-side.

Deploy to GitHub Pages (fast)
1. Create a GitHub repo named `ayushi` under your account (or use the existing one).
2. Push these files to the repository's default branch (main/master).
3. On GitHub, go to Settings → Pages and enable GitHub Pages from the default branch. The site will be available at `https://<your-username>.github.io/ayushi`.

Replace the Suggest form
- Edit `index.html` and replace the URL in the `suggestBtn` handler (`https://forms.gle/YOUR_GOOGLE_FORM_LINK`) with a real Google Form link you create.

Demo script (60s)
- 0–10s: "We are Team BioGuardian AI. Problem: students unsure when to seek care."
- 10–30s: Show the questionnaire and run a mild scenario (Self-care).
- 30–50s: Run a severe scenario (Urgent) and show campus emergency contact.
- 50–60s: Show Suggest Resource flow and finish.

Explain like I'm 3 (very simple steps)
1. We made a tiny helper website. It asks a few yes/no questions like "Is your chest hurting?" or "Do you have fever?".
2. You click answers, then press the big blue button that says "Get Recommendation.".
3. The website tells you one of three things:
   - "Go to the hospital now" (very serious),
   - "See the campus clinic" (ask a doctor soon), or
   - "Rest at home and watch" (you will probably be okay).
4. You can also press "Suggest a resource" to tell the team about more doctors or labs.

Notes & safety
- This app is a demo and NOT a medical diagnosis tool. Add a clear disclaimer in presentations.
- Keep data private — the MVP uses a Google Form for suggestions instead of a database.

If you want, I can:
- Push these files to your GitHub repo for you (I already prepared them) — confirm and I will create the files in `AyushiTiwari27/ayushi`.
- Make a 3-slide pitch and a backup demo GIF.
