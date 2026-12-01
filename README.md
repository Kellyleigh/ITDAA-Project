# ITDAA Project – Data Mining and Analysis

A Python-based data mining and analysis project exploring developer survey data and user reviews of ChatGPT. The project uses Jupyter Notebooks to clean datasets, perform exploratory data analysis, investigate trends, and communicate findings through visualisations.

## Project Overview

This project consists of three Jupyter Notebooks, each addressing a different data analysis task:

1. **Question 1 – Data Cleaning and Preparation**
   - Works with Stack Overflow Developer Survey data from 2021–2023.
   - Cleans and prepares survey data for analysis.
   - Handles missing values and transforms selected fields.
   - Produces a cleaned dataset for subsequent analysis.

2. **Question 2 – Exploratory Data Analysis**
   - Explores developer demographics and professional backgrounds.
   - Investigates education, age, coding experience, and developer roles.
   - Examines programming language and database technology usage.
   - Uses queries and visualisations to explore patterns in the data.

3. **Question 3 – ChatGPT Review Analysis**
   - Analyses a dataset of ChatGPT reviews.
   - Cleans and processes review text and related fields.
   - Applies TextBlob sentiment analysis to estimate review sentiment.
   - Explores ratings, sentiment patterns, keywords, and frequently mentioned topics.
   - Uses charts and word clouds to communicate findings.

## Technologies and Tools

- **Python 3** – Data processing and analysis
- **Jupyter Notebook** – Interactive development and documentation
- **Pandas** – Data manipulation and cleaning
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualisation
- **Seaborn** – Statistical visualisation
- **SciPy** – Statistical analysis
- **TextBlob** – Text processing and sentiment analysis
- **WordCloud** – Word cloud generation
- **NLTK** – Natural language processing
- **SQLite** – Database access for survey data

## Repository Structure

```text
ITDAA-Project/
│
├── ITDAA4-12 Project Question 1.ipynb
├── ITDAA4-12 Project Question 2.ipynb
├── ITDAA4-12 Project Question 3.ipynb
│
├── cleaned_github_survey.csv
├── chatgpt_reviews.csv
│
└── README.md
```

**Note:** `Github.db` is referenced by the first two notebooks but is not currently included in the repository. The repository structure above describes the main project files; additional files may be present.

## Getting Started

### Prerequisites

Install the following:

- Python 3
- Jupyter Notebook or JupyterLab
- The Python libraries listed in the installation section

### 1. Clone the repository

```bash
git clone https://github.com/Kellyleigh/ITDAA-Project.git
cd ITDAA-Project
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

On macOS or Linux:

```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scipy textblob wordcloud nltk jupyter
```

### 4. Launch Jupyter

```bash
jupyter notebook
```

Open the notebooks from the Jupyter interface.

## Running the Notebooks

The notebooks correspond to three separate project questions.

- Start with **Question 1** for survey data preparation.
- Continue with **Question 2** for exploratory analysis of the prepared survey data.
- Run **Question 3** for the ChatGPT review analysis.

The first two notebooks expect access to `Github.db`. You will need to obtain the original database or adapt the notebooks to use the available CSV data before they can be reproduced from a fresh clone.

The third notebook uses `chatgpt_reviews.csv`, which is included in the repository.

## Data Sources

The project works with two main areas of data:

- **Developer survey data:** Stack Overflow Developer Survey data covering 2021–2023.
- **ChatGPT reviews:** A dataset of user reviews used to explore ratings, sentiment, and recurring topics.

Please consult the original dataset sources and their applicable licences and usage conditions before redistributing the data.

## Key Learning Areas

This project demonstrates practical experience with:

- Data cleaning and preprocessing
- Handling missing and inconsistent values
- Exploratory data analysis
- Working with structured datasets and SQLite
- Statistical and graphical data exploration
- Text preprocessing and sentiment analysis
- Extracting patterns from user-generated reviews
- Presenting analytical findings through visualisations

## Limitations and Reproducibility

- The `Github.db` database required by the first two notebooks is not included in the repository.
- Reproducing the first two notebooks therefore requires the original database or modifications to their data-loading steps.
- Results from sentiment analysis are estimates produced by TextBlob and should not be treated as definitive measures of user opinion.
- Results depend on the datasets and preprocessing steps used when the notebooks were executed.

## Author

**Kelly-Leigh England(Fourie)**

GitHub: [@Kellyleigh](https://github.com/Kellyleigh)

---

*An academic data mining and analysis project exploring developer survey data and ChatGPT user reviews through Python, Jupyter Notebooks, and data visualisation.*
