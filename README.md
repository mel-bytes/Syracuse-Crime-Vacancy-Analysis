# Syracuse Crime and Vacancy Analysis

## Project Overview
This project explores the spatial relationship between crime incidents and vacant 
properties across Syracuse neighborhoods using 2023 open data. The goal was to 
identify which crime types dominate in different areas and determine whether 
high-vacancy neighborhoods share common crime patterns that could inform policy 
interventions.

## Research Questions
- What are the most common types of crimes in Syracuse?
- How are vacant properties distributed across Syracuse neighborhoods?
- What is the relationship between crime incidents and vacant properties in 
high-vacancy neighborhoods?

## Data Sources
Both datasets are from the [Syracuse Open Data Portal](https://data.syr.gov/pages/open-data-inventory):
- **Crime Data 2023 (Part 1 Offenses)** - 6,633 crime incidents (GeoJSON)
- **Syracuse Vacant Properties** - 1,651 vacant properties (CSV)

## Key Findings
- Larceny is the most common crime type, making up 50.7% of all incidents
- Northside has the highest crime count (975) with significant vacancies (177)
- Lakefront shows high crime (483) despite minimal vacancies (2), driven by 
high-traffic areas like Destiny Mall
- Crime and vacancy are related but not perfectly correlated. Population density, 
foot traffic, and economic conditions all play important roles

## Project Structure
- `data/` - Raw and cleaned CSV datasets
- `notebooks/` - Jupyter notebook with full analysis
- `report/` - Final project report (PDF)

## Technologies Used
- Python 3.x
- pandas
- json
- matplotlib

## Author
Melissa Nare
Syracuse University
IST652: Scripting for Data Analysis
