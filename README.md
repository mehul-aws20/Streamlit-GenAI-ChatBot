<h1 align="center">💭 Generative AI Chatbot</h1>

<p align="center">
  <img src="assets\Screenshot 2026-06-12 180606.png" alt="Chatbot Screenshot" width="900">
</p>

<p align="center">
  <strong>AI-Powered Conversational Assistant built using Streamlit, LangChain and Groq</strong>
</p>

<p align="center">
  <a href="https://app-genai-chatbot-1351.streamlit.app/">
    <img src="https://img.shields.io/badge/🚀%20Live%20Demo-Streamlit-success?style=for-the-badge">
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge&logo=python">
  <img src="https://img.shields.io/badge/Streamlit-WebApp-red?style=for-the-badge&logo=streamlit">
  <img src="https://img.shields.io/badge/LangChain-Framework-green?style=for-the-badge">
  <img src="https://img.shields.io/badge/Groq-LLM-orange?style=for-the-badge">
</p>

---

# 🚀 Live Demo

### 👉 [Launch Chatbot](YOUR_STREAMLIT_URL)

The chatbot is deployed on Streamlit Cloud and can be accessed directly through your browser.

---

# 📌 Overview

This project is a Generative AI Chatbot built using:

- Streamlit
- LangChain
- Groq API
- Llama 3.3 70B

The application provides real-time conversational AI capabilities with memory support through Streamlit Session State.

---

# ✨ Features

✅ Interactive Chat Interface

✅ Context-Aware Conversations

✅ Chat History Persistence

✅ Groq LLM Integration

✅ Fast Response Generation

✅ Streamlit Web Interface

✅ Secure API Key Management

✅ Cloud Deployment

---

# 🏗️ Architecture

```text
User
  ↓
Streamlit UI
  ↓
LangChain
  ↓
Groq LLM
  ↓
AI Response
```

---

# 🛠️ Tech Stack

| Technology | Purpose |
|------------|----------|
| Python | Programming Language |
| Streamlit | Web UI |
| LangChain | LLM Orchestration |
| Groq | AI Inference |
| python-dotenv | Environment Management |

---

# 📂 Project Structure

```text
Chatbot/
│
├── assets/
│   └── chatbot.png
│
├── .env
├── .gitignore
├── README.md
├── chat.py
├── requirements.txt
└── venv/
```

---

# ⚙️ Installation

## Clone Repository

```bash
git clone https://github.com/mehul-aws20/Streamlit-GenAI-ChatBot.git

cd Streamlit-GenAI-ChatBot
```

## Create Virtual Environment

```bash
python -m venv venv
```

## Activate Environment

### Windows

```bash
venv\Scripts\activate
```

### Linux / macOS

```bash
source venv/bin/activate
```

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

# 🔑 Environment Variables

Create a `.env` file in the root directory:

```env
GROQ_API_KEY=your_groq_api_key
```

---

# ▶️ Run Locally

```bash
streamlit run chat.py
```

Open:

```text
http://localhost:8501
```

---

# 🧠 How It Works

### 1. User enters a prompt

The user interacts through Streamlit's chat interface.

### 2. Message is stored

The message gets saved inside:

```python
st.session_state.chat_history
```

### 3. LangChain sends context

The conversation history is passed to Groq.

### 4. Groq generates response

The LLM processes the request and generates a response.

### 5. Response is displayed

The answer appears in the chat interface and gets stored in memory.

---

# 📸 Application Preview

The screenshot shown above represents the deployed chatbot interface.

---

# ☁️ Deployment

This application is deployed using:

- Streamlit Cloud
- Groq API
- LangChain Framework

Access the live application here:

### 👉 YOUR_STREAMLIT_URL

---

# 🔮 Future Enhancements

- 📄 PDF Chatbot
- 📚 Retrieval-Augmented Generation (RAG)
- 🗂️ Document Upload Support
- 🔍 Semantic Search
- 🤖 AI Agents
- 🧠 Long-Term Memory
- 🔐 User Authentication
- 📊 Analytics Dashboard

---

# 👨‍💻 Author

## Mehul

B.Tech Student | KIIT University

Interests:

- Generative AI
- LangChain
- RAG Systems
- AI Agents
- LLM Applications
- Cloud Deployment

---

# ⭐ Support

If you found this project useful:

⭐ Star the repository

🍴 Fork the project

🛠️ Contribute to future improvements

---

<p align="center">
Built with ❤️ using Streamlit, LangChain and Groq
</p>