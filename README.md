# 🧠 Einstein AI Chatbot

Einstein AI Chatbot is an interactive AI-powered web application that simulates conversations with Albert Einstein.  
The chatbot answers questions using Einstein’s reasoning style, personal reflections, and a touch of humor.

Built using Python, Gradio, LangChain, and Google Gemini API.

---

## 🚀 Features

- 🎭 Responds in Einstein’s personality
- 🧠 Powered by Gemini 2.5 Flash model
- 💬 Maintains conversation history
- 🎨 Clean Gradio interface with Einstein avatar
- 🔐 Secure API key handling using `.env`
- ♻️ Clear chat functionality
- 🌍 Public share link option

---

## 🛠️ Tech Stack

- Python
- Gradio
- LangChain
- Google Generative AI (Gemini)
- python-dotenv

---

## 📂 Project Structure

```
ChatBot-PythonProject/
│
├── .env
├── main.py
├── einstein.jpg
├── README.md
└── .venv/
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/einstein-ai-chatbot.git
cd einstein-ai-chatbot
```

---

### 2️⃣ Create Virtual Environment (Recommended)

```bash
python -m venv .venv
```

Activate it:

**Windows**
```bash
.venv\Scripts\activate
```

**Mac/Linux**
```bash
source .venv/bin/activate
```

---

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

If you don’t have a `requirements.txt`, create one with:

```
gradio
langchain
langchain-core
langchain-google-genai
python-dotenv
```

---

### 4️⃣ Setup Environment Variables

Create a `.env` file in the root directory:

```
GEMINI_API_KEY=your_google_gemini_api_key_here
```

You can get your API key from Google AI Studio.

---

## ▶️ Run the Application

```bash
python main.py
```

The app will launch locally in your browser.  
If `share=True`, it will generate a public share link.

---

## 💡 How It Works

1. Loads Gemini API key using dotenv  
2. Defines Einstein personality in a system prompt  
3. Uses LangChain prompt templates  
4. Maintains chat history  
5. Displays responses through Gradio UI  

---

## 📌 Future Improvements

- Streaming responses
- Voice interaction
- Deployment on HuggingFace or Render
- Persistent chat memory
- Docker containerization

---

## 👨‍💻 Author

Gunasri Babu  
Master’s in Data Science  
Focused on AI, Machine Learning, and Data Engineering

---

If you like this project, consider giving it a ⭐ on GitHub.
