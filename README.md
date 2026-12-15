# FIT5202 Assignment 1: Analysing Road Safety Data

Monash University, FIT5202 Data Processing for Big Data (S1 2026).
Large-scale analysis of UK road accident data using Apache Spark (PySpark 4.x, DataFrame API and Spark SQL, local mode with 4 cores).

## Contents

| File | Description |
|------|-------------|
| `A1_mngu0204.ipynb` | Solution notebook (code, outputs and discussion) |
| `A1_mngu0204.pdf` | PDF export of the notebook with all outputs |

## Datasets (not included)

The raw data (about 2.4 GB) is distributed via Moodle and excluded from this repository. Place these files next to the notebook to re-run it:

- `accidents.csv`: casualty records for each collision
- `collision.csv`: collision case information
- `vehicle.csv`: vehicles involved in each collision
- `police_force.json`: police force id to name mapping
- `metadata.xlsx`: column descriptions

## Tasks

**Part 1: Data Loading and Transformation (15%)**
- 1.1 Create a `SparkSession` (Europe/London time zone, `local[4]`), load the CSV/JSON files with explicit `StructType` schemas, and show row counts and the first 5 records.
- 1.2 Data cleansing: drop null key IDs and the `-1` missing code, apply the UK bounding box (latitude 49 to 61, longitude -9 to 2) with an `isUK` UDF, check partition counts, and discuss default CSV partitioning and partition strategy for year/month/weather aggregations.

**Part 2: Working with DataFrames (50%)**
1. Convert the `DD/MM/YYYY` date string to `DateType` and extract year and month.
2. Join collisions with the police force mapping.
3. Severe/fatal to slight ratio: darkness with rain/snow vs clear daylight.
4. Most common manoeuvres for young drivers (17-21) in small-engine cars that left the carriageway.
5. Vehicle type most associated with fatal pedestrian casualties.
6. Vehicle and casualty counts per collision; average driver age, initiating vs last vehicle in multi-vehicle collisions.
7. Collisions by police force and road type, with the top road type per force.
8. District "Danger Index": (Fatal*5 + Serious*3 + Slight*1) / Total collisions.
9. Open exploration: two plots and a discussion of attributes correlated with casualty number and severity.

**Part 3: Query Optimisation (35%)**
- 3.1 Top 5 accidents per year involving mostly casualties aged 20-25 and a new (under 3 years) initiating vehicle, implemented in the DataFrame API and in Spark SQL, with timing and a performance discussion.
- 3.2 Spark UI DAG analysis and bottleneck identification.
- 3.3 Optimised implementation and measured improvement.

## Key results

- Darkness with rain/snow has a severe/fatal to slight ratio of 0.2212, against 0.2005 in clear daylight.
- DataFrame API (19.7 s) and Spark SQL (19.2 s) run in near-identical time, since both go through Catalyst.
- The main bottleneck was the Python `isUK` UDF (`BatchEvalPython`). Replacing it with native column expressions, lowering `spark.sql.shuffle.partitions` from 200 to 8 and caching the cleaned DataFrame brought the query to 13.7 s, a 30.5% improvement.

## Running

Use Python 3 with PySpark 4.x (the course Docker image works), then open the notebook in Jupyter and run all cells.
