# ContentIQ: Decoding My Own LinkedIn Performance

![Python](https://img.shields.io/badge/Python-pandas-5B4B8A?logo=python&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-E4572E?logo=powerbi&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-Dashboard-2EC4B6?logo=tableau&logoColor=white)
![NLP](https://img.shields.io/badge/NLP-VADER-5B4B8A)
![GenAI](https://img.shields.io/badge/GenAI-Gemini-E4572E)

**An end-to-end data analytics project exploring LinkedIn content performance through data cleaning, exploratory data analysis, sentiment analysis, generative AI, and interactive dashboard development.**

I used my own LinkedIn data to investigate a simple question: What makes my content perform better?

Instead of relying on assumptions, I explored engagement patterns, examined the sentiment of comments I wrote, and translated the findings into actionable recommendations.

The project brings together Python-based analysis, NLP, generative AI, and two dashboarding tools to tell one data-driven story.

*Built as part of my STILL WALKING series on LinkedIn.*

---

## Dashboard Previews

The same dataset, explored through two different visualization tools.

### Power BI

![ContentIQ Power BI Dashboard](dashboards/powerbi_dashboard.png)

### Tableau

![ContentIQ Tableau Dashboard](dashboards/tableau_dashboard.png)

---

## The Question

Which of my LinkedIn posts perform best, and can engagement data and sentiment analysis provide meaningful recommendations for future content?

To explore this, I analysed engagement patterns across my posts and examined the tone of the comments I wrote on other people's posts.

## Project Workflow

| Stage | What I Did | Tools |
|---|---|---|
| Data Collection | Collected my LinkedIn data archive and Content Analytics export | LinkedIn exports |
| Data Cleaning | Merged post content with engagement metrics, standardized URL formats, handled missing values, and checked duplicates and data types | Python, pandas, regex |
| Exploratory Analysis | Examined engagement by day, posting hour, and post length | pandas, Matplotlib, Seaborn |
| Sentiment Analysis | Analysed the sentiment of comments I wrote on other people's posts | VADER |
| AI Recommendation | Used a summary of analytical findings to generate actionable content recommendations | Google Gemini API |
| Dashboard Development | Presented engagement and sentiment insights through two dashboard solutions | Power BI, Tableau |

## Key Findings

The analysis covered 39 posts with available engagement data and 22 comments written by me.

| Analysis | Finding |
|---|---|
| Best-performing day | Wednesday |
| Wednesday average engagement rate | 0.022 |
| Lowest-performing day | Tuesday |
| Tuesday average engagement rate | 0.012 |
| Post length correlation with engagement | -0.043 |
| Average post length | 160 |
| Positive comment sentiment | 86.4% |
| Average sentiment compound score | 0.559 |

### What the numbers suggest

- **Posting day:** Wednesday recorded the highest average engagement rate, while Tuesday recorded the lowest in this dataset.
- **Post length:** The correlation of -0.043 indicates an almost negligible linear relationship between post length and engagement rate.
- **Comment sentiment:** 86.4% of the 22 comments analysed were classified as positive, with an average compound sentiment score of 0.559.
- **Visibility:** Visibility values were identical across all posts, making this metric unsuitable for comparative analysis.

These findings are directional observations rather than definitive conclusions. The sample size is relatively small, and differences in posting frequency and content type may influence the results.

## Generative AI Recommendation Layer

The project also includes a generative AI component.

Rather than asking an AI model to analyse the entire dataset, I passed a structured summary of the analytical findings to Google Gemini API.

The summary included:

- Highest and lowest engagement days.
- Average engagement rates.
- Correlation between post length and engagement.
- Average post length.
- Positive comment sentiment percentage.
- Number of posts analysed.

Gemini was prompted to convert these findings into three to four actionable sentences using a friendly and practical tone.

The generated recommendation was then incorporated into the dashboard experience.

**Privacy note:** The public repository contains the analytical summary and pre-rendered results, not API credentials or a live API call. The original dataset and credentials remain private.

## Repository Structure

```text
contentiq-linkedin-analytics/
│
├── README.md
├── contentiq_analysis_final.ipynb
├── requirements.txt
├── .gitignore
├── .env.example
│
└── dashboards/
    ├── powerbi_dashboard.png
    └── tableau_dashboard.png
```

## Technologies Used

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Manipulation | pandas |
| Data Visualization | Matplotlib, Seaborn |
| Sentiment Analysis | VADER |
| Generative AI | Google Gemini API |
| Business Intelligence | Microsoft Power BI, Tableau |
| Development Environment | Jupyter Notebook |
| Version Control | Git, GitHub |

## About the Data

The analysis uses my personal LinkedIn data archive and Content Analytics export.

The original CSV files are intentionally excluded from this repository to protect personal data and maintain privacy.

Comments were anonymised before being included in the analysis.

The final notebook contains pre-rendered outputs, allowing visitors to explore the analysis and findings directly on GitHub without needing the original dataset.

To reproduce a similar analysis with your own information, you can request your LinkedIn data archive through:

**LinkedIn → Settings & Privacy → Data Privacy → Get a copy of your data**

You would also need to export the relevant Content Analytics data for your chosen date range.

## Limitations

- LinkedIn's analytics export provides limited historical coverage and lists up to 50 top posts. Of the 60 posts considered, 39 had the engagement data required for this analysis.
- The number of observations within individual days and hours is relatively small.
- Sentiment analysis was performed on only 22 comments written by me, not comments received on my posts.
- VADER is a lexicon-based sentiment tool and may not fully understand sarcasm, context, or nuanced language.
- Identical visibility values prevented meaningful visibility comparisons.
- Engagement patterns indicate associations, not causation.

## Challenges Along the Way

<details>
<summary>Some things that broke during development</summary>

- LinkedIn used three different URL formats for the same type of post, requiring multiple regex patterns.
- The analytics export did not provide the full historical date range I initially expected.
- A Google package and model name were deprecated during the AI integration process.
- Tableau interpreted 60 posts as 955 rows because some captions contained line breaks.
- Twenty-one null values were initially plotted as zeros, which required additional chart validation.

</details>

## What I Learned

This project reinforced something important: data analysis is much more than creating charts.

A significant part of the work involved cleaning inconsistent data, validating assumptions, handling missing values, and checking whether the visualizations actually represented the underlying information correctly.

I also explored how sentiment analysis and generative AI can complement traditional analytics by turning numerical findings into understandable recommendations.

Most importantly, I learned the value of revisiting results, questioning unexpected outputs, and communicating limitations instead of presenting every observation as a conclusion.

---

## Connect

**Built by Nabisha Parheen S**

[LinkedIn](https://www.linkedin.com/in/nabisha-parheen-11121211elen/) | [GitHub](https://github.com/ShaWritesCode)

*Always learning. Always analysing.*