# Caleb Payne | Final Web Development Project

A complete static website for the 26.7 final web development project. Six HTML pages, local Bootstrap CSS, a separate scratch stylesheet, supplied photographs, and an original single-file movie game. No server, API keys, or build process required.

## Preview locally

1. Extract the ZIP (do not open HTML files from inside the compressed folder).
2. Open `index.html` in your browser. The professional pages work without an internet connection.
3. Open `scratch.html` directly (the professional pages intentionally do not link to it). The embedded YouTube video and Tableau dashboard require internet access and may not work from a local `file://` URL.
4. Click Play Movie Mystery. The game works without an internet connection. Saved scores depend on browser storage permissions; use the hosted page for the most reliable experience.

## Publish with GitHub Pages (free)

1. Go to https://github.com and create an account. Sign in and verify your email.
2. Create a new **public** repository named `final-web-project`. Do not add private files or your original résumé document.
3. On the repository page, choose **Add file > Upload files** (or the upload link in an empty repository). Drag the *contents* of this extracted site folder, including `css` and `images`, into the upload area. Do not upload the ZIP or put the whole site inside another folder. Make sure `index.html`, `scratch.html`, `app.html`, `css/`, and `images/` appear at the repository root. Commit to `main`.
4. Open repository **Settings > Pages**. Under Build and deployment, set Source to **Deploy from a branch**. Select `main` and `/(root)`, then Save.
5. Open the URL shown by GitHub in the Pages settings once deployment succeeds. With the example repository name, the address will be `https://YOUR-USERNAME.github.io/final-web-project/`.
6. Open the deployed scratch page and test the YouTube video, Tableau dashboard (interact with a mark or dashboard control), game link, back-to-top anchor, photos, and navigation. Test the email and LinkedIn links too. Check on mobile and desktop. Do not submit until the live checks pass.
7. Submit the actual URLs your course requests. Example URLs (replace YOUR-USERNAME with your real account):
   - Professional homepage: `https://YOUR-USERNAME.github.io/final-web-project/`
   - Scratch page: `https://YOUR-USERNAME.github.io/final-web-project/scratch.html`
   - AI game: `https://YOUR-USERNAME.github.io/final-web-project/app.html`

Official instructions: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site and https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Site structure

- `index.html` — professional home page
- `resume.html` — HTML résumé
- `projects.html` — academic project descriptions; illustrations are schematic, not real charts or results
- `contact.html` — email and LinkedIn links; no inactive form
- `scratch.html` — independent LEGO hobby page, based on original hand-coded About Me material
- `app.html` — Movie Mystery; HTML, CSS, and JavaScript in a single file
- `css/bootstrap.css` — supplied Start Bootstrap Personal / Bootstrap 5.2.3 stylesheet (license header retained)
- `css/portfolio.css` — professional customization
- `css/scratch.css` — independent hand-coded scratch styling
- `images/` — local photos and favicon

## Rubric audit

| Requirement | Evidence / status |
|---|---|
| Professional, readable appearance | Four responsive professional pages, navy and white palette, local Bootstrap and custom CSS |
| Hosted online | PENDING: publish with GitHub Pages |
| No broken content | 64 local references and anchors checked; external services require live testing after deployment |
| Useful HTML résumé | `resume.html`: education, employment, volunteer work, skills, section navigation |
| From-scratch HTML, not Bootstrap | `scratch.html` uses only `css/scratch.css` and original hobby material |
| Nested ordered/unordered list | `scratch.html` collection section: `ol > li > ul` |
| Non-theme image | Daily Bugle and supplied family photos |
| Embedded YouTube video | Official LEGO designer video, iframe; verify playback live |
| On-page anchor | Collection, video, data, family, Back to top |
| Custom background | Scratch cream background defined in `css/scratch.css` |
| Custom external stylesheet | `css/scratch.css` linked and applied |
| At least 4 style definitions | Numerous named CSS selectors |
| Font color | `body`, `.scratch-header`, `.kicker`, `h2`, etc. |
| Font family | `body` uses Arial, Helvetica, sans-serif |
| At least 3 styled divs | `.scratch-header`, `.stats-block`, `.content-block`, `.game-callout`, etc. |
| Live interactive Tableau graph | Tableau Public iframe with embed and toolbar options; verify real interaction live |
| Navigation to professional pages | Scratch header and footer link to home; header links to résumé |
| Creative AI app | Movie Mystery: 40 films, 5 clues per movie, score, streak, difficulty filters, daily challenge and local saved scores |
| Single-page app | All game HTML, CSS and JavaScript contained in `app.html` |
| App linked from scratch | Header and bottom game callout |
| Extra graduate-student page | Not applicable based on supplied undergraduate degree information |

### Testing performed

- Parsed all six HTML pages; 64 local references and anchors resolve, images have alt text, and IDs are unique.
- Chromium offline rendering using inlined copies of local styles/images: all six pages at widths 1440, 390, and 320px (18 checks), with no horizontal overflow and all local images loading.
- Tested game logic in Chromium: correct/incorrect guesses, clue reveal, points, streaks, give-up, final-round summary, difficulty selection, unique rounds, daily repeat, first daily result and best scores using a simulated localStorage object. No JavaScript exceptions during these tests. Native browser storage and actual file navigation were not testable in the restricted environment.
- Public source listings were found for both external embeds, and the Tableau iframe format matches Tableau documentation. Their live playback and interactivity, external profile access, and GitHub Pages deployment have not been tested.

## Sources and decisions to review

- Professional content uses the uploaded 2027 résumé. The degree date range and 4.00 GPA are reproduced as supplied. The Tesla role replaces the older scratch résumé's inconsistent employer name. Review the unusually large 50,000+ daily labeling metric before publishing; it is copied from the résumé, not independently confirmed.
- Academic project descriptions were chosen from previous coursework, with no invented results. Verify these descriptions match your actual work.
- The family photo appears only on the scratch page. **All GitHub Pages pages and uploaded images are public, even if the homepage doesn't link to the scratch page.** Review whether you want this photo and your email online. Your phone number is omitted.
- LEGO video: https://www.youtube.com/watch?v=nzXJSre6jAQ (official LEGO designer video).
- Tableau Public: https://public.tableau.com/app/profile/michael.dunphy8764/viz/TheJoyofLEGO-IronViz2021/Dashboard — The Joy of LEGO, Michael Dunphy. Embed URL parameters: https://help.tableau.com/current/pro/desktop/en-us/embed_list.htm
- Template: Start Bootstrap Personal, MIT license, copyright 2013–2023 Start Bootstrap. Bootstrap 5.2.3, MIT license. Original headers retained.
- Movie game was written with AI assistance; review and personalize a few clues, styling details, or mechanics yourself to demonstrate your creative contribution. The scratch page was adapted from your original hand-coded About Me page; review the HTML and CSS so you can explain the nested list, anchors, custom styling and embeds.
