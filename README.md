# Alex Shoghi Tekmedash — personal website

A single-page portfolio site (`index.html`) for GitHub Pages. It needs no build tools.

## What's in this folder
- `index.html`: the whole website (layout, colors and text all in one file)
- `cv.pdf`: the one-page CV linked by the "download CV" buttons
- `images/profile.jpg`: **add your photo here** (a square photo works best)
- `images/projects/`: **add one picture per project**, named as listed below

| Project | Picture file name |
| --- | --- |
| Quantum Tunneling III-V (GaAs) Devices | tunneling-devices.jpg |
| Automated Low-Noise Electrical Characterization | lockin-measurements.jpg |
| Custom SThM Probes | sthm-probe.jpg |
| Data-Driven Multimodal SThM | multimodal-sthm.jpg |
| Lock-in IR Thermography | ir-thermography.jpg |
| ML for Battery State of Health | battery-soh-ml.jpg |
| Battery Health from Anisotropic Thermal Conductivity | anisotropic-battery.jpg |
| Spatially Aware Battery Thermal Sensor | thin-film-sensor.jpg |
| Frequency-Domain Heat Conduction | heat-conduction-model.jpg |
| Photonic Crystals for Nanokelvin Thermometry | photonic-crystal.jpg |
| Tunable Nanopore Sensing | nanopore.jpg |
| Micro-Swimmers, Solvers & PIV | micro-swimmers.jpg |

Until a picture is added, its card shows a striped placeholder with the file name.

## Put it online with GitHub Pages (free)
1. Create a free account at github.com. Your username becomes your web address.
2. Click **+ → New repository**. Name it exactly `YOUR-USERNAME.github.io`, set it to **Public**, and click **Create repository**.
3. On the new repository page, click **uploading an existing file**. Drag in the *contents* of this folder (`index.html`, `cv.pdf`, `README.md` and the `images` folder), then click **Commit changes**.
4. Go to **Settings → Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, Branch to **main**, folder **/(root)**, and click **Save**.
5. Wait 1–2 minutes, then open `https://YOUR-USERNAME.github.io`.

## Before you share it, replace these placeholders in `index.html`
- `YOUR-LINKEDIN`: your LinkedIn profile address
- `YOUR-SCHOLAR-LINK`: your Google Scholar profile (or delete that button)
- `YOUR-USERNAME`: your GitHub username
Also put the same site address into the first line of the CV `.tex` file.

## Updating later
Open the file on GitHub, click the pencil icon to edit, and commit. To change a picture, upload a new file with the same name. The site updates within a minute or two.

## Changing the look
Colors are at the top of `index.html` under `:root`. For example, change `--accent:#7ee787` (green) to `#79c0ff` for blue.

## In the news section
Each story is one `<article class="news-item">` in `index.html`. Copy one to add a story.
To show a logo, put a small image in `images/news/` with the file name used in that item
(`rutgers-mae.png`, `rutgers-techfinder.png`). Until you do, a simple icon shows instead.
