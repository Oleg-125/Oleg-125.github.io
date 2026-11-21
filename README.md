# OIVapps Developer Website & Privacy Policies

This repository hosts the official developer website and privacy policies for **OIVapps**, published via GitHub Pages.

- **Website URL:** [https://oleg-125.github.io/](https://oleg-125.github.io/)
- **QuizSky Privacy Policy:** [https://oleg-125.github.io/quizsky/privacy/](https://oleg-125.github.io/quizsky/privacy/)
- **Authorized Digital Sellers (app-ads.txt):** [https://oleg-125.github.io/app-ads.txt](https://oleg-125.github.io/app-ads.txt)
- **Public Support & Contact Email:** `oivtrlpm@gmail.com`

---

## Directory Structure

```text
├── .nojekyll                 # Ensures GitHub Pages serves static files directly
├── README.md                 # Repository documentation
├── app-ads.txt               # IAB Tech Lab app-ads.txt specification file
├── index.html                # OIVapps Homepage
├── robots.txt                # Search engine crawler instructions
├── style.css                 # Responsive, accessible stylesheet
└── quizsky/
    └── privacy/
        └── index.html        # Official QuizSky Privacy Policy
```

---

## Maintenance & Updates

### Updating `app-ads.txt`
When Google AdMob production account setup is finalized in Phase 6B, append the authorized publisher entries (e.g., `google.com, pub-xxxxxxxxxxxxxxxx, DIRECT, f08c47fec0942fa0`) directly into `app-ads.txt` in the root directory.

### Adding New Games
Additional games and privacy policies can be cleanly added under subdirectories (e.g. `gamename/privacy/index.html`) while keeping the existing structure intact.
