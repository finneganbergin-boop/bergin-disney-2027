# Bergin Family Disney Vacation Trip 2027 — Countdown 🏰

A whimsical countdown site to **May 3rd, 2027** — the Bergin family's next Walt Disney World trip — with a monorail-style split-flap countdown board, a boarding-pass ticket, and a scrapbook of photos from the 2025 trip.

It's a static site (just HTML/CSS/JS + images), so it's free to host on **GitHub Pages**.

## 🚀 Publish it in 5 minutes

1. **Create a new repository** on GitHub (e.g. `bergin-disney-2027`). Keep it Public (Pages on free GitHub accounts requires a public repo, unless you have GitHub Pro/Team/Enterprise).

2. **Upload these files**, keeping the folder structure exactly as-is:
   ```
   your-repo/
   ├── index.html
   └── img/
       ├── balloons-castle.jpg
       ├── bambi-magic.jpg
       ├── castle-night-show.jpg
       ├── family-hollywood-blvd.jpg
       ├── family-with-princess.jpg
       ├── haunted-mansion-carry.jpg
       ├── haunted-mansion-spooky.jpg
       ├── millennium-falcon.jpg
       ├── oak-trail-golf.jpg
       ├── slinky-dog-dash.jpg
       ├── stormtroopers.jpg
       ├── tinkerbell-hollywood.jpg
       └── wdw-entrance.jpg
   ```

   Easiest way: on the repo's GitHub page, click **Add file → Upload files**, then drag the whole `index.html` file and the `img` folder in, and click **Commit changes**.

   (Or, if you're comfortable with the command line, from inside this folder:
   ```bash
   git init
   git add .
   git commit -m "Bergin Family Disney countdown"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
   git push -u origin main
   ```
   )

3. **Turn on GitHub Pages**:
   - Go to your repo → **Settings** → **Pages** (left sidebar).
   - Under "Build and deployment" → **Source**, choose **Deploy from a branch**.
   - Under **Branch**, choose `main` and folder `/ (root)`, then **Save**.

4. Wait about a minute, then refresh that Pages settings tab — GitHub will show your live link, something like:
   ```
   https://YOUR-USERNAME.github.io/YOUR-REPO/
   ```

5. Share that link with the family. The countdown updates live in anyone's browser — no server needed.

## ✏️ Customizing

- **Change the date/time**: open `index.html`, search for `Date.UTC(2027, 4, 3, 12, 0, 0)` near the bottom (this is May 3, 2027, 8:00 AM Eastern, written in UTC). Adjust the numbers (year, month index 0–11, day, UTC hour) to change the target moment.
- **Swap or add photos**: drop new images into `img/` and update the `<img src="img/...">` lines in the "Snapshots From Our Last Adventure" gallery section, plus the caption text in each `<figcaption>`.
- **Change names/wording**: the "Admit One Family — Boarding Pass" card near the top of the page has editable passenger/destination/date fields.

Enjoy the countdown! ✨
