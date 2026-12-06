# Karnataka MPLADS – Infrastructure Development & Monitoring Portal

A Streamlit academic demonstration dashboard for exploring MPLADS project records, financial indicators, review flags and Karnataka infrastructure visuals.

## Files

- `app.py` — complete Streamlit application. **All seven reference images are embedded inside this file**, so you do not need an `assets/` folder or separate photo downloads.
- `requirements.txt` — Python dependencies.
- `MPLADS_Dashboard_Data_TEMPLATE.csv` — example CSV structure. Replace it with your real dataset, named exactly `MPLADS_Dashboard_Data.csv`.

## Run locally

```bash
python -m pip install -r requirements.txt
streamlit run app.py
```

## Deploy on GitHub + Streamlit Community Cloud

1. Create a new GitHub repository, for example `karnataka-mplads-portal`.
2. Upload `app.py`, `requirements.txt`, and `README.md`.
3. If you want the dashboard to show your actual records, upload your real dataset as `MPLADS_Dashboard_Data.csv` in the repository root. The template CSV is only sample data; do not present it as real government data.
4. Open Streamlit Community Cloud and sign in with GitHub.
5. Choose **Create app**, select your repository and `main` branch, and set the main file path to `app.py`.
6. Click **Deploy**.

## Dataset columns

The app recognizes common names for project, state, district, MP, sanctioned amount, released amount, expenditure, status, anomaly flag and review reason. The included template shows one supported column naming pattern.

## Important notice

This is an academic demonstration portal, not an official Government of Karnataka website and not affiliated with any government department. Verify current office-holder designations, data accuracy, emblem use and image permissions before public presentation or deployment. The embedded photos are reference images included in this starter code; confirm you have permission to publish them.
