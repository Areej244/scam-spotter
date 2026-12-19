# scam-spotter
Building AI course project: an AI tool that spots scam messages in English 
# Scam Spotter

Building AI course project

## Summary

Scam Spotter is an AI tool that checks a suspicious SMS or WhatsApp message and tells the user whether it looks like a scam, with a simple reason why. It helps ordinary people stay safe from phishing and fake prize or payment messages. Building AI course project.

## Background

Scam messages are a daily problem for people who use mobile phones and messaging apps. Typical examples are:
* fake "you won a prize" or "your account is blocked" messages
* fake mobile wallet or bank messages asking for a PIN or OTP
* fake job offers that ask for money or personal information
* links that lead to fake login pages

Many people receive these messages and cannot tell quickly whether they are real. Children, older people and first-time smartphone users are the most likely to be tricked.

My personal motivation: I am a Computer Science student studying ethical hacking, and I presented an online safety workshop at GLOW 2026 (Global Learning Conference). While preparing it, I saw how many people fall for scams simply because nobody taught them what to look for. I want to build a tool that gives people a quick second opinion before they click, reply or send money.

## How is it used?

1. The user receives a suspicious message.
2. They copy and paste it into Scam Spotter (a simple web page or a chatbot).
3. The tool replies with a result such as **"Likely scam"**, **"Suspicious"** or **"Looks safe"**.
4. It also gives a short reason, for example: "This message creates urgency and asks for your OTP. Never share your OTP with anyone."

Users: students, parents, older relatives, small business owners and anyone who gets unknown messages. The language is kept simple so that non-technical users can understand it. It is meant as a helper, not a replacement for the user's own judgement.

Example of the core idea (a small demo using scikit-learn):

```python
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.linear_model import LogisticRegression
from sklearn.pipeline import make_pipeline

# tiny example dataset (a real version would use thousands of messages)
messages = [
    "Congratulations! You won a prize. Click this link to claim now",
    "Your account is blocked. Send your OTP to verify immediately",
    "Urgent: your parcel is on hold, pay the fee at this link",
    "Meeting is at 5 pm today, please bring the notes",
    "Assignment is due tomorrow, don't forget to submit it",
    "Can you pick up bread on your way home?",
]
labels = ["scam", "scam", "scam", "safe", "safe", "safe"]

model = make_pipeline(TfidfVectorizer(), LogisticRegression())
model.fit(messages, labels)

test = "Your wallet is blocked, share your PIN to unblock"
print(model.predict([test])[0])
```

## Data sources and AI methods

**Data:**
* [SMS Spam Collection Dataset (UCI Machine Learning Repository)](https://archive.ics.uci.edu/dataset/228/sms+spam+collection) for English spam and safe messages.
* Optionally, a small set of extra scam examples that people share, with all names, numbers and personal details removed.

**AI methods:**
* Text classification: a Naive Bayes or Logistic Regression model on TF-IDF features as a simple first version.
* Natural language processing for cleaning text and detecting warning words like OTP, PIN, urgent and click here.
* Later: a language model for better accuracy and clearer explanations.

| Step | Description |
| ---- | ----------- |
| 1 | Collect and label messages as scam or safe |
| 2 | Clean the text and convert it to numbers (TF-IDF) |
| 3 | Train and test the classifier |
| 4 | Show the result with a simple explanation |

## Challenges

* It cannot catch every scam. Scammers change their wording all the time.
* It can make mistakes: a real message might be marked as a scam, or a scam might be marked as safe.
* The first version only understands English, so it will not help people who receive scams in other languages.
* Collecting real messages needs care: privacy must be protected, and no personal data should be stored.
* It does not replace education. Users must still learn never to share OTPs, PINs or passwords.
* It does not check whether a link is dangerous by itself, only the message text.

## What next?

* Collect a larger and more varied dataset with help from the community.
* Add support for more languages.
* Add a link checker to detect fake websites.
* Build a WhatsApp or Telegram bot so users can forward messages to it.
* Add image input for screenshots of messages.
* Work with schools and community groups to use it in online safety training.
* Skills and help needed: more NLP knowledge, web development for the interface, and people willing to share example scams safely.

## Acknowledgments

* [SMS Spam Collection Dataset](https://archive.ics.uci.edu/dataset/228/sms+spam+collection) by Almeida and Hidalgo, UCI Machine Learning Repository (check the licence on the dataset page).
* [scikit-learn](https://scikit-learn.org/), open source machine learning library (BSD licence).
* Inspiration: the Elements of AI and Building AI courses by University of Helsinki and Reaktor, and my GLOW 2026 online safety workshop.
