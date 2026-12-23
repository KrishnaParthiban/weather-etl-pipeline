# Weather ETL Pipeline

![Dashboard overview](docs/dashboard-overview.png)


# Weather ETL Pipeline

An automated ETL pipeline that downloads hourly weather data for five South Indian cities, cleans and validates it with Python, stores it in PostgreSQL, refreshes it every hour with cron, and shows it in a Power BI dashboard.

![Dashboard overview](docs/dashboard-overview.png)

## What it does

1. **Extract:** calls the free Open-Meteo API for each city (no API key needed), with retries if the API or the internet fails.
2. **Transform:** cleans the data with pandas, skips future hours and rejects rows that fail the quality checks.
3. **Load:** saves the rows into PostgreSQL. An upsert updates existing rows, so running the pipeline twice never creates duplicates.
4. **Automate:** cron runs the pipeline every hour, and every run is written to a log table and a log file.
5. **Visualize:** Power BI reads SQL views and shows the latest weather, trends, rainfall and pipeline health.

## Architecture

```
Open-Meteo API -> extract.py -> transform.py -> load.py -> PostgreSQL -> SQL views -> Power BI
                                                      ^
                                               cron (every hour)
```

## Cities and data

- **Cities:** Coimbatore, Chennai, Madurai, Bengaluru, Kochi
- **Hourly variables:** temperature, relative humidity, precipitation, wind speed
- **Timezone:** Asia/Kolkata

Note: Open-Meteo values come from weather models, not from a sensor in each city, so they can differ slightly from IMD station readings.

## Tech stack

Python, pandas, requests, PostgreSQL, SQL (views), Linux cron, Bash, Power BI, Git and GitHub, unittest.

## Project structure

```
weather-etl-pipeline/
  main.py              run the pipeline (--init-db, --backfill, --export-csv)
  config.py            cities, API settings, quality rules
  requirements.txt     Python packages
  .env.example         template for the private .env file
  etl/                 extract.py, transform.py, load.py, db.py
  sql/                 schema.sql (tables), views.sql (views for Power BI)
  scripts/run_etl.sh   script that cron runs every hour
  tests/               unit tests (no internet or database needed)
  docs/                dashboard screenshots
```

## Database

- **Tables:** `cities`, `weather_hourly`, `etl_run_log`
- **Views for Power BI:** `v_hourly_weather`, `v_daily_weather`, `v_data_freshness`

## How to run it

Requires Ubuntu (or WSL), Python 3 and PostgreSQL.

```bash
git clone git@github.com:KrishnaParthiban/weather-etl-pipeline.git
cd weather-etl-pipeline
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env        # then set DB_PASSWORD in .env
python main.py --init-db    # create tables and views
python main.py --backfill 7 # load 7 days of history
```

Run the tests:

```bash
python -m unittest discover -s tests -t . -v
```

Schedule it every hour (replace the path with your own):

```bash
chmod +x scripts/run_etl.sh
crontab -e
# add this line:
0 * * * * /home/YOUR_USER/weather-etl-pipeline/scripts/run_etl.sh
```

Optional: `python main.py --export-csv` writes CSV files to `exports/` as a fallback for Power BI.

## Dashboard

The Power BI dashboard connects to the PostgreSQL views and includes:

- A city slicer that filters all sections
- Latest temperature, humidity, wind, and today's rain
- A 7-day temperature strip with rain icons
- An hourly temperature trend
- Daily rainfall and rain share by city
- A pipeline health table showing the last observation for each city

## Reliability features

- Retries (3 attempts) with a wait between attempts when the API fails
- Data validation that rejects bad rows and logs how many were rejected
- Duplicate-safe upserts, so the pipeline can be re-run safely
- A run log table (`etl_run_log`) and log files in `logs/`
- Secrets kept in `.env`, which is excluded from Git
- Unit tests for the extract and transform steps

## Possible improvements

- Add cloud cover, pressure, UV index and air quality
- Containerize with Docker
- Orchestrate with Airflow and move the database to the cloud for scheduled refresh
- Add email alerts when a run fails

## Author

Krishna, B.Tech Information Technology.
GitHub: [KrishnaParthiban](https://github.com/KrishnaParthiban)
Email: kp086719@gmail.com
