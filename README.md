# PRODIGY_DS_04

<p align="center">
  <img src="https://github.com/ProgrammerAk55/Prodigy-Ds-Task-4/blob/main/Task-4.png" alt="Task 4 Banner" width="800" />
</p>

---

# 🐦 Twitter Sentiment Analysis

This project centers on sentiment analysis of Twitter data using NLP techniques, VADER sentiment scoring, and interactive data visualizations.

---

## 📁 Dataset Preparation

We began by uploading and merging two datasets: [twitter_training.csv](https://raw.githubusercontent.com/ProgrammerAk55/Prodigy-Ds-Task-4/refs/heads/main/twitter_training.csv) and [twitter_validation.csv](https://raw.githubusercontent.com/ProgrammerAk55/Prodigy-Ds-Task-4/refs/heads/main/twitter_validation.csv). Both were loaded into pandas DataFrames with standardized columns: `Id`, `Entity`, `Sentiment`, and `Text`. These were combined to form a single, unified dataset for streamlined processing and analysis.

---

## 🧹 Data Cleaning & Imputation

Initial exploration revealed missing text values in specific entity-sentiment groups. We created a `fill_missing_text` function to impute these using the most frequent text within each group. This approach preserved as much information as possible while maintaining contextual integrity.

---

## 📝 Text Preprocessing

Text preprocessing steps included:
- Lowercasing
- URL and emoji removal
- Filtering special characters
- Tokenization (NLTK)
- Stopword removal

Cleaned text is stored in a new `cleaned_review` column. Simpler cleaning steps were later implemented for efficiency, but data normalization was consistently maintained.

---

## 🔍 Sentiment Classification (VADER)

Sentiment was analyzed using VADER:
- Each review received a `compound_score`.
- Custom logic mapped scores to `positive`, `neutral`, or `negative` sentiment labels.

---

## 🧾 Tokenization & Frequency Analysis

Tweets were tokenized with NLTK. 
- Word frequencies were computed using Python’s `Counter`.
- The top 20 most frequent tokens were visualized with Plotly bar charts, providing insight into common language patterns.

---

## 📊 Visualizations

- **Sentiment Distribution**: Bar chart showing the count of tweets per sentiment class.
- **Word Clouds**: Visual representations of frequently used words in each sentiment category.
- **Unique Tokens per Sentiment**: Identification and Plotly visualization of top unique words per sentiment (i.e., those not found in other categories).

---

## 🧠 Observations

- Data merging and cleaning minimized information loss.
- Text cleaning procedures ensured well-normalized input for analysis.
- VADER produced reliable, interpretable sentiment scores.
- Token analysis highlighted both common and sentiment-specific language usage.
- Visualizations helped uncover sentiment trends and key themes.

---

## 🚀 Next Steps

While this analysis focused on descriptive and VADER-based sentiment categorization, future improvements include:
- **Model Training**: Building and evaluating supervised ML classifiers on the labeled data.
- **Performance Metrics**: Applying ROC AUC, confusion matrix, and related metrics for rigorous benchmarking.

---

## 📦 Libraries Used

- `pandas`
-  `numpy`
- `nltk`
- `matplotlib`, `seaborn`, `plotly`
- `sklearn`
- `vaderSentiment`

---

## 🏁 Conclusion

This project demonstrates a full-cycle NLP workflow for sentiment analysis on social media data. By systematically cleaning, processing, and analyzing tweets, we extracted valuable insights into public opinion using both statistical and visual methods. The groundwork established here paves the way for more advanced machine learning models and deeper understanding of public sentiment trends related to various topics or brands.

---

## Results & Outputs

![Nplot1](https://github.com/ProgrammerAk55/Prodigy-Ds-Task-4/blob/main/Nplot1.png)
![Nplot2](https://github.com/ProgrammerAk55/Prodigy-Ds-Task-4/blob/main/Nplot2.png)
![Nplot3](https://github.com/ProgrammerAk55/Prodigy-Ds-Task-4/blob/main/Nplot3.png)
![Nplot4](https://github.com/ProgrammerAk55/Prodigy-Ds-Task-4/blob/main/Nplot4.png)
![Nplot5](https://github.com/ProgrammerAk55/Prodigy-Ds-Task-4/blob/main/Nplot5.png)
