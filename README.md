# 📧 Email/SMS Spam Detector

A Machine Learning based Email/SMS Spam Detection system that classifies messages as **Spam** or **Genuine (Ham)** using **TF-IDF** and **Multinomial Naive Bayes**.

The project includes an interactive **Gradio web interface** and was developed and executed using **Google Colab**.

---

## 📌 Project Overview

Spam messages are a common problem in emails and mobile messaging. They may contain unwanted advertisements, fraudulent links, or attempts to obtain personal information.

This project uses Natural Language Processing (NLP) and Machine Learning techniques to automatically analyze a message and predict whether it is:

- 🚨 **SPAM**
- ✅ **GENUINE (HAM)**

The system also provides a confidence percentage for its prediction.

---

## 🎯 Objectives

- Build a text-based Machine Learning classifier.
- Train the model using an SMS spam dataset containing **5,572 messages**.
- Convert text into numerical features using **TF-IDF**.
- Use **Multinomial Naive Bayes** for classification.
- Achieve more than 95% accuracy.
- Create an interactive Gradio web interface.
- Run the complete project through Google Colab.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Data loading and manipulation |
| Scikit-learn | Machine Learning and text processing |
| TF-IDF | Text feature extraction |
| Multinomial Naive Bayes | Spam classification |
| Gradio | Interactive web interface |
| Joblib | Saving and loading trained models |
| Google Colab | Development and execution environment |

---

## 🔄 Project Workflow

SMS / Email Message
        ↓
Text Pre-processing
        ↓
TF-IDF Vectorization
        ↓
Multinomial Naive Bayes
        ↓
Spam / Genuine Prediction
        ↓
Confidence Score
        ↓
Gradio User Interface


🧠 Machine Learning Approach
1. TF-IDF

TF-IDF (Term Frequency–Inverse Document Frequency) converts text messages into numerical features that can be processed by a Machine Learning algorithm.

It helps identify words that are important within messages.

2. Multinomial Naive Bayes

Multinomial Naive Bayes is used as the classification algorithm.

It is particularly suitable for text classification problems because it works efficiently with word-frequency based features.

📊 Model Performance

The model achieved approximately 97% overall accuracy.

Metric	Ham	Spam	Overall
Precision	98%	97%	97.5%
Recall	99%	94%	96.5%
F1-Score	99%	96%	97.5%
Accuracy	—	—	~97%
Confusion Matrix
	Predicted Ham	Predicted Spam
Actual Ham	960	5
Actual Spam	17	133
🖥️ Gradio Interface

The project includes an interactive Gradio interface where users can:

Enter an Email/SMS message.
Click the Predict button.
See whether the message is SPAM or GENUINE.
View prediction confidence percentages.
Test the system using sample messages.
View influential words used in the prediction.
🧪 Sample Predictions
Sample Message	Prediction
"WINNER!! You won £1000 prize. Call FREE!"	🚨 SPAM
"Buy cheap meds online. No prescription needed."	🚨 SPAM
"FREE entry! Win a brand new iPhone 15."	🚨 SPAM
"Hey, are you coming to the study group tonight?"	✅ HAM
"Your Amazon package has been dispatched."	✅ HAM
"Can you pick up the kids from school today?"	✅ HAM
📁 Repository Structure
Email-SMS-Spam-Detector/
│
├── README.md
│
├── Email_SMS_Spam_Detection_using_Machine_Learning.ipynb
│
└── BSAI_4A_AI_REPORT_spam_detector_report.docx
▶️ How to Run
Step 1 — Open Google Colab

Open the project notebook in Google Colab.

Step 2 — Install Required Libraries

Install the required Python libraries used by the project.

Step 3 — Run the Machine Learning Pipeline

Run the cells to:

Load the dataset.
Preprocess the text.
Split the data.
Apply TF-IDF vectorization.
Train the Multinomial Naive Bayes model.
Evaluate the model.
Step 4 — Save the Model

Run the model-saving cell to save the trained model and required components.

Step 5 — Launch Gradio

Run the Gradio interface cell.

A public Gradio URL will be generated that can be opened in a browser.

⚠️ Limitations
The dataset contains more genuine messages than spam messages.
The model primarily focuses on individual words rather than deeper context.
Different forms of the same word may not always be treated as related.
The current system is mainly designed for English text.
Messages in languages such as Urdu or Arabic may not be classified effectively.
🚀 Future Improvements

Possible improvements include:

Handling multiple languages.
Using advanced NLP techniques.
Applying stemming or lemmatization.
Using deep learning models.
Improving handling of imbalanced datasets.
Adding more real-world spam datasets.
Deploying the application as a permanent web application.
📚 Project Type

University Academic Project

Course: Programming for AI

Field: Artificial Intelligence / Machine Learning / NLP

👩‍💻 Author

Anzal Azam Shaikh

BS Artificial Intelligence

⭐ Key Skills Demonstrated
Python
Machine Learning
Natural Language Processing
Text Classification
TF-IDF
Multinomial Naive Bayes
Data Processing
Model Evaluation
Gradio
Google Colab







Confidence Score
        ↓
Gradio User Interface
