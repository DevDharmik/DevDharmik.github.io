# Dharmik Champaneri: Portfolio

Live site: https://devdharmik.github.io

Data scientist in Berlin (M.Sc. Data Science, UE Applied Sciences, completing February 2027). Available for full-time roles from March 2027.

## What's on the site
- A colour dot-matrix portrait hero (canvas particles that react to the cursor)
- A project graph that highlights the matching cluster as you scroll
- One section per project, each with a headline result and links to code:
  - **PitWall Intelligence**: F1 constructor performance and sponsorship value (test R² 0.976, podium AUC-ROC 0.928), with a live Streamlit dashboard
  - **Smart-building anomaly detection**: consensus of Z-score, IQR and Isolation Forest with LLM explanations (about 4.9M records, 565+ buildings)
  - **YouTube comment sentiment**: rebuild of my undergraduate paper (91% F1 baseline)
  - **Spotify ETL and World Bank dashboard**: Python, pandas, SQLAlchemy, PostgreSQL

## Files
| File | Purpose |
|---|---|
| `index.html` | The whole site (HTML, CSS and JS in one file, no build step) |
| `portrait.png` | Transparent cut-out used for the particle hero |
| `cv.pdf` | CV download |

## Run locally
The portrait reads image pixels with a canvas, so open it through a local server, not by double-clicking the file:

```bash
git clone https://github.com/DevDharmik/DevDharmik.github.io.git
cd DevDharmik.github.io
python3 -m http.server 8000
```
Then open http://localhost:8000.

## Deploy
GitHub Pages, served from the `main` branch root. Pushing to `main` updates the live site within about a minute; if it looks stale, check the Actions tab and hard-refresh.

## Contact
dharmikchampaneri@gmail.com · https://github.com/DevDharmik
