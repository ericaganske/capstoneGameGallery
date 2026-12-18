# Sustainability Games Gallery
 
A public gallery of student-made sustainability games for the **University of St. Thomas Office of Sustainability**. Visitors can browse, search and play the games. Students submit new games through a simple form, and an admin approves them with one click.
 
**Live site:** https://ericaganske.github.io/capstoneGameGallery/
 
Built by **Team Gallery Gals** (Erica Ganske, Kristina Hildebrandt, Parnian Semsar) for CISC 480 Senior Capstone, Fall 2026.
 
---
 
## Purpose
 
The earlier games gallery was hard to grow: adding, updating or organizing games required technical knowledge. This project:
 
- Redesigns the gallery with St. Thomas branding so games are easy to find and play.
- Lets students submit their own games through a structured form.
- Lets the Office of Sustainability approve or remove games without coding.
 
## Features
 
- **Game cards** with cover image, title, team, description and tags
- **Live search** and a **filter by the eight official sustainability categories**
- **Game page** that plays the game inside the site, with *Fullscreen* and *Open in new tab*
- **About page** explaining the gallery and how to submit
- **Submission form + automation**: approved games appear on the site automatically
- **Responsive** on phones, tablets, landscape screens and large monitors
 
## Tech stack
 
- HTML, CSS and JavaScript (ES modules), with no framework and no build step
- Hosted on **GitHub Pages**
- Submissions through a **GitHub Issue Form**
- **GitHub Actions** + a Node.js 20 script update the game list
 
## How to access it
 
Open the live site: https://ericaganske.github.io/capstoneGameGallery/
 
### Run it on your computer
 
The site loads data with JavaScript, so open it through a local server (not by double-clicking the file):
 
- **VS Code:** right-click `index.html` → **Open with Live Server**, or
- **Terminal:** in this folder run `python3 -m http.server 8000`, then open http://localhost:8000
 
### Dependencies
 
- **To view or edit the site:** none. Any modern browser and a text editor.
- **For the automation:** Node.js 20, which GitHub Actions installs automatically. No packages to install.
 
## Add, edit or remove a game (no coding)
 
1. A student goes to **Issues → New issue → Submit a game** and fills in the form.
2. An admin reviews it and adds the **approved** label.
3. Within a few minutes the game is on the gallery, and the issue gets a confirmation comment.
 
- **Edit:** edit the issue; the gallery updates automatically.
- **Remove:** remove the **approved** label, or close the issue.
- **If something is missing or wrong**, the game is skipped and the issue gets a comment listing what to fix. The rest of the gallery is not affected.
 
Students need a free GitHub account to submit.
 
## Setup for a new owner (one time)
 
1. **Settings → Pages:** Deploy from a branch → `main` → `/ (root)`.
2. **Settings → Actions → General → Workflow permissions:** choose **Read and write permissions** and save. Without this, approved games cannot be saved.
3. To rebuild the gallery by hand: **Actions → Update gallery games → Run workflow**.
 
After changing `css/style.css`, increase the version number in the HTML files (`style.css?v=4` → `?v=5`) so visitors get the new design.
 
## Project structure
 
```
index.html                       Gallery: search, category filter, game cards
game.html                        Plays one game
about.html                       About the gallery and how to submit
css/style.css                    Design and colors
js/main.js                       Starts the right page
js/models/                       Game, Grouping (data classes)
js/data/DataLoader.js            Loads data/games.json
js/views/ViewBuilder.js          Builds page elements safely
js/controllers/                  HomePageController, GamePageController
data/games.json                  The game list (written by the automation; do not edit by hand)
images/                          Logos, hero photo and category pictures
images/games/                    Game cover pictures (saved by the automation)
.github/ISSUE_TEMPLATE/          The "Submit a game" form
.github/workflows/               The automation that updates the gallery
scripts/update-games.mjs         The script the automation runs
```
 
## Credits
 
Games and cover images belong to the student teams named on each card. Photos and logos belong to the University of St. Thomas and its Office of Sustainability.
 