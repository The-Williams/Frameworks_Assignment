# Frameworks_Assignment – CORD-19 Data Explorer

This project explores the **CORD-19 metadata dataset** using Python and builds a simple **Streamlit app** to visualize COVID-19 research trends.

---

## 📊 Dataset Information
We use the **metadata.csv** file from the [CORD-19 dataset](https://www.kaggle.com/allen-institute-for-ai/CORD-19-research-challenge).

This file contains:
- Paper titles and abstracts
- Publication dates
- Authors and journals
- Source information

A detailed description of the dataset is available in [DATASET_INFO.md](DATASET_INFO.md).

---

## 📌 Features Implemented
1. **Data Loading & Cleaning**
   - Convert publication dates to datetime
   - Handle missing values
   - Extract publication years
   - Compute abstract word counts

2. **Exploratory Data Analysis**
   - Count papers by year
   - Identify top publishing journals
   - Generate word cloud of paper titles
   - Explore distribution of papers by source

3. **Visualizations**
   - Bar chart of publications per year
   - Bar chart of top journals
   - Word cloud of titles
   - Distribution of sources

4. **Streamlit Application**
   - Interactive year filter
   - Display top journals
   - Show sample of dataset
   - Publication trends over time

---

## 🚀 Setup Instructions

1. Clone this repo:
   ```bash
   git clone https://github.com/your-username/Frameworks_Assignment.git
   cd Frameworks_Assignment
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Download `metadata.csv` from Kaggle and place it in the `data/` folder.

---

## ▶️ Run Analysis
```bash
jupyter notebook notebooks/analysis.ipynb
```

---

## ▶️ Run Streamlit App
```bash
streamlit run app.py
```

---

## 🛠 Requirements
- Python 3.7+
- pandas
- matplotlib
- seaborn
- streamlit
- wordcloud
