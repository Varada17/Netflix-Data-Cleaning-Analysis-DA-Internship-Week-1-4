# Netflix Dataset Cleaning and Exploratory Data Analysis

## Project Overview

This project was completed as part of the Data Analytics Winter Internship – Week 1 assignment, titled **Find and Clean the Data**.

The project focuses on inspecting, cleaning and analysing the Netflix Movies and TV Shows dataset obtained from Kaggle. Python and Pandas were used for data processing, while Google Colab and Google Sheets were used for implementation and documentation.

## Dataset Information

- **Dataset:** Netflix Movies and TV Shows
- **Source:** [Kaggle – Netflix Dataset](https://www.kaggle.com/datasets/shivamb/netflix-shows)
- **Original Records:** 8,807
- **Total Columns:** 12
- **Original Missing Values:** 4,307
- **Duplicate Records:** 0

## Technologies Used

- Python
- Pandas
- KaggleHub
- Google Colab
- Google Sheets
- GitHub

## Data Cleaning Operations

The following operations were performed:

1. Inspected the original dataset and identified missing values.
2. Replaced missing values with "Not Available".
3. Checked and removed duplicate records where applicable.
4. Standardised text formatting by removing unnecessary leading and trailing spaces.
5. Converted date values into the YYYY-MM-DD format.
6. Identified three duration values incorrectly placed in the rating column and moved them to the correct duration column.
7. Verified the cleaned dataset.

### Cleaning Results

| Parameter | Before Cleaning | After Cleaning |
|---|---:|---:|
| Records | 8,807 | 8,807 |
| Columns | 12 | 12 |
| Missing Values | 4,307 | 0 |
| Duplicate Records | 0 | 0 |

## Exploratory Data Analysis

Five analytical questions were investigated:

1. What is the distribution of movies and TV shows?
2. Which countries contribute the most Netflix content?
3. Which release year has the highest number of titles?
4. What are the most common genres?
5. What is the distribution of content ratings?

### Key Findings

- Movies: 6,131 (69.62%).
- TV Shows: 2,676 (30.38%).
- Leading country: United States (3,690 titles).
- Second-leading country: India (1,846 titles).
- Highest represented release year: 2018 (1,147 titles).
- Most common genre category: International Movies (2,752 titles).
- Most common content rating: TV-MA (3,207 titles).

Country and genre counts include titles associated with multiple categories.

## Project Files

- `Data_Analytics_Week1_Netflix_Dataset.ipynb` – Google Colab notebook containing the Python implementation and analysis.
- `netflix_cleaned.csv` – Final cleaned Netflix dataset.
- `README.md` – Project documentation.

## Project Links

- [Google Colab Notebook](https://colab.research.google.com/drive/1T_uFSbAl-TXMXLxUWzDcc8RTHhrviVj3?usp=drive_link)
- [Google Sheets Workbook](https://docs.google.com/spreadsheets/d/1GWEiqeQFgIjKL6eEE5qbUCNwPusXzRv4dX8ucqenZvo/edit?usp=sharing)
- [Original Kaggle Dataset](https://www.kaggle.com/datasets/shivamb/netflix-shows)

## Conclusion

This project provided practical experience in data acquisition, data inspection, missing-value handling, data standardisation, data validation and exploratory data analysis.

It demonstrates the use of Python and Pandas to transform a raw dataset into a structured and analysis-ready dataset.

## Week 2 – Analyse with Formulas

### Objective
Analyse the cleaned Netflix Movies and TV Shows dataset using spreadsheet formulas and Pivot Tables.

### Work Completed
- Applied spreadsheet formulas: COUNTA, AVERAGE, COUNTIF, SUM, SUMIF, MAX, MIN, VLOOKUP and IF.
- Created a Pivot Table to analyse the distribution of Movies and TV Shows.
- Created another Pivot Table to identify the years with the highest number of Netflix titles.
- Calculated key statistics and documented analytical findings.

### Key Findings
- Total Netflix titles: 8,807
- Movies: 6,131
- TV Shows: 2,676
- Average release year: 2014.18
- Highest release year: 2018, with 1,147 titles.
- Titles released after 2015: 5,656.

### Google Sheets
[View Netflix Data Analysis – Week 1 & Week 2](https://docs.google.com/spreadsheets/d/1GWEiqeQFgIjKL6eEE5qbUCNwPusXzRv4dX8ucqenZvo/edit?usp=sharing)

### Tools Used
Google Sheets, Spreadsheet Formulas, Pivot Tables.

**Week 2 Status: Completed**


## Week 3 – Visualise the Data

### Objective
Visualise the cleaned Netflix Movies and TV Shows dataset using different chart types and create a dashboard to present important analytical findings.

### Work Completed
- Studied chart selection principles using the UC Berkeley Library article on choosing chart types.
- Created five different visualisations using Google Sheets.
- Created a pie chart to represent Movies vs TV Shows distribution.
- Created a line chart to analyse Netflix content release trends by year.
- Created a horizontal bar chart to identify the Top 10 countries by Netflix content.
- Created a horizontal bar chart to analyse the Top 10 genres.
- Created a column chart to examine Netflix content rating distribution.
- Arranged all five charts into a single dashboard.

### Key Findings
- Total Netflix titles: 8,807
- Movies: 6,131
- TV Shows: 2,676
- Highest country representation: India (1,046 titles)
- Top genres: International Movies (2,752), Dramas (2,427) and Comedies (1,674).
- Most common content ratings: TV-MA (3,207) and TV-14 (2,160).
- Highest release-year representation: 2018 (1,147 titles).

### Charts Created
1. Netflix Content Distribution – Movies vs TV Shows
2. Netflix Content Release Trends (1925–2021)
3. Top 10 Countries by Netflix Content
4. Top 10 Genres on Netflix
5. Netflix Content Rating Distribution

### Google Sheets
[View Netflix Data Analysis – Week 1, Week 2 and Week 3](https://docs.google.com/spreadsheets/d/1GWEiqeQFgIjKL6eEE5qbUCNwPusXzRv4dX8ucqenZvo/edit?usp=sharing)

### Reference Article
[UC Berkeley Library – Choosing a Chart Type](https://guides.lib.berkeley.edu/data-visualization/type)

### Tools Used
Google Sheets, Spreadsheet Formulas, Charts and Data Visualisation.

**Week 3 Status: Completed**


---


## Week 4 – Write the Insights Report

### Objective
Prepare a structured insights report based on the analysis and visualisations completed during Weeks 2 and 3 of the Netflix Data Analytics Internship.

### Work Completed
- Reviewed the findings obtained through spreadsheet formulas and Pivot Tables.
- Analysed the five visualisations created during Week 3.
- Prepared six key findings supported by numerical results and charts.
- Developed three practical recommendations based on the analytical findings.
- Documented the limitations of the dataset and analysis.
- Compiled the findings and recommendations into a structured Word report.
- Included the Google Sheets workbook and dashboard reference.

### Report Sections
1. About the Data
2. Questions Asked
3. Key Findings
4. Recommendations
5. Limitations

### Key Findings
- Total Netflix titles: 8,807.
- Movies: 6,131.
- TV Shows: 2,676.
- Highest release-year representation: 2018, with 1,147 titles.
- Top genres: International Movies, Dramas and Comedies.
- Most common content ratings: TV-MA and TV-14.
- Titles released after 2015: 5,656.

### Recommendations
- Use content distribution insights to support catalogue planning.
- Use genre and release-year trends to improve content discovery and promotional strategies.
- Improve content-rating communication and age-appropriate viewing awareness.

### Limitations
- The analysis is descriptive and does not include audience engagement or revenue data.
- Country and genre fields may contain multiple entries for individual titles.
- Missing information may affect the completeness of certain analyses.
- The dataset represents a particular catalogue snapshot rather than current Netflix content.

### Google Sheets
[View Netflix Data Analysis – Weeks 1, 2 and 3](https://docs.google.com/spreadsheets/d/1GWEiqeQFgIjKL6eEE5qbUCNwPusXzRv4dX8ucqenZvo/edit?usp=sharing)

### GitHub Repository
Netflix Data Cleaning and Analysis – Data Analytics Internship (Weeks 1–4)

### Tools Used
Google Sheets, Spreadsheet Formulas, Pivot Tables, Data Visualisation and Microsoft Word.

**Week 4 Status: Completed**

**Data Analytics Internship – Weeks 1 to 4: COMPLETED**
