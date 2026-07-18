# 📧 Email Spam Detection using Logistic Regression

## 📌 Project Overview
This project is a Machine Learning application that detects whether an email is **Spam** or **Not Spam** using the Logistic Regression algorithm. The model is trained on the SpamAssassin email dataset. Email text is preprocessed and converted into numerical features using **CountVectorizer**, allowing the model to classify new emails entered by the user.

---

## 🚀 Features
- Loaded and cleaned the SpamAssassin email dataset.
- Removed unnecessary columns and handled missing values.
- Converted email text into numerical features using CountVectorizer.
- Split the dataset into training and testing sets.
- Trained a Logistic Regression model for spam classification.
- Evaluated the model using Accuracy Score, Classification Report, and Confusion Matrix.
- Accepted user input to classify new emails as **Spam** or **Not Spam**.

---

## 🛠️ Technologies Used
- Python
- Pandas
- Scikit-learn
- CountVectorizer (NLP)
- Logistic Regression

---

## 📂 Project Structure

```
Email-Spam-Detection/
│
├── email_spam_detection.py
├── completeSpamAssassin.csv
├── requirements.txt
├── .gitignore
└── README.md
```

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/Email-Spam-Detection.git
```

### 2. Navigate to the project folder

```bash
cd Email-Spam-Detection
```

### 3. Install the required libraries

```bash
pip install -r requirements.txt
```

### 4. Run the project

```bash
python email_spam_detection.py
```

---

## 📊 How the Program Works

1. Loads the SpamAssassin email dataset.
2. Removes unnecessary columns and missing email records.
3. Converts email text into numerical vectors using CountVectorizer.
4. Splits the dataset into training and testing sets.
5. Trains a Logistic Regression model.
6. Evaluates the model using Accuracy Score, Classification Report, and Confusion Matrix.
7. Accepts an email from the user and predicts whether it is **Spam** or **Not Spam**.

---

## 📈 Evaluation Metrics

The model is evaluated using:

- Accuracy Score
- Classification Report
- Confusion Matrix

---

## 💻 Example

**Input**

```
Congratulations!

You have won a free iPhone.

Click here to claim your prize.
```

**Output**

```
Prediction: Spam
```

---

**Input**

```
Hi John,

Please submit the project report before tomorrow's meeting.

Regards,
Danish
```

**Output**

```
Prediction: Not Spam
```

---

## 📚 Learning Outcomes

This project helped in understanding:

- Logistic Regression for binary classification
- Natural Language Processing (NLP)
- Text preprocessing
- Feature extraction using CountVectorizer
- Machine Learning workflow
- Model evaluation techniques

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome. Feel free to fork the repository and submit a pull request.

---

## 📄 License

This project is intended for educational and learning purposes.
