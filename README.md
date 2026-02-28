# 🤖 Open-Source AI Agent Pro

A **production-ready AI Agent** built entirely with **open-source models**.
It can understand user queries, decide when to call tools, and respond intelligently — all wrapped in a **professional, interactive Streamlit UI**.

---

## ✨ Features

* 🧠 Open-source LLM (no proprietary dependencies)
* 🔧 Function / Tool Calling (Calculator + Weather)
* 💬 Persistent Chat Memory
* 🎨 Netflix-style professional UI
* 🚀 Cached model loading for fast performance
* 📱 Mobile-responsive interface
* 🧩 Clean modular architecture
* 🆓 Fully free and self-hostable

---

## 🏗️ Architecture

```
User → Streamlit UI → LLM → Tool Decision → Function Execution → Final Response
```

**Flow:**

1. Receives user input
2. LLM decides whether to call a tool
3. Tool executes
4. Agent returns formatted answer

---

## 📁 Project Structure

```
ai-agent-pro/
│
├── app.py              # Streamlit UI
├── agent.py            # Agent brain + routing
├── tools.py            # External functions
├── config.py           # Model configuration
├── requirements.txt
├── README.md
└── .streamlit/
    └── config.toml
```

---

## 🧠 Model Used

**Default:** `TinyLlama/TinyLlama-1.1B-Chat-v1.0` (or any equivalent open-source model)

**Why this model?**

* ✅ Lightweight
* ✅ Fast on CPU
* ✅ Good instruction following

You can easily swap models in `config.py`.

---

## ⚙️ Installation

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/ai-agent-pro.git
cd ai-agent-pro
```

---

### 2️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 3️⃣ Run the App

```bash
streamlit run app.py
```

App will open at:

```
http://localhost:8501
```

---

## 🧪 Example Prompts

Try these in the chat:

```
What is 45 * 22?
Weather in Mumbai
Explain machine learning simply
```

---

## 🔧 Available Tools

### 🧮 Calculator

Evaluates mathematical expressions.

**Example**

```
User: What is 234 * 56?
Agent → calculator → result
```

---

### 🌤️ Weather (Mock)

Returns sample weather data.

**Example**

```
User: Weather in Delhi
Agent → get_weather → result
```

> 🔮 You can easily connect a real weather API.

---

## ⚡ Performance Optimizations

This project includes:

* `@st.cache_resource` model caching
* CPU-friendly lightweight model
* Low temperature for stable routing
* Lightweight UI rendering

---

## 🎨 UI Highlights

* Glassmorphism chat bubbles
* Dark professional theme
* Typing spinner
* Persistent conversation memory
* Wide responsive layout
* Clean modern typography

---

## 🔄 How Tool Calling Works

The LLM is instructed to output in a strict format:

```
TOOL: calculator | expression=2+2
```

The agent then:

1. Parses the tool name
2. Executes the function
3. Returns the result

This keeps the system:

* simple
* transparent
* fully open-source

---

## 🧩 Future Improvements

Planned upgrades:

* [ ] Streaming responses
* [ ] Multi-tool reasoning
* [ ] RAG knowledge base
* [ ] Voice input
* [ ] LangGraph agent loop
* [ ] Real weather API
* [ ] Docker deployment

---

## 🤝 Contributing

Contributions are welcome!

You can help improve:

* UI/UX
* model performance
* new tools
* memory system

Feel free to fork and submit a PR.

---

## 📜 License

MIT License — free to use and modify.

---
