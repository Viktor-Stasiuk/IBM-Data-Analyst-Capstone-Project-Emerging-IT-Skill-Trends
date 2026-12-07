# IBM Data Analyst Capstone Project: Emerging IT Skill Trends

IBM Data Analyst Capstone: Collecting, wrangling, analyzing, and visualizing global tech skill trends from job APIs, web scraping, and the Stack Overflow Developer Survey using Python, Pandas, Excel, IBM Cognos Analytics, and Google Looker Studio.

An end-to-end data analytics project completed as part of the **IBM Data Analyst Professional Certificate** (via **NPower Canada — AI & Data Analytics Program**).

## Project Overview

Acting as a **Data Analyst** at a global IT and business consulting firm, this project investigates current and emerging technology skill demands to support annual talent and training strategy reports.

### Key Analytical Questions
- Which **programming languages** are currently most in demand?
- Which **database technologies** are most sought after by employers?
- Which **platforms, web frameworks, and development tools** are most popular among developers?

## Data Sources
- **Job Postings API** — Structured job market dataset accessed via REST API (local Flask API serving a curated Naukri/Kaggle job postings JSON dataset).
- **Web Scraping** — Programming language salary and trend data extracted directly from HTML web pages.
- **Developer Surveys** — Global developer insights from the **Stack Overflow Developer Survey** (`65,457` rows × `114` columns covering `185` unique countries).

## Project Workflow & Progress

### Module 1 — Data Collection
- [x] **Collecting Data Using APIs (Labs 1–2 | Checklist: 100%):**
  - `PY0101EN-5 3_Requests_HTTP.ipynb` *(Optional Lab 1)* — HTTP protocol fundamentals (`GET`/`POST`, headers, status codes, JSON and binary file handling).
  - `Collecting_job_data_using_APIs-Lab.ipynb` & `Jobs_API.ipynb` *(Lab 2)* — Querying the local Flask Jobs REST API, counting open roles across 7 major US tech hubs and 12 key technical skills, and exporting structured Excel reports (`job-postings.xlsx`, `job-postings-skills.xlsx`).
- [x] **Collecting Data Using Web Scraping (Labs 3–4 | Checklist: 100%):**
  - `Web-Scraping-Review-Lab.ipynb` *(Lab 3)* — Practicing HTML parsing (`<a>`, `<img>`, `<table>`) with `requests` and `BeautifulSoup`.
  - `Web-Scraping-Lab.ipynb` *(Lab 4)* — Extracting programming language names and average annual salaries from HTML tables and saving the cleaned dataset to `popular-languages.csv`.
- [x] **Exploring Data (Lab 5 | Checklist: 100%):**
  - `M1ExploreDataSet-lab_V2.ipynb` *(Lab 5)* — Initial inspection of the Stack Overflow Developer Survey dataset (`65,457` rows, `114` columns, column data types, approximate mean respondent age of `32.68` years, and `185` unique countries).
- [x] **Graded Quiz: Data Collection**

### Module 2 — Data Wrangling
- [ ] **Labs 6–7:** Finding & Removing Duplicates
- [ ] **Labs 8–9:** Finding & Imputing Missing Values
- [ ] **Lab 10:** Normalizing Data
- [ ] **Lab 11 & Graded Quiz:** Data Wrangling Capstone Lab & Assessment

### Module 3 — Exploratory Data Analysis (EDA)
- [ ] **Lab 12:** Exploratory Data Analysis Overview
- [ ] **Lab 13:** Analyzing Data Distribution
- [ ] **Lab 14:** Handling Outliers
- [ ] **Lab 15 & Graded Quiz:** Finding Correlation & Assessment

### Module 4 — Data Visualization
- [ ] **Lab 16:** Data Visualization Fundamentals
- [ ] **Labs 17–18:** Visualizing Distribution (*Histograms, Box Plots*)
- [ ] **Labs 19–20:** Visualizing Relationship (*Scatter Plots, Bubble Plots*)
- [ ] **Labs 21–22:** Visualizing Composition (*Pie Charts, Stacked Charts*)
- [ ] **Labs 23–24 & Graded Quiz:** Visualizing Comparison (*Line Charts, Bar Charts*) & Assessment

### Module 5 — Building A Dashboard
- [ ] **Lab 25 / Lab 26:** Building an Interactive Dashboard (*IBM Cognos Analytics / Google Looker Studio*)
- [ ] **Graded Quiz:** Building A Dashboard

### Module 6 — Final Assignment: Present Your Findings
- [ ] **Executive Data Storytelling Deck:** Compiling insights, visualizations, and strategic recommendations (PowerPoint / PDF)
- [ ] **Final Project Submission & Evaluation**

## Repository Structure

```text
├── 01_Data_Collection/
│   ├── Collecting_job_data_using_APIs-Lab.ipynb   # Lab 2: Collecting & analyzing job postings via API
│   ├── Jobs_API.ipynb                             # Local Flask server for Jobs REST API
│   ├── jobs.json                                  # Source job postings dataset (JSON)
│   ├── job-postings.xlsx                          # Exported job counts by US location
│   ├── job-postings-skills.xlsx                   # Exported job counts across 12 key tech skills
│   ├── Web-Scraping-Lab.ipynb                     # Lab 4: Extracting language salary data
│   ├── popular-languages.csv                      # Scraped programming languages & salaries dataset
│   └── M1ExploreDataSet-lab_V2.ipynb              # Lab 5: Initial exploration of Stack Overflow survey data
├── 02_Data_Wrangling/                             # Planned: Module 2 notebooks & cleaned datasets
├── 03_Exploratory_Data_Analysis/                  # Planned: Module 3 EDA notebooks
├── 04_Data_Visualization/                         # Planned: Module 4 Python visualization notebooks
├── 05_Building_A_Dashboard/                       # Planned: Module 5 Cognos / Looker Studio dashboard assets
├── 06_Final_Presentation/                         # Planned: Module 6 executive report (PPTX / PDF)
└── README.md                                      # Project documentation
```

## Tools & Technologies
- **Languages & Libraries:** Python (`requests`, `BeautifulSoup`, `pandas`, `numpy`, `openpyxl`, `matplotlib`, `seaborn`)
- **Data Formats & Storage:** REST APIs (Flask), JSON, CSV, Excel (`.xlsx`), SQL
- **BI & Visualization:** IBM Cognos Analytics, Google Looker Studio, Jupyter Notebook
- **Version Control:** Git & GitHub

## Author
**Viktor Stasiuk** — Data & AI Analytics | Calgary, AB, Canada
