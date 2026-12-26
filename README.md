# Training Dashboard

Responsive, browser-local dashboard for Lyfta strength sessions and Garmin endurance/recovery data.

## Deploy with GitHub Pages
1. Open **Settings → Pages**.
2. Under **Build and deployment → Source**, choose **GitHub Actions**.
3. The workflow in `.github/workflows/pages.yml` deploys the site after a push to `main`.
4. The public URL will be `https://svenmonsch-blip.github.io/training-dashboard/`.

## Privacy
- This repository contains only website code.
- Imported personal data is stored in the browser's localStorage on the device where it was imported.
- The site does not send imported data to a server or commit it to GitHub.
- Use **Backup exportieren** to keep a local backup. Clearing browser data removes the local copy.

## Import format
Use **JSON-Vorlage** in the dashboard to download a starter structure. Replace the sample data with your own exported/assembled data. Supported top-level fields:
- `lyfta.workouts[]`: `title`, `performedAt`, `totalVolume`, `exercises[].name`, `exercises[].sets[].weight/reps/rir`
- `garmin.activities[]`: `name`, `date`, `activity_type`, `distance`, `duration_s`
- `garmin.health[]`: `date`, `sleep.duration_s`, `sleep.score`, `hrv.last_night_avg`, `body_battery`
- `notes[]`: optional text notes or objects with `title` and `text`

Garmin data must be accompanied by the Garmin attribution supplied by its connector when displayed in reports.
