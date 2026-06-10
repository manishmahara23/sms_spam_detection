# SMS Spam Detection

A machine learning application that classifies SMS messages as **Spam** or **Ham (Not Spam)** using natural language processing techniques and a trained Scikit-learn model. The project includes the complete workflow, from data preprocessing and model training to deployment using Streamlit.

## Features

* Classifies SMS messages as spam or legitimate.
* Interactive web interface built with Streamlit.
* Text preprocessing pipeline including:

  * Lowercasing
  * Tokenization
  * Stopword removal
  * Stemming
* Pre-trained machine learning model for real-time predictions.
* End-to-end implementation covering model development and deployment.

## Tech Stack

* Python
* Scikit-learn
* Streamlit
* NLTK
* Pandas
* NumPy

## Project Structure

```text
SMS_SPAM_DETECTION/
├── app.py                       # Streamlit application
├── model.pkl                    # Trained machine learning model
├── vectorizer.pkl               # Saved text vectorizer
├── requirements.txt             # Project dependencies
├── sms_spam_detection.ipynb     # Training and experimentation notebook
├── spam.csv                     # Dataset used for model development
└── .gitignore
```

## Installation

1. Clone the repository:

```bash
git clone https://github.com/<your-username>/<repository-name>.git
cd <repository-name>
```

2. Create and activate a virtual environment:

**Windows**

```bash
python -m venv venv
venv\Scripts\activate
```

**macOS/Linux**

```bash
python3 -m venv venv
source venv/bin/activate
```

3. Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Running the Application

Start the Streamlit application using:

```bash
streamlit run app.py
```

The application will be available at:

```text
http://localhost:8501
```

## Workflow

1. Load and preprocess the SMS dataset.
2. Convert text into numerical features using vectorization techniques.
3. Train and evaluate the classification model.
4. Save the trained model and vectorizer using Pickle.
5. Use the saved artifacts to perform predictions through the Streamlit interface.

## Future Enhancements

* Experiment with different classification algorithms.
* Compare model performance using multiple evaluation metrics.
* Containerize the application using Docker.
* Deploy the application on a cloud platform.

```
```
