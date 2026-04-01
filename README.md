#  Domain Q&A Assistant

> **Module 01 Final Project** — Stemlink Python Programming Bootcamp

A Streamlit web application that uses OpenAI's GPT-4o-mini to answer questions from a custom CSV knowledge base — restricted strictly to a chosen domain.

---

## 📸 Screenshots

### Setup Tab
<img width="1919" height="834" alt="image" src="https://github.com/user-attachments/assets/fbfd1567-1557-4777-9e4b-a69327458d90" />
<img width="1561" height="804" alt="image" src="https://github.com/user-attachments/assets/1f64ec74-6ad1-45c6-bd70-881636a100c8" />


### Chat Tab
<img width="1919" height="840" alt="image" src="https://github.com/user-attachments/assets/f77d7a22-1f46-426a-b76d-40de9f9a0f3e" />
<img width="1912" height="848" alt="image" src="https://github.com/user-attachments/assets/473ed0e0-75d7-455d-ba03-485b0366f2f8" />
<img width="1909" height="782" alt="image" src="https://github.com/user-attachments/assets/85ba9a81-3919-4284-8a5b-45defe5691e8" />
<img width="1911" height="842" alt="image" src="https://github.com/user-attachments/assets/e25ade65-1328-450f-8cab-b09d7a69df52" />



### Quick Questions Tab
<img width="1919" height="701" alt="image" src="https://github.com/user-attachments/assets/8d1dc4c9-8a52-4d62-bfea-2dcdcc726182" />
<img width="1919" height="794" alt="image" src="https://github.com/user-attachments/assets/0d94e823-393f-4d59-81fe-3d2da7294fe6" />
<img width="1917" height="828" alt="image" src="https://github.com/user-attachments/assets/3a8f5a77-23e7-4f3e-8b9e-10c1d18b47f6" />


---

## 📖 What Is This Project?

This is the **final project for Module 01** of the Stemlink Python Bootcamp. The goal was to take everything learned across 7 sessions and build a real, working web application from scratch.

The app lets a user:
1. Pick a **domain** (Fitness, Travel, Biology, or Personal Finance)
2. Upload a **CSV file** as a knowledge base
3. Ask **questions** and get AI-powered answers — based *only* on the uploaded data
4. Adjust the **response style** (tone, length, audience level)
5. Use **Quick Questions** — preset one-click prompts per domain

The AI will not answer anything outside the selected domain or outside the uploaded knowledge base. This is achieved through careful **prompt engineering**.

---

##  What I Learned (Skills Used)

This project was built applying the following Python and programming concepts taught in the course:

| Concept | Where It's Used |
|---|---|
| **Variables & Data Types** | Storing domain, API key, question/answer in session state |
| **Strings & f-strings** | Building the full AI prompt from multiple inputs |
| **Lists & Dictionaries** | Storing domain options, preset questions, style choices |
| **Conditionals (if/else)** | Checking setup completion, validating inputs, handling errors |
| **Functions with Type Annotations** | Every function uses Python type hints (e.g. `def build_prompt(...) -> str`) |
| **File I/O with Pandas** | Reading and parsing uploaded CSV files |
| **Error Handling (try/except)** | Catching CSV errors, empty files, API failures |
| **API Integration** | Calling OpenAI's GPT-4o-mini via the `openai` Python library |
| **Streamlit Session State** | Persisting data across user interactions without a database |
| **Callbacks** | Using `on_click` callbacks so Quick Questions update the Chat tab input |

---

##  Tech Stack

| Tool | What It Does |
|---|---|
| **Python 3.10+** | Core programming language |
| **Streamlit** | Turns Python code into an interactive web app |
| **OpenAI API (GPT-4o-mini)** | The AI model that generates answers |
| **Pandas** | Reads and processes the uploaded CSV knowledge base |


---

##  How It Works (App Flow)

```
User opens app
      │
      ▼
[Setup Tab]
  → Pick a domain (Fitness / Travel / Biology / Personal Finance)
  → Upload a CSV knowledge base
  → App parses and stores the CSV content
      │
      ▼
[Chat Tab]
  → Type any question
  → Choose response style (Tone / Length / Audience)
  → Click "Get Answer"
  → App builds a prompt and sends it to OpenAI
  → AI responds based ONLY on the knowledge base
      │
      ▼
[Quick Questions Tab]
  → Click a preset question
  → Switches to Chat tab with the question pre-filled
```


# 3. Run the app
streamlit run app.py

# 5. Enter your OpenAI API key in the sidebar

---
