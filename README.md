# Weather and Air Quality Data Pipeline

A small, automated ETL (Extract, Transform, Load) pipeline that pulls hourly weather and air quality data for four U.S. cities, cleans it with Python, stores it in a SQL database, and feeds a Data Studio dashboard.

Live dashboard: https://datastudio.google.com/s/hoP0mlgWLNA

Tools: Python (pandas), SQL (SQLite), Git and GitHub, GitHub Actions, Google Sheets, Data Studio (Data Studio)

---

## Why I built this

I built this project to learn, and to show, the core of the responsibilities of a Data Engineer: pulling data from a source, cleaning it, storing it in a database, answering questions with SQL, and presenting the results.

## How it works

Flowchart
    -Extract weather and air quality JSON data from Open-Metoe APIs
    -Tranform and clean data
    -Load the transformed data into SQLite
    -Saved Summary CSV to GitHub 
    -Created Google Sheet which imports the CSV
    -Data Studio dashboard uses Google Sheet as it's source and displays the data

The whole pipeline is one Python file, `pipeline.py`, with three stages. GitHub Actions runs it every morning automatically.

### 1. Extract

For each city, the script calls two free Open-Meteo APIs, one for weather and one for air quality. It asks for the last 92 days of hourly data plus today, in each city's local time zone, and in U.S. units (°F, mph, inches).

Weather API:      Temperature, precipitation, wind speed
Air Quality API:  US Air Quality Index (AQI), PM2.5 (fine particle pollution)

The untouched responses are saved as `data/raw_weather.csv` and `data/raw_air.csv`, so I can always check exactly what the API sent before any cleaning.

### 2. Transform

The same cleaning function runs on both tables. These are the rules, and the reason for each:

-Convert timestamps from text to real date-times. Text cannot be reliably grouped by day
-Drop duplicate city and hour rows. A repeated hour would be counted twice in the daily average
-Drop rows with empty values. Blank readings would skew the daily numbers
-Drop today. Today is unfinished.
-Remove temperatures outside -80 to 135 °F. A glitch should not become the "record high".

The script then summarizes each city's 24 hourly rows into one row per day: average, high and low temperature, total precipitation, highest wind, average and worst AQI, and average PM2.5. It also adds an `aqi_category` column ("Good", "Moderate" and so on), using the U.S. EPA's AQI bands applied to each day's worst hour.

### 3. Load

The two daily tables are written to a SQLite database, `data/weather.db`:

Table name: `daily_weather`
  -One city per day
  -Fields: `city`, `date`, `temp_avg_f`, `temp_max_f`, `temp_min_f`, `precip_in`, `wind_max_mph`

Table name: `daily_air`
  -One city per day
  -Fields: `city`, `date`, `aqi_avg`, `aqi_max`, `pm25_avg`, `aqi_category`

A SQL query joins the two tables on city and date. The result is saved as `data/daily_summary.csv`, which is the file the dashboard reads.

Each run replaces the tables rather than adding to them, so running the pipeline twice never creates duplicate rows.

### 4. Analysis

`analysis.sql` holds four queries:

1. Which city has the worst air quality on average? (`GROUP BY`, aggregates)
2. How many days did each city spend in each AQI category? (grouping by two columns)
3. What was the weather like on the ten worst air quality days? (`JOIN`)
4. Is air quality worse on hot days? (`CASE`, `JOIN`)

### 5. Dashboard

A Google Sheet imports `daily_summary.csv` from this repository with `IMPORTDATA`, and Data Studio reads the Sheet. The dashboard has headline scorecards, AQI over time by city, average AQI by city, and a table of the worst days, with filters for date range and city.

### 6. Automation

`.github/workflows/daily.yml` tells GitHub Actions to run the pipeline every day at 13:17 UTC (7:17 am Central Standard Time) and commit the updated data files back to this repository. The Google Sheet and dashboard then pick up the new data.

## Project structure

weather-air-pipeline/
  .github/workflows/daily.yml   daily schedule for GitHub Actions
  data/raw_weather.csv          hourly weather, as the API sent it
  data/raw_air.csv              hourly air quality, as the API sent it
  data/weather.db               SQLite database
  data/daily_summary.csv        joined daily data for the dashboard
  pipeline.py                   the pipeline: extract, transform, load
  analysis.sql                  SQL analysis queries
  requirements.txt              Python libraries needed
  README.md                     this file

## How to run it

You need Python 3 installed.

In Terminal:
git clone https://github.com/[YOUR-USERNAME]/weather-air-pipeline.git
cd weather-air-pipeline
python3 -m pip install -r requirements.txt
python3 pipeline.py

The last line printed should be `Done.`, just after a line reporting how many daily rows were loaded.

To run the analysis queries in Terminal:

sqlite3 -header -column data/weather.db < analysis.sql

## Problems I solved

-Git refused my first commit and asked me to configure `user.name` and `user.email`
  -Set both once with `git config --global`

-VS Code said the GitHub repository already existed when publishing
  -Checked GitHub and found an earlier copy with the same name 
  -Deleted the unused repository, then published again

-`weather_list` "is not defined", though the code looked right
  -The lines that used it had lost their indentation, which put them outside the function
  -Indented them 4 spaces, back inside the function
  -In Python, indentation is structure, not style. Variables made inside a function only exist there

-The API returned "400 Bad Request"
  -Read the request address in the error. `%2C` is a comma and `+` is a space, which revealed a stray space and the typo `win_speed_10m` 
  -Corrected the list to `temperature_2m,precipitation,wind_speed_10m`

-The raw weather file had far fewer rows than the air file 
  -Counted the lines in both files with `wc -l` and compared the two requests' parameters
  -Made both requests use the same `PAST_DAYS` setting

-SQL error: `near "-": syntax error` 
  -Removed a stray hyphen in `w.-precip_in` 
  
-GitHub listed my workflow by its file path, with no Run workflow button
  -Fixed the indentation, `ubuntu_latest` to `ubuntu-latest`, and a missing space in `run: python`

-GitHub flagged `actions/checkout@v4` and `actions/setup-python@v5`
  -GitHub has retired the Node.js 20 
  -Upgraded both to `@v6`

-The workflow failed with only "exit code 1"
  -Opened the failed step's log and read the lines above the summary 
  -The `requirements.txt` file name was misspelled, so GitHub couldn't install the libraries

## Data source

Weather and air quality data come from [Open-Meteo](https://open-meteo.com/)
