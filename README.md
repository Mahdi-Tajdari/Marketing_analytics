# YouTube Sponsored Shorts Interaction Analysis

## 1. Overview
This project provides a comprehensive, data-driven analysis of user interactions on 8,000+ sponsored YouTube Shorts throughout 2024. The research aims to decode the mechanisms behind user engagement—specifically focusing on comments, likes, and responsiveness—and their direct impact on the overall performance of sponsored video campaigns.

---

## 2. Methodology & Workflow

### A. Data Preparation
- Cleaning noisy datasets and managing missing values.
- Standardizing time-series data and categorical metadata.
- **Feature Engineering:** Extracting critical engagement metrics, such as Engagement Rate (ER), response-to-comment latency, and comment density.

### B. Exploratory Data Analysis (EDA)
- Statistical distribution analysis of views, likes, and comments.
- Identification of temporal patterns in audience engagement.
- Correlation analysis between channel size (subscriber count) and interaction intensity.

### C. Advanced Comment Analysis & Machine Learning
- **Sentiment & Semantic Analysis:** Utilizing Natural Language Processing (NLP) to categorize comments based on user sentiment, intent, and brand perception.
- **Engagement Modeling:** Implementing machine learning models to identify which comment features (e.g., length, sentiment, use of emojis) correlate with higher video virality.
- **Predictive Modeling:** Applying Multivariate Regressions and Generalized Linear Models (GLM) to quantify the causal effect of specific comment patterns on video retention.
- **Feature Selection:** Leveraging *Elastic Net* and *Random Forest Regressors* to rank features by importance, effectively isolating the impact of community interaction from organic growth variables.

### D. Managerial Interpretation
- Synthesizing machine learning outputs into actionable recommendations to optimize ROI for marketing stakeholders.

---

## 3. Key Metrics & Variables
- **Engagement Intensity:** Aggregate volume of interactions relative to total view count.
- **Comment-Specific Metrics:** Comment-to-view ratio, sentiment polarity scores, and reply-thread depth.
- **Structural Controls:** Video duration, channel age, and thematic categorization.

---

## 4. Technical Stack
- **Data Manipulation:** `pandas`, `numpy`
- **Machine Learning & NLP:** `scikit-learn`, `statsmodels`, `nltk` / `spacy`
- **Visualization:** `seaborn`, `matplotlib`
- **Workflow Utilities:** `pathlib`, `re`

---

## 5. Insights for Advertisers
This project addresses three core questions:
1. **Predictive Analytics:** Does the volume and sentiment of comments in the first hour of publication predict long-term performance?
2. **Category Benchmarking:** Which thematic categories yield the highest conversion of viewers into active commenters?
3. **Engagement Strategy:** How does the frequency and sentiment of brand-initiated replies stimulate the YouTube algorithm?

---

## 6. How to Reproduce
1. Install the required dependencies: `pip install pandas numpy seaborn scikit-learn nltk`
2. Update the `data_dir` variable in the `Marketing_Analytics_Project_Work-3.ipynb` file to point to your local dataset.
3. Run the notebook sequentially to reproduce the data cleaning, machine learning training, and statistical inference pipelines.

---
*Prepared for Marketing Analytics | Politecnico di Milano*
