# 📰 Fake News Detection using Machine Learning

This project is a Machine Learning-based solution to detect fake news articles. It uses datasets of real and fake news, processes the text data, and applies classification algorithms to identify fake news.

## 📁 Files in the Repository

- `fakeNewsDetection.ipynb`: Jupyter notebook containing all steps for training and evaluating the fake news detection model.
- `Fake.csv` and `True.csv`: Dataset files containing fake and real news articles, respectively.

## 📊 Dataset Description

The dataset consists of two CSV files:

- `Fake.csv`: News articles labeled as **fake**
- `True.csv`: News articles labeled as **real**

Each file includes:
- **title**: Title of the news article
- **text**: Full text of the article
- **subject**: Topic or category
- **date**: Publication date

## 🔧 Project Workflow

1. **Import Libraries**
   - `pandas`, `numpy`, `matplotlib`, `seaborn`
   - `sklearn` for model training and evaluation
   - `re`, `string` for text preprocessing

2. **Load and Explore Data**
   - Combine both datasets and label them (`1` for fake, `0` for real)
   - Visualize the data distribution

3. **Data Preprocessing**
   - Clean text: remove punctuation, lowercase, remove stopwords
   - Tokenization and vectorization using `TF-IDF`

4. **Model Training**
   - Train-Test Split
   - Models used: **Logistic Regression**, **PassiveAggressiveClassifier**
   - Evaluate accuracy, classification report

5. **Results**
   - Accuracy scores and classification reports for models
   - Insights through confusion matrix and graphs

## 🚀 How to Run

1. Clone this repo:
   ```bash
   git clone https://github.com/your-username/fake-news-detection.git
   cd fake-news-detection


**Acknowledgments**
- Dataset from Kaggle
- Scikit-learn documentation
