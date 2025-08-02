# COVID-19 Data Analysis by Province

This project performs exploratory data analysis and visualization on COVID-19 data categorized by date and province. It includes data preprocessing (cleaning and imputing missing values), grouping, and visualization of Confirmed, Recovered, and Death cases over time.

---

## Features

- Reads and processes COVID-19 case data from an Excel file.
- Handles missing values using `SimpleImputer` (mean strategy).
- Groups data by `Date` and `Province`.
- Visualizes trends in Confirmed, Recovered, and Death cases for each province using scatter plots.

---

## Project Structure

```plaintext
├── covid19_data.xlsx      # Input data file
├── covid_analysis.py      # Python script with full analysis and plots
├── README.md              # This file