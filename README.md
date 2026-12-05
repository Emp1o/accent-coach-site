# OrfoDragon landing site

Marketing site for **OrfoDragon** (ОрфоДракон), a Chrome and Yandex Browser extension for Russian stress (ударения), punctuation, flashcards, and Unified State Exam (ЕГЭ) practice. The live pages are served from GitHub Pages at [https://emp1o.github.io/accent-coach-site/](https://emp1o.github.io/accent-coach-site/).

The repository name still says `accent-coach-site`; the product name on the pages is OrfoDragon.

## What the site contains

- `index.html` — landing page: features, a school-pilot section, install steps, FAQ, and links to the extension
- `privacy.html` — privacy policy for the site and the local extension
- `styles.css`, `script.js` — layout, styling, and a small scroll-reveal animation
- `assets/`, `icons/` — screenshots, mascot art, and favicons
- `OrfoDrakon_full_user_manual.pdf` — full user manual (in Russian)
- `robots.txt`, `sitemap.xml`, `404.html` — basic site metadata

The landing page describes four main practice modes (stress, commas, flashcards, training) plus an EGE exam mode and reminders. The basic local version is presented as free (0 ₽). A Chrome Web Store listing is mentioned as a future option; the current public path is a GitHub Release.

Download and source links on the page point to the companion repository [accent-coach-extension](https://github.com/Emp1o/accent-coach-extension). The install button currently targets the release asset `v3.0` (`accent-coach-extension-master.zip`). Feedback is collected via a [Google Form](https://forms.gle/rbCUKHwBAbGJnM8K7).

## School pilot (as stated on the page)

The landing says a school pilot with students and teachers is in progress. The numbers below are **goals**, not measured results:

- 30+ landing visits
- 10+ clicks on the install button
- 5+ people who actually try the extension
- 8+ reviews
- average usefulness rating of 4.0/5 or higher
- learn which features matter most (stress, commas, flashcards, or EGE mode)

## Privacy and analytics

`privacy.html` states that the landing may use Yandex Metrica for anonymized visit, traffic-source, and button-click statistics, and that the local extension can store cards, settings, review history, and training results in the user's browser. The current local version is described as not required to send user texts to an external server for basic operation. The `index.html` page includes a Yandex Metrica counter (`108492491`).

## How to view locally

This is a static site. From the repository root:

```bash
python -m http.server 8080
```

Then open `http://127.0.0.1:8080/`.

There is no build step and no package manager.
