# SMS Spam Detection Using Word2Vec

## About the Project

This project is an SMS spam detection system built using Python and Machine Learning.

The main purpose of the project is to classify an SMS message as either **Spam** or **Ham (Normal message)**.

For text representation, I used **Word2Vec** to convert words into numerical vectors. The word vectors of each SMS are then averaged to create a single 100-dimensional vector for the complete message. Finally, **Logistic Regression** is used for classification.

## Dataset

The project uses the **SMS Spam Collection Dataset**.

The dataset contains SMS messages labeled as:

* `ham` — normal message
* `spam` — unwanted or spam message

## Project Workflow

The complete workflow of the project is:

```text
SMS Spam Collection
        ↓
Data Exploration
        ↓
Missing Values
        ↓
Duplicate Messages
        ↓
Message Length
        ↓
Most Common Words
        ↓
Spam/Ham Word Analysis
        ↓
Text Preprocessing
        ↓
Lowercase
        ↓
Remove Punctuation
        ↓
Remove Unnecessary Symbols
        ↓
Tokenization
        ↓
Stopword Removal
        ↓
Lemmatization
        ↓
Clean Tokens
        ↓
Word2Vec
        ↓
Average Word2Vec Embedding
        ↓
100-Dimensional SMS Vectors
        ↓
Train/Test Split
        ↓
Logistic Regression
        ↓
Prediction
        ↓
Evaluation
        ↓
Test Your Own SMS
```

## Data Exploration

Before training the model, the dataset was explored to understand the messages and their distribution.

The following things were checked:

* Dataset size
* Missing values
* Duplicate messages
* Number of spam and ham messages
* Message length
* Most common words
* Words commonly found in spam messages
* Words commonly found in ham messages

## Text Preprocessing

The SMS messages were cleaned before converting them into numerical representations.

The preprocessing steps include:

1. Converting messages to lowercase
2. Removing punctuation
3. Removing unnecessary symbols
4. Tokenizing the messages
5. Removing stopwords
6. Lemmatizing words

After preprocessing, each message is represented as a list of clean tokens.

## Word2Vec

Word2Vec is used to represent individual words as numerical vectors.

In this project, each word is represented using a **100-dimensional vector**.

Since an SMS contains multiple words, the Word2Vec vectors of all the words in a message are averaged.

This gives one 100-dimensional vector for each SMS.

```text
Words in SMS
     ↓
Word2Vec
     ↓
Word vectors
     ↓
Average vectors
     ↓
100-dimensional SMS vector
```

## Machine Learning Model

After creating the SMS vectors, the dataset is divided into training and testing data.

The model used for classification is:

**Logistic Regression**

The model learns the difference between spam and normal messages from the training data and then predicts the class of unseen SMS messages.

## Model Evaluation

The model is evaluated using the following metrics:

* Accuracy
* Precision
* Recall
* F1-score
* Confusion Matrix

These metrics help to understand how well the model is detecting spam messages.

## Testing Your Own SMS

The project also allows a user to enter their own SMS message.

For example:

```text
Congratulations! You have won a free prize. Click now to claim it.
```

The trained model processes the message and predicts whether it is:

```text
Spam
```

or

```text
Ham
```

This makes the project more practical because the model can be tested with new messages instead of only using the dataset.

## Technologies Used

* Python
* Pandas
* NumPy
* NLTK
* Gensim
* Scikit-learn
* Matplotlib
* Seaborn
* Word2Vec
* Logistic Regression

## Project Structure

```text
SMS-Spam-Detection/
│
├── dataset/
│   └── spam.csv
│
├── notebooks/
│   └── sms_spam_detection.ipynb
│
├── models/
│   └── word2vec_model.pkl
│
├── README.md
└── requirements.txt
```

> The folder and file names can be changed according to the actual files in this repository.

## How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/Huzaifakhan211/NLP_sms_spam_detection.git
```

### 2. Open the project

Open the project folder in VS Code.

### 3. Install the required libraries

```bash
pip install -r requirements.txt
```

If a `requirements.txt` file is not available, the main libraries can be installed using:

```bash
pip install pandas numpy nltk gensim scikit-learn matplotlib seaborn
```

### 4. Run the notebook

Open the Jupyter Notebook and run the cells from top to bottom.

## Conclusion

This project demonstrates how Natural Language Processing and Machine Learning can be used to detect spam SMS messages.

The messages are first cleaned and processed using NLP techniques. Word2Vec is then used to convert the text into numerical vectors, and Logistic Regression is trained to classify the messages as spam or ham.

The project also includes testing with custom SMS messages to see how the trained model performs on new input.

## Future Improvements

Some possible improvements for this project are:

* Try other machine learning algorithms
* Use TF-IDF and compare it with Word2Vec
* Try pretrained word embeddings
* Use deep learning models such as LSTM
* Build a web interface for real-time SMS prediction
* Improve the model using a larger dataset

## Author

**Huzaifa Khan**

BSAI Student

GitHub: **Huzaifakhan211**
