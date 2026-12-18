# SMS Spam Detection using NLP and Machine Learning

A beginner-friendly Natural Language Processing (NLP) project that classifies SMS messages as **Spam** or **Ham (legitimate message)** using TF-IDF features and Logistic Regression.

## Project overview

The project demonstrates a standard text-classification workflow:

1. Load and inspect SMS message data.
2. Clean text by lowercasing, removing non-alphabetic characters and English stopwords, and applying Porter stemming.
3. Convert text into numerical features with TF-IDF.
4. Split the data into training and test sets.
5. Train a Logistic Regression classifier.
6. Evaluate the model using accuracy, precision, recall, and F1-score.
7. Predict whether a new SMS message is Spam or Ham.

## Repository structure

```text
sms-spam-detection/
├── SMS_spam_detection.ipynb
├── sms_spam_detection.py
├── sms_spam_detection_dataset.csv
├── requirements.txt
├── .gitignore
└── README.md
```

## Tech stack

- Python
- Pandas and NumPy
- NLTK (Porter stemming) and scikit-learn's built-in English stopword list
- Scikit-learn (TF-IDF, train/test split, Logistic Regression, evaluation)
- Jupyter Notebook

## Dataset

The included CSV contains 19 example SMS messages with two columns:

| Column | Description |
|---|---|
| `message` | SMS text |
| `label` | Target class: `Spam` or `Ham` |

**Dataset limitation:** This is a very small demonstration dataset, not a representative real-world SMS corpus. The evaluation score can change substantially with a different split and should not be interpreted as evidence of production-level performance. For a reliable model, replace or augment it with a larger, diverse, appropriately licensed and labeled dataset.

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/sms-spam-detection.git
cd sms-spam-detection
```

Replace `YOUR-USERNAME` with your GitHub username.

### 2. Create and activate a virtual environment (recommended)

Windows:

```bash
python -m venv .venv
.venv\Scripts\activate
```

macOS / Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

No external NLTK corpus download is required.

## Run the project

### Run the Python application

```bash
python sms_spam_detection.py
```

### Predict a custom message

```bash
python sms_spam_detection.py --predict "Congratulations! Claim your free prize now"
```

Try a legitimate message too:

```bash
python sms_spam_detection.py --predict "Hi, are we still meeting this afternoon?"
```

### Run the notebook

Start Jupyter:

```bash
jupyter notebook
```

Open `SMS_spam_detection.ipynb` and run the cells from top to bottom.

## Model and evaluation

- **Feature extraction:** TF-IDF
- **Classifier:** Logistic Regression
- **Text preprocessing:** lowercasing, removal of non-alphabetic characters, English stopword removal (scikit-learn list), and Porter stemming
- **Evaluation:** accuracy and per-class precision, recall, and F1-score

The original uploaded notebook displayed **75% accuracy on a 4-message test set**. That result is retained here as a record of the original notebook output, not as a benchmark. The corrected notebook and Python script use a stratified split and fit TF-IDF only on the training data, so their results may differ.

## Future improvements

- Evaluate on a larger, balanced, real-world dataset.
- Add a confusion matrix and cross-validation.
- Compare Logistic Regression with Multinomial Naive Bayes and Linear SVM.
- Save and reload a trained model.
- Build a simple Streamlit web interface.
- Monitor false positives and false negatives before any real-world use.

## Author

Add your name and preferred profile links here.

## License

No license is currently specified. Add a license file if you want to define how others may use, modify, and distribute this project.
