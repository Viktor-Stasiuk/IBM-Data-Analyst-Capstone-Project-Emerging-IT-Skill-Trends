# IBM Data Analyst Capstone Project: Emerging IT Skill Trends

IBM Data Analyst Capstone: Collecting, wrangling, and analyzing global tech skill trends from job APIs, web scraping, and the Stack Overflow Developer Survey using Python, Pandas, Excel, and IBM Cognos Analytics.

An end-to-end data analytics project completed as part of the **IBM Data Analyst Professional Certificate** (via **NPower Canada — AI & Data Analytics Program**).

## Project Overview

Acting as a **Data Analyst** at a global IT and business consulting firm, this project investigates current and emerging technology skill demands to support annual talent and training strategy reports.

### Key Analytical Questions
- Which **programming languages** are currently most in demand?
- Which **database technologies** are most sought after by employers?
- Which **Integrated Development Environments (IDEs)** and tools are most popular among developers?

## Data Sources
- **Job Postings API** — Structured job market dataset accessed via REST API (local Flask API serving a curated Naukri/Kaggle job postings JSON dataset).
- **Web Scraping** — Programming language salary and trend data extracted directly from web pages and training portals.
- **Developer Surveys** — Global developer insights from the **Stack Overflow Developer Survey** (CSV / Excel / SQLite datasets).

## Project Workflow & Progress

- [x] **Module 1 — Data Collection (APIs):**
  - `PY0101EN-5 3_Requests_HTTP.ipynb` — HTTP protocol fundamentals (`GET`/`POST`, headers, status codes, JSON and binary file handling).
  - `Collecting_job_data_using_APIs-Lab.ipynb` — Querying the Jobs REST API, counting open roles across 7 major US tech hubs and 12 key technical skills, and exporting structured Excel reports (`job-postings.xlsx`, `job-postings-skills.xlsx`).
- [x] **Module 2 — Data Collection (Web Scraping):**
  - `Web-Scraping-Lab.ipynb` — Extracting tabular programming language and average annual salary data from HTML pages using `requests` and `BeautifulSoup`, and exporting the cleaned dataset to `popular-languages.csv`.
- [ ] **Module 3 — Data Wrangling:** Handling duplicates, missing values, and data normalization.
- [ ] **Module 4 — Exploratory Data Analysis (EDA):** Statistical analysis, distribution checks, outlier detection, and correlation insights.
- [ ] **Module 5 — Data Visualization & Dashboarding:** Interactive executive dashboard built in **IBM Cognos Analytics** alongside Python visualizations.
- [ ] **Module 6 — Final Presentation:** Executive data storytelling deck summarizing key market findings and recommendations.

## Repository Structure

```text
├── 01_Data_Collection/
│   ├── Collecting_job_data_using_APIs-Lab.ipynb   # API Lab: Collecting & analyzing job postings
│   ├── Jobs_API.ipynb                             # Local Flask server for Jobs REST API
│   ├── jobs.json                                  # Source job postings dataset (JSON)
│   ├── job-postings.xlsx                          # Exported job counts by US location
│   ├── job-postings-skills.xlsx                   # Exported job counts across 12 key tech skills
│   ├── Web-Scraping-Lab.ipynb                     # Web Scraping Lab: Extracting language salary data
│   └── popular-languages.csv                      # Scraped programming languages & salaries dataset
└── README.md                                      # Project documentation
```

## Tools & Technologies
- **Languages & Libraries:** Python (`requests`, `pandas`, `openpyxl`, `BeautifulSoup`, `matplotlib`, `seaborn`)
- **Data Formats & Storage:** REST APIs (Flask), JSON, CSV, Excel (`.xlsx`), SQL
- **BI & Visualization:** IBM Cognos Analytics, Jupyter Notebook
- **Version Control:** Git & GitHub

## Author
**Viktor Stasiuk** — Data & AI Analytics | Calgary, AB, Canada
