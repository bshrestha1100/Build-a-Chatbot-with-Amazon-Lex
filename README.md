# Build a Chatbot with Amazon Lex

## 📌 Project Overview
This project demonstrates how to build a simple chatbot using **Amazon Lex**, an AWS service for creating conversational interfaces similar to Alexa. The chatbot was created without writing any code and focuses on understanding user intents and handling unknown inputs gracefully.

This project was completed as part of a **NextWork learning activity**.

---

## 👤 Author
**Bibek Shrestha**  
NextWork Student  
🌐 https://nextwork.org

---

## 🧠 What is Amazon Lex?
Amazon Lex is an AWS service used to build chatbots and voice bots using natural language understanding (NLU). It enables developers to define:
- Intents
- Utterances
- Responses
- Confidence score thresholds  

Amazon Lex powers services like **Amazon Alexa**.

---

## 🛠 Services Used
- Amazon Lex
- AWS IAM

---

## 📚 Key Concepts Learned
- Intents
- FallbackIntent
- Utterances
- Intent confidence score threshold
- Response variations

---

## ⏱ Project Duration
- **Total Time Taken:** ~1 hour  
- **Setup Time:** 3–4 minutes  

The most challenging part was choosing the voice, while the most rewarding part was seeing the chatbot respond correctly.

---

## ⚙️ Chatbot Setup
- Created the chatbot from scratch using Amazon Lex
- An IAM role with basic permissions was created
- Intent confidence score threshold was kept at **0.40**

---

## 🎯 Intents

### WelcomeIntent
Used to greet users and provide help.

**Sample Utterances:**
- hi
- hello
- i need your help
- help me

---

## 🚨 FallbackIntent
FallbackIntent is triggered when the chatbot does not understand user input.

**Initial Behavior:**
